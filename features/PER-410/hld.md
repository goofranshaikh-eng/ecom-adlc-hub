# HLD — PER-410: Products have a SKU, kept wherever the product is carried on

## 1. Summary

A product gains one optional field, `sku`: a string, `""` when there is no SKU. The field is added with the same name and type at every step where a product's details are held or passed on:

```
catalog product → cart line → checkout line → OrderRequested event line → stored order item → order API response
```

The change is **additive only**. No endpoint, topic, routing key, queue or collection is added or renamed. Each service reads the field tolerantly: absent or null becomes `""`, never an error. Each service copies the SKU from what it was handed. None reads another service's database.

Stack, as in `repo-context/app.md`:
- Catalog, cart and checkout are Python 3.12 / FastAPI / Pydantic, one MongoDB database each.
- Order is Node.js / Express / Joi, with its own `order_db`.
- Payment and identity do not handle product details and are unchanged.

## 2. Scope and acceptance criteria

The ACs are carried unchanged from `requirements.md`.

| AC | Statement | Where it is met |
|---|---|---|
| AC-1 | **The catalog returns the SKU.** Given a product that has a SKU, when a client looks it up by id or by search, then the response includes that `sku`. | catalog |
| AC-2 | **A product without a SKU still works.** Given an existing product with no SKU, when it is looked up, bought, or ordered, then every step succeeds and the SKU is empty, never an error. | catalog, cart, checkout, order |
| AC-3 | **The SKU reaches the finished order.** Given a product that has a SKU, when a shopper buys it and the order is placed, then the placed order shows that same `sku` on the item. | catalog → cart → checkout → event → order |
| AC-4 | **Work in progress is not broken.** Given a purchase that was started before this change, when it completes after this change, then the order is created, with an empty SKU on its items. | cart, checkout and order read paths |

Out of scope: editing or generating SKUs, admin screens, search by SKU, and price, payment or identity changes.

## 3. Component view

```mermaid
flowchart LR
  C[catalog<br/>Python/FastAPI<br/>catalog_db] -- "HTTP GET /products/{id}<br/>Product + sku" --> K[cart<br/>Python/FastAPI<br/>cart_db]
  K -- "HTTP GET /cart/{id}<br/>lines + sku" --> O[checkout<br/>Python/FastAPI<br/>checkout_db + outbox]
  O -- "OrderRequested<br/>topic ecom.events<br/>order.requested<br/>lines + sku" --> R[order<br/>Node.js/Express<br/>order_db]
  R -- "GET /:id<br/>items + sku" --> Op[store operator / client]
```

| Service | Language | Role for `sku` | Files to change (existing tree) |
|---|---|---|---|
| catalog | Python | Source of truth. Returns `sku` on lookup and search. | `catalog/models.py` (`Product`), `catalog/routes.py` (`_to_product`, route descriptions) |
| cart | Python | Snapshots `sku` onto a line when the item is added. Returns it on cart reads. | `cart/models.py` (`CartLine`), `cart/routes.py` (`add_item`, `_to_cart_response`, `_total_minor_units` only if it rebuilds lines) |
| checkout | Python | Copies `sku` from the cart read into the stored checkout line and into the outbox `OrderRequested` payload. | `checkout/models.py` (`CheckoutLine`), `checkout/routes.py` (`_checkout_lines`, `_payload_lines`) |
| order | Node.js | Accepts `sku` on event lines. Stores it on each item. Returns it on `GET /:id`. | `order/models.js` (`orderLineSchema`), `order/consumer.js` (`orderRequestedSchema`, `buildOrderDoc`), `order/routes.js` (response builder in `GET /:id`, and `createOrderSchema` use in `POST`) |
| payment, identity | — | Unchanged. | none |

No new files are required. Tests extend the existing files in section 8.

## 4. Contract: the `sku` field

One definition applies everywhere:

