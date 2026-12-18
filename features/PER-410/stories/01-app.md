# Story 01-app: Catalog returns `sku` on product lookup and search

**Repo:** `app`

## Overview

The catalog is where a product's SKU originates. This story adds an optional `sku` string to the `Product` the catalog returns, so every later step can carry it forward. Both `GET /products/{product_id}` and `GET /products/search` return it. A product stored without a SKU, or with a null one, returns `sku` as `""` and never causes an error.

The HLD contract applies unchanged. The field is named `sku` and is a string. The empty value is `""`, always present in output and never `null` or omitted. Missing and null input are read as `""`.

This story changes only the catalog service (Python 3.12, FastAPI, Pydantic, `catalog_db`). It adds no code that writes a SKU.

## Acceptance Criteria

1. Given a product that has a SKU, when a client looks it up by id or by search, then the response includes that `sku`. (AC-1)
2. Given an existing product with no SKU (the key is missing or null in storage), when it is looked up by id or by search, then the lookup succeeds and the response has `sku` as an empty string, never an error. (AC-2)

## API changes

Both changes are additive. No endpoint, path or status code changes.

- `GET /products/{product_id}` returns `Product`, which now includes `sku: str`.
  - Example: `{"id": "...", "name": "Widget", "price_minor_units": 1000, "sellable": true, "sku": "WID-001"}`.
  - A product with no SKU returns `"sku": ""`.
  - The 400 (`Invalid ObjectId`) and 404 (`Product not found`) responses are unchanged.
- `GET /products/search?q=...` returns `ProductSearchResponse`, whose `products` is `List[Product]`. Each element includes `sku` the same way.
  - Matching stays on `name` only.
  - The 400 response for a missing or empty `q` is unchanged.
- Swagger picks up the new field from `response_model`. The `get_product` route description is extended to mention `sku`.
- Every existing caller of these endpoints keeps working.
  - Cart calls `GET /products/{product_id}` and reads `sellable` and `price_minor_units`. The extra key is ignored.
  - No code in this story changes the cart.

## Data model changes

- `Product` (Pydantic model in `catalog/models.py`) gains `sku: str = ""`. This is an API model, not a new stored schema.
- The stored product document in `catalog_db.products` may carry an optional `sku` string. This story adds no writer, no migration and no backfill.
  - Documents where `sku` is missing or null are read as `""` by `_to_product`.
  - A stored `sku` is assumed to be a string, as in the HLD. No format or length validation is added.

## File plan

Only existing paths are touched. No new files.

### `catalog/models.py`

#### Function: `class Product`

- This is a model class, not a function. Its fields are:
  ```
  id: str
  name: str = Field(..., min_length=1)
  price_minor_units: int = Field(..., ge=0)
  sellable: bool
  ```
- Add `sku: str = ""` as the last field, after `sellable`. It has no `Field(...)` constraints.
- Leave `ProductSearchResponse` as it is. Its `products: List[Product]` carries the new field into search results.

### `catalog/routes.py`

#### Function: `_to_product`

- Signature: `_to_product(doc: dict) -> Product`. It is unchanged.
- Callers, both unchanged: the list comprehension `[_to_product(doc) for doc in products_collection.find(query)]` in `search_products`, and `return _to_product(doc)` at the end of `get_product`.
- In the `Product(...)` call, add `sku=doc.get("sku") or ""` after the `sellable=doc["sellable"]` argument.
- The `or ""` covers the key being absent (`get` returns `None`), a stored null, and an empty string. Each becomes `""`, which a plain default on the model alone would not do for a stored null.
- Confirm in `catalog/routes.py` that no other code constructs `Product`. The file as read builds it only in `_to_product`.

#### Function: `get_product`

- Logic is unchanged.
- In the `@router.get("/products/{product_id}", ...)` decorator, edit the `description=` string `"Returns the product name, price in minor units, and sellable flag. "` to `"Returns the product name, price in minor units, sellable flag, and sku (an empty string when the product has none). "`. Keep the second sentence about unsellable products as it is.

#### Function: `search_products`

- No code change. It builds its results through `_to_product`, so `sku` appears in each product.
- The regex query on `name` is unchanged.

### `catalog/tests/test_catalog.py`

- Add the two new tests from `## Tests`, after `test_fetch_unsellable_product`.
- Update the existing exact-body assertions. They compare whole product dicts with `==`, so the always-present `sku` key breaks them until the expected dicts change. This is an expected update, not a regression.
  - `test_search_returns_matching_products`: add `"sku": ""` to the expected product dict in `response.json()`. The seeded docs have no `sku` key.
  - `test_fetch_sellable_product`: add `"sku": ""` to the expected dict.
  - `test_fetch_unsellable_product`: add `"sku": ""` to the expected dict.
