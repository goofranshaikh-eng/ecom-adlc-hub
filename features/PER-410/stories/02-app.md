# Story 02-app: Cart lines carry the `sku` snapshotted from catalog

**Repo:** `app`

## Overview

The cart already snapshots the price from catalog when an item is added (`price_snapshot_minor_units`). This story snapshots the `sku` the same way. Checkout can then read it from `GET /cart/{cart_id}` (Story 4). Carts stored before this change have lines with no `sku` key. They must still load and show `sku: ""`.

The HLD contract applies unchanged:

- The field is named `sku` and is a string.
- The empty value is `""`. It is always present in output and never `null` or omitted.
- A missing or null input is read as `""` and is never an error.

Only the cart service changes (Python 3.12, FastAPI, Pydantic, `cart_db`). The cart gets the SKU only from the catalog HTTP response and writes it only to its own database. No other database is read.

### Dependencies

- Story 1: catalog supplies the `sku` that the cart snapshots. The cart code and its tests use a fake catalog (`_FakeAsyncClient`), so this story can be built and tested without Story 1. The SKU flows end to end only once Story 1 is in.

## Acceptance Criteria

1. Given a product that has a SKU, when a shopper adds it to a cart, then the cart line shows that same `sku`. (AC-3)
2. Given a product whose catalog response has no SKU (missing or null), when it is added to a cart, then the add succeeds and the cart line has an empty `sku`, never an error. (AC-2)
3. Given a cart started before this change whose stored lines have no `sku`, when the cart is read, then it succeeds and each line has an empty `sku`. (AC-4)

## API changes

All changes are additive. No path, method or status code changes.

- `CartLine` (the model in `CartResponse.lines`) gains `sku: str`. It appears in every cart response that returns lines:
  - `POST /cart/{cart_id}/items` (`add_item`)
  - `GET /cart/{cart_id}` (`get_cart`)
  - `PATCH /cart/{cart_id}/items/{product_id}` (`update_item`)
- Example line: `{"product_id": "prod1", "quantity": 2, "price_snapshot_minor_units": 1000, "sku": "WID-001"}`. A line with no SKU shows `"sku": ""`.
- `POST /cart/{cart_id}/items` now also reads an optional `sku` from the catalog `GET /products/{product_id}` JSON.
  - The URL, the `sellable` check and the error responses (400, 404, 500) are unchanged.
  - A catalog response with no `sku` is not an error.
- Existing callers:
  - Checkout calls `GET /cart/{cart_id}` (`checkout/routes.py`) and reads `total_minor_units` and `lines` as dicts. The extra `sku` key on each line is ignored until Story 4 copies it.
  - Checkout's `consumers.py` calls `DELETE /cart/{cart_id}` and does not read lines.
  - Nothing else calls the cart.
- Swagger picks up the field from `response_model`. The `add_item` route description is extended to mention the `sku` snapshot.

## Data model changes

- `CartLine` (Pydantic model in `cart/models.py`) gains `sku: str = ""`. This is the API model.
- The stored cart document in `cart_db.carts` keeps its shape: `{_id, lines, total_minor_units}`. Each element of `lines` may now carry an optional `sku` string.
  - Lines written by `add_item` after this change always carry `sku` (`""` when catalog gave none, so never null).
  - Lines written before this change have no `sku` key. They are read as `""` through the model default.
  - No migration and no backfill.
- No change to `CartResponse`, `CreateCartResponse`, `AddItemRequest`, `UpdateItemRequest` or `ErrorResponse`.

## File plan

Only existing paths are touched. No new files.

### `cart/models.py`

#### Function: `class CartLine`

- This is a model class, not a function. Its current fields are:
  ```
  product_id: str
  quantity: int = Field(..., gt=0)
  price_snapshot_minor_units: int = Field(..., ge=0)
  ```
- Add `sku: str = ""` as the last field, after `price_snapshot_minor_units`. It has no `Field(...)` constraints.
- Leave `CartResponse` as it is. Its `lines: List[CartLine]` carries the field.

### `cart/routes.py`

#### Function: `add_item`

- Signature is unchanged: `async def add_item(cart_id: str, body: AddItemRequest) -> CartResponse`.
- Immediately after the line `catalog_product = catalog_response.json()` and before the `if catalog_product["sellable"] is False:` check, add `sku = catalog_product.get("sku") or ""`.
  - A missing key, `None` or `""` all become `""`. This covers an older catalog during rollout.
  - Do not place this read inside the error branches. Reading `sku` never raises for a dict.