| Aspect | Rule |
|---|---|
| Name | `sku` (lowercase, snake-case-neutral, identical in every service and in the event) |
| Type | string |
| Empty value | `""`. The field is always present in outputs and is never `null` and never omitted. |
| Tolerated on input | Missing key, `null` and `""` are all read as `""`. |
| Set by | Catalog's stored product document. No code in this change writes or generates a SKU. |
| Format | No format or length validation. Only string-ness is enforced, and only on the event and order write path. |

### 4.1 Catalog API (AC-1, AC-2)

- `Product` gains `sku: str = ""` next to `id`, `name`, `price_minor_units` and `sellable`.
- `ProductSearchResponse.products` is a list of `Product`, so search picks the field up automatically.
- `_to_product(doc)` fills `sku` from the stored document's `sku`, using `""` when the key is absent or null. Both `GET /products/{product_id}` and `GET /products/search` go through this helper. Verify in `catalog/routes.py` that no other code builds a `Product`.
- Stored product documents without a `sku` key keep working. No migration or backfill is performed.
- Search matching stays on `name` only (out of scope: search by SKU).
- Swagger updates automatically from `response_model`. Extend the "Returns the product name, price…" route description to mention `sku`.

### 4.2 Cart (AC-2, AC-3, AC-4)

- `CartLine` gains `sku: str = ""` after `price_snapshot_minor_units`. `CartResponse.lines` carries it.
- **Write.** `add_item` already calls catalog over HTTP to check `sellable` and read the price. In the same call it also reads `sku` from the catalog JSON, using `""` when absent or null (an older catalog during rollout). It stores `sku` on the new line in the same way it stores `price_snapshot_minor_units`.
  - This is a snapshot at add time, the same pattern as the price. It is not re-fetched later, which would be a cross-service read.
  - If `add_item` merges quantity into an existing line, keep the stored line's `sku` as it is, and do not backfill. Verify the merge behaviour in `cart/routes.py`.
- **Read.** `_to_cart_response` builds `CartLine` from stored line dicts and must read `sku` with a default of `""`. Carts stored before this change have lines with no `sku` key and must serialize with `sku: ""`.
- `update_item` (PATCH) changes quantity only and does not call catalog. It preserves whatever `sku` the line holds, including none.
- `GET /cart/{cart_id}` is the only way checkout sees the cart, so the line `sku` surfaces to checkout there.

### 4.3 Checkout (AC-2, AC-3, AC-4)

- `CheckoutLine` gains `sku: str = ""`. `CheckoutRecord.lines` is stored with it.
- `_checkout_lines(lines)` and `_payload_lines(lines)` in `checkout/routes.py` each map cart lines (parsed from the `GET /cart/{id}` JSON) into the stored lines and the `OrderRequested` payload lines. Both must copy `sku` using `line.get("sku") or ""`. Both must change together, so the stored line and the event line cannot diverge. Verify in `checkout/routes.py` that these are the only two mappers.
- The `OrderRequested` outbox row `payload["lines"][i]` becomes `{product_id, quantity, price_snapshot_minor_units, sku}`. Verify the exact existing key names in `_payload_lines`.
- The relay (`checkout/relay.py`) publishes `OutboxRow.payload` untouched. It needs no change. Its exchange `ecom.events` and routing key `order.requested` are unchanged.
- Other checkout code that handles lines is not modified. Verify in `checkout/consumers.py` that the `GET /cart/{id}` call used when handling `OrderCreated` does not build an order payload. `RefundRequested` payloads carry no lines.
- In-flight data:
  - Stored `CheckoutRecord`s with lines lacking `sku` must still load. The Pydantic default covers this wherever the model parses stored lines.
  - Unpublished outbox rows written before the change carry no `sku`. They are published as they are and rely on the order service defaulting.
  - `GET /checkout/{id}` returns no lines, so there is no API change.

### 4.4 Event: `OrderRequested` on `ecom.events` (AC-3, AC-4)