- No other existing test changes.
  - `test_product_not_found_returns_404` and `test_swagger_ui_lists_catalog_endpoints` are unaffected.
  - `test_database_isolation` only asserts status 200 and the database and collection access, so it is unaffected.
- `setup_function` resets the mocks, including `side_effect`, before each test. The new tests can therefore set `side_effect` or `return_value` freely.

Not touched: `catalog/db.py`, `catalog/main.py`, `catalog/requirements.txt`, `catalog/tests/conftest.py`, and every other service.

## Algorithm notes

Read path for one stored document, shared by lookup and search:

1. A stored document `doc` arrives from `find_one` or from iterating `find`.
2. `_to_product(doc)` builds `Product` from `_id`, `name`, `price_minor_units` and `sellable` as it does today.
3. `sku` is `doc.get("sku") or ""`.
   - `"WID-001"` stays `"WID-001"`.
   - A missing key, `None` or `""` becomes `""`.
4. FastAPI serializes `Product` through `response_model`. Because `sku` is declared on the model, it is always in the JSON.

Clarifications, which add no new acceptance criteria:
- A missing SKU is never an error on either endpoint.
- No lookup, search, ranking or pagination behaviour changes.
- Nothing here writes to `catalog_db`, and no other service's database is accessed.

## Tests

Two tests, matching the breakdown's Verification Approach count (2). Each maps to one acceptance criterion of this story. Both go in `catalog/tests/test_catalog.py` and use the existing `client`, `products_collection` mock and `ObjectId` import. The updates to existing exact-body assertions (see the file plan) are not new tests.

```python
def test_product_with_sku_is_returned_by_lookup_and_search():
    product_id = ObjectId()
    doc = {
        "_id": product_id,
        "name": "Widget",
        "price_minor_units": 1000,
        "sellable": True,
        "sku": "WID-001",
    }
    products_collection.find_one.return_value = doc
    products_collection.find.return_value = [doc]

    lookup = client.get(f"/products/{product_id}")
    search = client.get("/products/search", params={"q": "widget"})

    expected = {
        "id": str(product_id),
        "name": "Widget",
        "price_minor_units": 1000,
        "sellable": True,
        "sku": "WID-001",
    }
    assert lookup.status_code == 200
    assert lookup.json() == expected
    assert search.status_code == 200
    assert search.json() == {"products": [expected]}  # AC-1


def test_product_without_sku_returns_empty_sku_on_lookup_and_search():
    missing_id = ObjectId()
    null_id = ObjectId()
    docs = {
        missing_id: {
            "_id": missing_id,
            "name": "Widget",
            "price_minor_units": 1000,
            "sellable": True,
        },
        null_id: {
            "_id": null_id,
            "name": "Widget Pro",
            "price_minor_units": 2000,
            "sellable": True,
            "sku": None,
        },
    }
    products_collection.find_one.side_effect = lambda query: docs[query["_id"]]
    products_collection.find.return_value = list(docs.values())

    for product_id in (missing_id, null_id):
        lookup = client.get(f"/products/{product_id}")
        assert lookup.status_code == 200
        assert lookup.json()["sku"] == ""

    search = client.get("/products/search", params={"q": "widget"})
    assert search.status_code == 200
    products = search.json()["products"]
    assert [p["id"] for p in products] == [str(missing_id), str(null_id)]
    assert [p["sku"] for p in products] == ["", ""]  # AC-2
```

| # | Test | Story AC | Ticket AC |
|---|---|---|---|
| 1 | `test_product_with_sku_is_returned_by_lookup_and_search` | 1 | AC-1 |
| 2 | `test_product_without_sku_returns_empty_sku_on_lookup_and_search` | 2 | AC-2 |

The ticket's AC-3 and AC-4 are not verified in this story. The catalog neither places orders nor holds purchases in progress. They are covered by Stories 2, 3 and 4.

## Out of scope

- Editing, generating or seeding SKUs, admin screens, and searching by SKU. This story adds no code that writes a SKU, and search keeps matching on `name` only.
- SKU format or uniqueness rules.
- Carrying the `sku` into the cart (Story 2), the order (Story 3) and checkout (Story 4).
- Migrating or backfilling stored product documents.
- Changes to prices, payment or identity.
