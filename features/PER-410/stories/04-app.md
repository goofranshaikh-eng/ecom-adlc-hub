# Story 04-app: Checkout copies `sku` into the stored line and the `OrderRequested` event line

**Repo:** `app`

## Overview

Checkout reads the cart over HTTP (`GET /cart/{cart_id}`). It stores its own checkout lines in `checkout_db.checkouts` and writes an unpublished `OrderRequested` outbox row. `checkout/relay.py` publishes that row's `payload` unchanged to exchange `ecom.events` with routing key `order.requested`.

This story adds `sku` to both line mappers in `checkout/routes.py`, so the cart's SKU reaches the stored checkout line and the event line. The order service (Story 3) then stores it and returns it on the placed order.

The HLD contract applies unchanged:
- The field is `sku`, a string.
- The empty value is `""`. It is always present in output and never `null` or omitted.
- A missing or null input is read as `""` and is never an error.

Both mappers, `_checkout_lines` and `_payload_lines`, change in this one story, so the stored line and the event line cannot drift apart.

This story must ship after Story 3 or in the same release. Order's validation rejects unknown line keys until Story 3 lands, so an event carrying `sku` would be nacked and dropped before then.

Only the checkout service changes (Python 3.12, FastAPI, Pydantic, `checkout_db`). Checkout learns the SKU only from the cart's HTTP response and writes it only to its own database and to its own outbox message. No other service's database is read.

### Dependencies

- Story 2: `GET /cart/{cart_id}` is where checkout gets each line's `sku`.
- Story 3: order must accept `sku` on event lines, and must accept the `price_minor_units` key and the `null` `shopper_id` / `email` that checkout already sends. Checkout's `_payload_lines` keeps its existing key names.

## Acceptance Criteria

1. Given a cart line that has a SKU, when the shopper checks out and the order is placed, then the stored checkout line and the `OrderRequested` event line carry that same `sku`, and the placed order shows it on the item. (AC-3)
2. Given a cart line with no SKU (missing or null), when the shopper checks out, then every step succeeds and the stored line and the event line have an empty `sku`, never an error. (AC-2)
3. Given a purchase started before this change (a checkout record or an unpublished outbox row without `sku`), when it completes after this change, then it still loads, is published, and the order is created with an empty `sku` on its items. (AC-4)

## API changes

All changes are additive. No path, method, status code, exchange, routing key or queue changes.

- `POST /checkout` (`checkout` in `checkout/routes.py`): the request and the `CheckoutCreateResponse` response are unchanged. Internally, each line stored on the checkout record and each line in the `OrderRequested` outbox payload gains `sku`.
- `GET /checkout/{checkout_id}` (`get_checkout_status`): unchanged. It returns no lines.
- Event `OrderRequested` on `ecom.events`, routing key `order.requested`: each `payload["lines"][i]` becomes `{product_id, quantity, price_minor_units, sku}`.
  - The price key stays `price_minor_units`.
  - `sku` is always a string, `""` when the cart line has none.
  - There is no new event type, no version bump and no new queue.
- Callers:
  - The only caller of `_checkout_lines` and `_payload_lines` is `checkout`, which passes `cart_data["lines"]`, the `lines` list of the `GET /cart/{cart_id}` JSON.
  - Today that list has no `sku` key on each line, or carries one after Story 2. In both cases the new code gives a string.
  - `checkout/consumers.py` calls `DELETE /cart/{cart_id}` and does not build or read lines.
  - `checkout/relay.py` publishes `OutboxRow.payload` as it finds it, with no change.
- Swagger: `CheckoutCreateResponse` and `CheckoutStatusResponse` are unchanged. The `POST /checkout` description does not need to change.

## Data model changes

- `CheckoutLine` (Pydantic, `checkout/models.py`) gains `sku: str = ""`. `CheckoutRecord.lines` is `List[CheckoutLine]`, so it carries the field.
- Stored checkout documents in `checkout_db.checkouts`: each element of `lines` now includes `sku`.
  - Records written before this change have lines with no `sku` key. They are read as `""` through the model default wherever the model parses them, and no code reads a stored line's `sku` in any other way.
  - No migration and no backfill.