- Same exchange, routing key (`order.requested`) and queue (`order.requested.queue`). No new event type and no version bump.
- Each element of `lines` gains an optional `sku` string, as in 4.3.
- **Compatibility rule.** The consumer treats `sku` as optional. Messages sent before this change, including ones already sitting in `order.requested.queue`, have no `sku` and must be accepted.
- `OrderCreated` (`order.created`) is unchanged. Checkout consumes it only for cart clearing and needs no SKU.

### 4.5 Order service (AC-2, AC-3, AC-4)

- **Validation.** In `order/models.js`, `orderLineSchema` gains `sku: Joi.string().allow('', null).default('')`. `orderRequestedSchema` in `order/consumer.js` must accept the same line shape. Reuse `orderLineSchema` if it is already shared. Otherwise add the same rule in both, so they cannot differ.
  - Check the options on the `validate(msg, {...})` call in `handleOrderRequested`. If the schema rejects unknown keys, the order service would nack and drop new-format messages. See the rollout rule in section 7.
- **Persist.** `buildOrderDoc(msg)` maps the validated lines into stored order items. Each item gets `sku: line.sku ?? ''`, stored in `order_db` only. Verify the stored array name (`lines` or `items`) in `buildOrderDoc` and keep it.
- **Read.** The `GET /:id` response builder in `order/routes.js` returns each item with `sku: item.sku ?? ''`. Orders already stored without a `sku` therefore read as `""`.
- **Direct create.** `POST` in `order/routes.js` also validates with `createOrderSchema` and builds `orderDoc`. Applying the same line schema gives it the same `sku` handling, so the two creation paths stay consistent.
- The idempotency path (`payment_reference` duplicate key, `findOne` of the existing order) and the `OrderCreated` publish are unchanged.

## 5. Data and schema notes

| Store | Change | Existing data |
|---|---|---|
| `catalog_db` products | Optional `sku` field on the product document. Written by whoever seeds the catalog. This change adds no writer. | Documents without `sku` read as `""`. |
| `cart_db` carts | Optional `sku` on each stored line. | Lines without `sku` read as `""`. |
| `checkout_db` checkouts | Optional `sku` on each stored line. | Same. |
| `checkout_db` outbox rows | `payload.lines[].sku` for new rows. | Old rows have none. The consumer defaults them. |
| `order_db` orders | Optional `sku` on each stored item. | Old orders read as `""`. |

- No migration script and no backfill. Every service defaults on read, so existing documents stay valid.
- No cross-database access is added. Each service learns the SKU only from its upstream's HTTP response or message, and writes it only to its own database. The existing `test_database_isolation*` tests keep guarding this.

## 6. Architecture decisions

**ADR-1: The empty SKU is the string `""`, present in every output.**
- Rationale: the ticket says "show an empty SKU", and requirements define empty as present-but-valueless. A single representation avoids `null`, missing and `""` handling in clients and in the Python and Node.js services alike.
- Alternatives rejected: `null`, which forces every consumer to distinguish it from missing; omitting the field, which contradicts "present in the response".

**ADR-2: Tolerant reader in every service. Absent or null on input becomes `""`.**
- Rationale: AC-2 and AC-4 require old products, carts, checkouts and in-flight messages to work with no migration. Defaults at the point of reading satisfy this and need no coordinated data change.
- Consequence: each hop is independently safe if its upstream has not been upgraded.

**ADR-3: Additive message change on the existing event. No new event version or routing key.**
- Rationale: adding an optional field is backward compatible for tolerant consumers. A new routing key or queue would strand in-flight messages.
- Consequence: the order service must accept the field before checkout starts sending it (section 7).

**ADR-4: The SKU is a snapshot, taken when the item is added to the cart.**
- Rationale: it matches how `price_snapshot_minor_units` already works. It means no later call to catalog and no cross-service or cross-database read.
- Consequence: a SKU edited in catalog after add-to-cart does not change carts already holding that product. Editing SKUs is out of scope anyway.

**ADR-5: No backfill of old carts or orders.**
- Rationale: AC-4 explicitly expects an empty SKU for purchases started before the change. Backfilling would need cross-service reads.

## 7. Rollout, compatibility and risks