- In the `else:` branch, the `lines.append({...})` call currently builds the dict `product_id`, `quantity`, `price_snapshot_minor_units`. Add `"sku": sku,` after the `"price_snapshot_minor_units": catalog_product["price_minor_units"],` entry.
- Leave the `if existing_line:` branch unchanged. It only does `existing_line["quantity"] += body.quantity`, and the comment `# Keep the price captured on the first add. [PRICE_DRIFT_DEFERRED]` applies to `sku` as well. An existing line's `sku`, or its absence on an old line, is not touched.
- Leave the code after that unchanged: `_total_minor_units(lines)`, the `carts_collection.update_one(...)` with `{"$set": {"lines": lines, ...}}`, and `return _to_cart_response(...)`. The `$set` writes the whole `lines` list, so the new `sku` key is stored without any change.
- In the `@router.post("/cart/{cart_id}/items", ...)` decorator, extend the `description=` text. After the existing string `"[PRICE_DRIFT_DEFERRED] the price snapshot is set only on the first add. "`, insert a new string: `"The sku is snapshotted from catalog on the first add, like the price, and is an empty string when catalog has none. "`. Keep `"[MAX_QUANTITY_DEFERRED]"` as the last string.

Functions with **no code change**, listed so the callers are accounted for:

- `_to_cart_response(cart_id, lines, total_minor_units)`: it builds `CartLine(**line)` for each stored line dict. The model default `""` fills `sku` for lines stored without the key, so old carts serialize with `sku: ""`.
- `_total_minor_units(lines)`: reads only `price_snapshot_minor_units` and `quantity`.
- `get_cart`: passes `doc["lines"]` to `_to_cart_response`, so the old-cart default is covered.
- `update_item`: it does not call catalog and keeps each stored line dict as it is. A `sku` on the line is preserved, and an old line stays without one and reads as `""`.
- `create_cart`, `delete_cart`, `_error`: not affected.

### `cart/tests/test_cart.py`

Covers the three new tests in `## Tests` (code is given there only) plus the expected updates to existing assertions.

- Add the three new tests after `test_add_unsellable_item_refused`.
- Update existing whole-body assertions. The always-present `sku` key breaks `==` comparisons until the expected dicts change. This is an expected update, not a regression.
  - `test_add_sellable_item_to_cart`: add `"sku": ""` to the expected line dict. Its catalog fake has no `sku`.
  - `test_update_item_quantity`: add `"sku": ""` to the expected line dict.
  - The other tests that compare a whole line dict (verify in `cart/tests/test_cart.py`: `test_remove_line_with_zero_quantity`, `test_get_cart_returns_current_state`): add `"sku": ""` to every expected line dict, and leave expected empty `lines: []` unchanged.
  - Tests whose expected `lines` is `[]` (`test_create_cart`, `test_add_unsellable_item_refused`) and `test_delete_cart`, `test_swagger_ui_lists_cart_endpoints` and `test_database_isolation` need no change.
- Do not change the shape of `_FakeAsyncClient`, `_FakeResponse`, `setup_function` or the `carts` / `catalog_products` / `catalog_calls` module dicts. Only the product payloads put into `catalog_products` vary (with `sku`, without it, `sku: None`).

Not touched: `cart/db.py`, `cart/main.py`, `cart/requirements.txt`, `cart/tests/conftest.py`, and every other service.

## Algorithm notes

Write path in `add_item` after this change:

1. Find the cart by `cart_id`. A missing cart returns 404 as before.
2. GET the catalog product over HTTP. Request errors, 404 and non-200 statuses behave as before.
3. `catalog_product = catalog_response.json()`.
4. `sku = catalog_product.get("sku") or ""`.
   - `"WID-001"` stays `"WID-001"`.
   - A missing key, `None` or `""` becomes `""`.
5. Refuse an unsellable product as before. The sellable check is not affected by `sku`.
6. If the product is already in the cart, only increase its quantity. The stored line, including its `sku` or its lack of one, is kept as it is.
7. Otherwise append a new line with `product_id`, `quantity`, `price_snapshot_minor_units` and `sku`.
8. Save with `update_one` and return `_to_cart_response(...)`. Every returned line has `sku`.

Read path (`get_cart`, and the returns of `add_item` and `update_item`):

1. A stored line dict goes to `CartLine(**line)`.
2. If the stored dict has no `sku` key, the model default makes it `""`. If it has a string, that string is returned.
3. Because `sku` is declared on `CartLine`, FastAPI's `response_model` always includes it in the JSON.

Clarifications, which add no new acceptance criteria:

- The `sku` is a snapshot taken on the first add. It is never refreshed from catalog, and cart does not call catalog on read or update. This is the same rule as the price.
- Merging a second add into an existing line does not backfill a `sku` on a line that has none. That line still reads as `""`.
- Stored lines are written only by this service, which never stores `null`. So `CartLine(**line)` never sees a stored null `sku`.
- Prices, totals and the sellable check are unchanged.

## Tests

Three tests, matching the breakdown's Verification Approach count (3). Each maps to one acceptance criterion of this story. All go in `cart/tests/test_cart.py` and use the existing `client`, `carts`, `catalog_products` and `_create_cart`. The updates to existing exact-body assertions (see the file plan) are not new tests.

```python
def test_added_line_carries_catalog_sku():
    catalog_products["prod1"] = {
        "name": "Widget",
        "price_minor_units": 1000,
        "sellable": True,
        "sku": "WID-001",
    }
    cart_id = _create_cart()

    added = client.post(
        f"/cart/{cart_id}/items",
        json={"product_id": "prod1", "quantity": 2},
    )

    expected_lines = [
        {
            "product_id": "prod1",
            "quantity": 2,
            "price_snapshot_minor_units": 1000,
            "sku": "WID-001",
        }
    ]
    assert added.status_code == 200
    assert added.json()["lines"] == expected_lines
    fetched = client.get(f"/cart/{cart_id}")
    assert fetched.status_code == 200
    assert fetched.json()["lines"] == expected_lines  # AC-3


def test_add_item_without_catalog_sku_gives_empty_sku():
    catalog_products["prod_missing"] = {
        "name": "Widget",
        "price_minor_units": 1000,
        "sellable": True,
    }
    catalog_products["prod_null"] = {
        "name": "Gadget",
        "price_minor_units": 2000,
        "sellable": True,
        "sku": None,
    }
    cart_id = _create_cart()

    for product_id in ("prod_missing", "prod_null"):
        response = client.post(
            f"/cart/{cart_id}/items",
            json={"product_id": product_id, "quantity": 1},
        )
        assert response.status_code == 200

    fetched = client.get(f"/cart/{cart_id}")
    assert fetched.status_code == 200
    lines = fetched.json()["lines"]
    assert [line["product_id"] for line in lines] == ["prod_missing", "prod_null"]
    assert [line["sku"] for line in lines] == ["", ""]  # AC-2


def test_cart_stored_before_change_reads_with_empty_sku():
    cart_id = "cart-started-before-sku"
    carts[cart_id] = {
        "_id": cart_id,
        "lines": [
            {
                "product_id": "prod1",
                "quantity": 2,
                "price_snapshot_minor_units": 1000,
            },
            {
                "product_id": "prod2",
                "quantity": 1,
                "price_snapshot_minor_units": 500,
            },
        ],
        "total_minor_units": 2500,
    }

    response = client.get(f"/cart/{cart_id}")

    assert response.status_code == 200
    assert response.json() == {
        "cart_id": cart_id,
        "lines": [
            {
                "product_id": "prod1",
                "quantity": 2,
                "price_snapshot_minor_units": 1000,
                "sku": "",
            },
            {
                "product_id": "prod2",
                "quantity": 1,
                "price_snapshot_minor_units": 500,
                "sku": "",
            },
        ],
        "total_minor_units": 2500,
    }  # AC-4
```

| # | Test | Story AC | Ticket AC |
|---|---|---|---|
| 1 | `test_added_line_carries_catalog_sku` | 1 | AC-3 |
| 2 | `test_add_item_without_catalog_sku_gives_empty_sku` | 2 | AC-2 |
| 3 | `test_cart_stored_before_change_reads_with_empty_sku` | 3 | AC-4 |

Test 3 writes straight into the `carts` dict that the test's `find_one` fake reads. This mimics a cart started before the change without calling `add_item`.

The ticket's AC-1 (catalog returns the `sku`) is not verified in this story. It is covered by Story 1. AC-2, AC-3 and AC-4 are verified here for the cart step. The order and checkout steps are covered by Stories 3 and 4.

## Out of scope

- Re-fetching or refreshing a line's `sku` after add. It is a snapshot, like the price.
- Backfilling carts stored before the change.
- Passing the `sku` from the cart to the order. Checkout copies it in Story 4, and order stores it in Story 3.
- Editing, generating or seeding SKUs, any admin screen, and searching by SKU.
- SKU format or uniqueness rules.
- Changes to prices, totals, payment or identity.
- Changes to the catalog service (Story 1), checkout, order, or any other service.