- Outbox rows in `checkout_db.outbox`: `OutboxRow.payload` is an untyped `dict`, so no model change. New rows carry `payload["lines"][i]["sku"]`.
  - Rows written and not yet published before this change have no `sku`. They are published as they are, and the order service defaults them to `""` (Story 3).
  - Rows are never rewritten.
- No other service's database is read or written.

## File plan

Only existing paths are touched. No new files.

### `checkout/models.py`

#### Function: `class CheckoutLine`

- This is a model class, not a function. Its current fields are:
  ```
  product_id: str
  quantity: int
  price_snapshot_minor_units: int
  ```
- Add `sku: str = ""` as the last field, after `price_snapshot_minor_units`. It has no `Field(...)` constraints.
- Leave `CheckoutRecord`, `OutboxRow`, `CheckoutCreateResponse` and `CheckoutStatusResponse` as they are. `CheckoutRecord.lines: List[CheckoutLine]` carries the new field.

### `checkout/routes.py`

#### Function: `_checkout_lines`

- Signature is unchanged: `_checkout_lines(lines: list) -> list`. It returns a list of `CheckoutLine`.
- In the `CheckoutLine(...)` call, after the `price_snapshot_minor_units=line["price_snapshot_minor_units"],` argument, add `sku=line.get("sku") or "",`.
- `line` is a dict parsed from the cart's JSON. `get` plus `or ""` turns a missing key, `None` and `""` into `""`.
- The one caller, `lines=_checkout_lines(cart_lines)` in the `pending_checkout = CheckoutRecord(...)` call inside `checkout`, is unchanged.

#### Function: `_payload_lines`

- Signature is unchanged: `_payload_lines(lines: list) -> list`. It returns a list of dicts.
- In the dict built for each line, which has the keys `product_id`, `quantity` and `price_minor_units`, add `"sku": line.get("sku") or "",` after the `"price_minor_units": line["price_snapshot_minor_units"],` entry.
- Do not rename or remove any existing key. The comment `# OrderRequested carries price_minor_units...` stays accurate, and Story 3 makes the consumer accept this key.
- The one caller, `"lines": _payload_lines(cart_lines),` inside the `payload={...}` of `OutboxRow(event_type="OrderRequested", ...)` in `checkout`, is unchanged.
- Confirm by search in `checkout/routes.py` that these two functions are the only places that map cart lines. As read, they are.

#### Function: `checkout`

- No code change. The cart read, the `_IDEMPOTENT_STATUSES` lookup, the charge call, the `insert_outbox(outbox_row)` call and the status updates are unchanged.
- An existing checkout found by the idempotency lookup is returned as before, so its stored lines and outbox row are not touched.

Not changed, but checked:
- `checkout/relay.py`, `publish_outbox_messages`: it publishes `json.dumps(row["payload"])` and does not read lines.
- `checkout/consumers.py`: it handles `OrderCreated` and clears the cart.
- `checkout/outbox.py`: `insert_outbox` and `mark_published` take the row as given.
- `RefundRequested` payloads carry no lines.

### `checkout/tests/test_checkout.py`

Covers new tests 1 to 3 (code under `## Tests`) and the expected updates to existing assertions. Do not change the shape of `_FakeAsyncClient`, `_FakeResponse`, `setup_function`, `_ship_to`, `_seed_cart` or `_status_checkout`.

#### Function: `test_outbox_carries_order_fields_on_payment_success`

- It asserts the outbox payload. If it compares whole `lines` dicts, add `"sku": ""` to each expected line. The cart fake's seeded lines have no `sku`. Verify in this file.