| # | Risk | Mitigation |
|---|---|---|
| R1 | The order service's Joi schema rejects unknown keys, so a new-format event (with `sku`) is nacked or dropped if order is not yet upgraded. | Release the order tolerance first. Order's change is independent and safe for old messages. The breakdown must sequence the order story before the story that makes checkout emit `sku`, or ship them together. Catalog, cart and checkout-storage changes can go in any order. |
| R2 | Two mapper functions in checkout (`_checkout_lines`, `_payload_lines`) drift, so the stored line has a `sku` but the event does not, or the reverse. | Change both in one story and assert both in tests. |
| R3 | An old catalog (no `sku`) feeds a new cart. | The cart defaults to `""` (ADR-2). Covered by AC-2 tests. |
| R4 | An in-flight cart or checkout, or a queued `OrderRequested`, has no `sku`. | Defaults on read in cart, checkout and order. Covered by AC-4 tests. |
| R5 | Python and Node.js services drift on name or type. | One contract in section 4. Both languages use `sku`, a string, `""`. |
| R6 | A Pydantic `response_model` filters out an extra field, so it silently disappears from a response. | Declare `sku` on `Product`, `CartLine` and `CheckoutLine` explicitly. Tests assert the key is present in each response or message. |

Existing behaviour that must not change: prices, totals, `payment_reference` idempotency, the outbox and relay flow, the `OrderCreated` handling and cart clearing, refunds, payment and identity.

## 8. Tests (one check per AC, mirroring `requirements.md`)

| Check | AC | Where |
|---|---|---|
| Seed a product with a `sku`. `GET /products/{id}` and `GET /products/search` both return that `sku`. | AC-1 | `catalog/tests/test_catalog.py` |
| A product with no `sku` returns `sku: ""` on lookup and search. It is added to a cart with `sku: ""`. It is checked out and ordered with every step succeeding and `sku: ""`. | AC-2 | `catalog/tests/test_catalog.py`, `cart/tests/test_cart.py`, `checkout/tests/test_checkout.py`, `order/tests/consumer.test.js` |
| A product with a `sku` goes through add-to-cart, checkout (outbox payload line has `sku`) and `handleOrderRequested`. The stored and returned order item has the same `sku`. | AC-3 | `cart/tests/test_cart.py`, `checkout/tests/test_checkout.py`, `order/tests/consumer.test.js`, `checkout/tests/test_distributed_checkout.py` (end to end) |
| A cart line with no `sku` serializes with `sku: ""`. A checkout record or outbox payload without `sku` is published. An `OrderRequested` message without `sku` creates the order with item `sku: ""`. | AC-4 | `cart/tests/test_cart.py`, `checkout/tests/test_checkout.py`, `order/tests/consumer.test.js` |

The existing tests use `_FakeAsyncClient` for catalog and cart responses. Extend those payloads with and without `sku` rather than changing the fakes' shape.

## 9. Coverage of the proposed ticket

**PER-410 (repo `app`)** is delivered as four slices, in this dependency order. The breakdown decides the final story boundaries.

| Slice | Contract and schema work | ACs |
|---|---|---|
| Order service | Accept optional `sku` on `OrderRequested` lines. Store and return `sku` on order items, defaulting to `""`. | AC-2, AC-3, AC-4 |
| Catalog | `Product.sku` on lookup and search, defaulting to `""`. | AC-1, AC-2 |
| Cart | `CartLine.sku`. Snapshot from catalog on add. Default `""` on read. | AC-2, AC-3, AC-4 |
| Checkout and event | `CheckoutLine.sku`. Copy from the cart read into the stored line and the `OrderRequested` payload line. | AC-2, AC-3, AC-4 |

The order slice must be released no later than the checkout slice (R1). Every slice keeps working when its upstream does not send a `sku`.

## 10. Deferred

- Any SKU writer, editor or generator, admin screen, and search by SKU.
- SKU format or uniqueness rules.
- Refreshing a cart line's `sku` when catalog data changes (same status as the existing price drift note).