Other existing tests:
- Any test that compares a whole stored checkout line or a whole outbox payload line with `==` needs `"sku": ""` in the expected dicts. Candidates, to verify in this file: `test_checkout_and_outbox_inserted_atomically`, `test_relay_publishes_outbox_message`, `test_idempotency_duplicate_payment_reference`.
- Assertions on single keys, status codes and the database-isolation scans need no change.
- The always-present `sku` key makes whole-body `==` comparisons fail until updated. This is an expected update, not a regression.

### `checkout/tests/test_distributed_checkout.py`

#### Function: `test_sku_reaches_placed_order` (new)

- One end-to-end case. It follows a SKU from the catalog to the placed order, against live services like the rest of the file. Code is under `## Tests`.
- Existing tests in the file are unchanged. Verify in `_create_cart` how it seeds the catalog product. The new test seeds its own product, so `_create_cart` is not modified.

Not touched: `checkout/relay.py`, `checkout/consumers.py`, `checkout/outbox.py`, `checkout/db.py`, `checkout/main.py`, `checkout/completion_checker.py`, `checkout/rabbitmq_config.py`, `checkout/requirements.txt`, the other checkout tests, and every other service.

## Interfaces

No signature changes.

- `_checkout_lines(lines: list) -> list`: input is the cart's line dicts. Output is `CheckoutLine` objects with `sku: str`.
- `_payload_lines(lines: list) -> list`: input is the cart's line dicts. Output is dicts `{product_id, quantity, price_minor_units, sku}`.
- `CheckoutLine`: gains `sku: str = ""`. It is built only by `_checkout_lines`.
- Event line contract (consumed by `order/consumer.js`, Story 3): `sku` is a string. The consumer also treats missing and `null` as `""`.

## Algorithm notes

Write path inside `checkout`, after this change:

1. Read the cart with `GET /cart/{cart_id}` and take `cart_data["lines"]` as `cart_lines`.
2. Build `lines=_checkout_lines(cart_lines)`. Each stored line gets `sku = line.get("sku") or ""`.
3. After payment is accepted, build the outbox payload with `"lines": _payload_lines(cart_lines)`. Each event line gets the same `sku` expression on the same cart line, so stored and event values are equal.
4. Insert the outbox row and mark the checkout `accepted`, as before.
5. The relay publishes the payload. Order stores the SKU (Story 3).

Old and in-flight data (clarifications, no new acceptance criteria):
- A purchase started before this change has a cart whose stored lines have no `sku`. The cart returns them with `sku: ""` (Story 2), or without the key from a not-yet-upgraded cart service. Checkout turns either into `""` at checkout time.
- A checkout record stored before this change has lines with no `sku`. Nothing re-reads those lines to build an event. If the model parses them, the `""` default applies.
- An outbox row already written without `sku` is not rewritten. The relay publishes it untouched and the order service defaults the SKU to `""` (Story 3), so the order is still created.
- The SKU is a snapshot from the cart. Checkout never calls catalog.
- Prices, totals, the `payment_reference`, the idempotency lookup and the order of the writes are unchanged. Nothing here reads another service's database.

## Tests

Four tests, matching the breakdown's Verification Approach count (4). Each maps to an acceptance criterion of this story.

- Tests 1 to 3 go in `checkout/tests/test_checkout.py`. They reuse that file's existing `client`, `setup_function`, `_seed_cart` and `_ship_to`. They also reuse the `checkouts_collection` and `outbox_collection` from `db` that the file already uses to read stored state.
  - Verify in the file how `test_outbox_carries_order_fields_on_payment_success` reads the stored checkout and the outbox row, and mirror it.
  - Verify that `_seed_cart(cart_id, quantity, price)` returns the same dict that `_FakeAsyncClient.get` serves for that cart. If it returns a copy, set the lines through the store the fake reads.
- Test 4 goes in `checkout/tests/test_distributed_checkout.py`. It seeds its own catalog product directly as test setup. No service code reads another service's database.

```python
# --- checkout/tests/test_checkout.py ---

def _check_out_cart_with_lines(cart_id: str, lines: list):
    """Serve `lines` from the cart fake, check out, return (stored checkout, outbox row)."""
    cart = _seed_cart(cart_id, 1)
    cart["lines"] = lines
    cart["total_minor_units"] = sum(
        line["price_snapshot_minor_units"] * line["quantity"] for line in lines
    )
    response = client.post(
        "/checkout",
        json={
            "cart_id": cart_id,
            "email": "guest@example.com",
            "ship_to": _ship_to(),
        },
    )
    assert response.status_code == 200
    assert response.json()["status"] == "accepted"
    stored = checkouts_collection.find_one({"cart_id": cart_id})
    outbox = outbox_collection.find_one(
        {"payment_reference": stored["payment_reference"]}
    )
    return stored, outbox


def test_checkout_copies_sku_to_stored_line_and_event_line():
    stored, outbox = _check_out_cart_with_lines(
        "cart-sku-1",
        [
            {
                "product_id": "prod1",
                "quantity": 2,
                "price_snapshot_minor_units": 1000,
                "sku": "WID-001",
            }
        ],
    )

    assert stored["lines"][0]["sku"] == "WID-001"
    assert outbox["payload"]["lines"] == [
        {
            "product_id": "prod1",
            "quantity": 2,
            "price_minor_units": 1000,
            "sku": "WID-001",
        }
    ]  # AC-3


def test_checkout_without_cart_sku_gives_empty_sku():
    stored, outbox = _check_out_cart_with_lines(
        "cart-nosku-1",
        [
            {
                "product_id": "prod_missing",
                "quantity": 1,
                "price_snapshot_minor_units": 1000,
            },
            {
                "product_id": "prod_null",
                "quantity": 1,
                "price_snapshot_minor_units": 500,
                "sku": None,
            },
        ],
    )

    assert [line["sku"] for line in stored["lines"]] == ["", ""]
    assert [line["sku"] for line in outbox["payload"]["lines"]] == ["", ""]
    assert [line["product_id"] for line in outbox["payload"]["lines"]] == [
        "prod_missing",
        "prod_null",
    ]  # AC-2


def test_pre_change_checkout_record_and_outbox_row_still_work(monkeypatch):
    import relay
    from models import CheckoutRecord

    now = datetime.utcnow()
    old_record = {
        "checkout_id": "co-old-1",
        "payment_reference": "pay-old-1",
        "cart_id": "cart-old-1",
        "shopper_id": None,
        "email": "guest@example.com",
        "ship_to": {
            "street": "1 Main St",
            "city": "Springfield",
            "postal_code": "12345",
            "country": "USA",
        },
        "lines": [
            {"product_id": "prod1", "quantity": 2, "price_snapshot_minor_units": 1000}
        ],
        "total_minor_units": 2000,
        "status": "accepted",
        "order_id": None,
        "created_at": now,
        "updated_at": now,
    }
    record = CheckoutRecord(**old_record)
    assert record.lines[0].sku == ""

    # An unpublished OrderRequested row written before the change has no sku.
    old_payload = {
        "event_type": "OrderRequested",
        "payment_reference": "pay-old-1",
        "checkout_id": "co-old-1",
        "shopper_id": None,
        "email": "guest@example.com",
        "ship_to": old_record["ship_to"],
        "lines": [
            {"product_id": "prod1", "quantity": 2, "price_minor_units": 1000}
        ],
        "total_minor_units": 2000,
        "timestamp": now.isoformat(),
    }
    old_row = {
        "_id": "row-old-1",
        "event_type": "OrderRequested",
        "payload": old_payload,
        "payment_reference": "pay-old-1",
        "published": False,
    }

    class _Cursor:
        def __init__(self, rows):
            self._rows = rows

        def limit(self, _n):
            return iter(self._rows)

    class _Outbox:
        def find(self, _query):
            return _Cursor([old_row])

    class _Channel:
        def __init__(self):
            self.published = []

        def exchange_declare(self, **kwargs):
            pass

        def confirm_delivery(self):
            pass

        def basic_publish(self, exchange, routing_key, body, properties):
            self.published.append((exchange, routing_key, body))

    class _Connection:
        def __init__(self, channel):
            self._channel = channel

        def channel(self):
            return self._channel

    class _StopRelay(Exception):
        pass

    def _stop(_seconds):
        raise _StopRelay()

    channel = _Channel()
    marked = []
    monkeypatch.setattr(relay, "outbox_collection", _Outbox())
    monkeypatch.setattr(relay, "get_rabbitmq_connection", lambda: _Connection(channel))
    monkeypatch.setattr(relay, "mark_published", marked.append)
    monkeypatch.setattr(relay.time, "sleep", _stop)

    with pytest.raises(_StopRelay):
        relay.publish_outbox_messages()

    assert marked == ["row-old-1"]
    assert len(channel.published) == 1
    exchange, routing_key, body = channel.published[0]
    assert exchange == "ecom.events"
    assert routing_key == "order.requested"
    assert json.loads(body) == old_payload  # published unchanged, no sku added  # AC-4
```

If `test_checkout.py` does not already import `datetime`, `json` and `pytest`, add those imports. Verify in the file.

```python
# --- checkout/tests/test_distributed_checkout.py ---

@pytest.mark.asyncio
async def test_sku_reaches_placed_order():
    import httpx
    from pymongo import MongoClient

    sku = "E2E-SKU-001"
    product_id = str(
        MongoClient(MONGODB_URI)["catalog_db"]["products"].insert_one(
            {
                "name": "E2E Widget",
                "price_minor_units": 1500,
                "sellable": True,
                "sku": sku,
            }
        ).inserted_id
    )

    async with httpx.AsyncClient() as http:
        cart_id = (await http.post(f"{CART_URL}/cart")).json()["cart_id"]
        added = await http.post(
            f"{CART_URL}/cart/{cart_id}/items",
            json={"product_id": product_id, "quantity": 2},
        )
        assert added.status_code == 200
        assert added.json()["lines"][0]["sku"] == sku

        placed = await http.post(
            f"{CHECKOUT_URL}/checkout",
            json={
                "cart_id": cart_id,
                "email": "guest@example.com",
                "ship_to": _ship_to(),
            },
        )
        assert placed.status_code == 200
        checkout_id = placed.json()["checkout_id"]

    def _order_id():
        status = httpx.get(f"{CHECKOUT_URL}/checkout/{checkout_id}").json()
        return status.get("order_id")

    assert _poll_until(lambda: _order_id() is not None)

    # Verify the mount prefix of the order router in order/index.js.
    order = httpx.get(f"{ORDER_URL}/orders/{_order_id()}").json()
    assert [line["sku"] for line in order["lines"]] == [sku]  # AC-3
```

| # | Test | File | Story AC | Ticket AC |
|---|---|---|---|---|
| 1 | `test_checkout_copies_sku_to_stored_line_and_event_line` | `checkout/tests/test_checkout.py` | 1 | AC-3 |
| 2 | `test_checkout_without_cart_sku_gives_empty_sku` | `checkout/tests/test_checkout.py` | 2 | AC-2 |
| 3 | `test_pre_change_checkout_record_and_outbox_row_still_work` | `checkout/tests/test_checkout.py` | 3 | AC-4 |
| 4 | `test_sku_reaches_placed_order` | `checkout/tests/test_distributed_checkout.py` | 1 (end to end, through to the placed order) | AC-3 |

The ticket's AC-1 (catalog returns the `sku`) is verified in Story 1, not here.

## Out of scope

- Changes to `checkout/relay.py`, the exchange, the routing key or the queue, and any new event type or version.
- Changes to the `OrderCreated` handling, cart clearing, refunds, payment, prices or totals.
- Changing the price key `price_minor_units` in the event line. Order tolerates it (Story 3).
- Backfilling checkout records or rewriting existing outbox rows.
- Editing, generating or seeding SKUs, any admin screen, and searching by SKU.
- SKU format or uniqueness rules.
- Changes to the catalog (Story 1), cart (Story 2) and order (Story 3) services, payment, or identity.
