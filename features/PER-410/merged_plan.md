# Merged plan — PER-410

Execution order (1 ticket(s)):

1. `PER-410`

Specs (1): `specs/PER-410.md`

---

## Spec `specs/PER-410.md`

# PER-410 tech stub: Products have a SKU, kept wherever the product is carried on

- repo: `app`
- ticket ACs: AC-1, AC-2, AC-3, AC-4 (unchanged from the ticket and `requirements.md`)

## 1. Stack (from `repo-context/app.md`)

| Service | Language / framework | Database | Role in this change |
|---|---|---|---|
| catalog | Python 3.12 / FastAPI / Pydantic | `catalog_db` | Source of the `sku` |
| cart | Python 3.12 / FastAPI / Pydantic | `cart_db` | Snapshots `sku` onto a line |
| checkout | Python 3.12 / FastAPI / Pydantic | `checkout_db` (checkouts, outbox) | Copies `sku` into the stored line and the event line |
| order | Node.js / Express / Joi | `order_db` | Accepts, stores and returns `sku` on each order item |
| payment, identity | Python / FastAPI | own DBs | Not touched. They hold no product details. |

Test and lint commands are empty in `repo-context`. Tests are the existing per-service test files listed in section 5.

## 2. Contract: the `sku` field

The same definition applies in every service and in the event.

| Aspect | Rule |
|---|---|
| Name | `sku` |
| Type | string |
| Empty value | `""`. It is always present in outputs, never `null`, never omitted. |
| Tolerated on input | Missing key, `null` and `""` are all read as `""`. Never an error. |
| Format | No format or length validation. |
| Writer | Only the stored catalog product document. This change adds no code that writes or generates a SKU. |
| Existing data | No migration and no backfill. Every service defaults on read. |

Outcome per hop (each service gets the SKU only from its upstream's HTTP response or message, and writes it only to its own database):

```
catalog product -> cart line -> checkout line -> OrderRequested line -> stored order item -> GET order response
```

## 3. Changes by service

### 3.1 Order (Node.js), delivered first

Existing facts in `order/`:
- `orderRequestedSchema` in `consumer.js` defines its own inline line schema: `product_id`, `quantity`, `price_snapshot_minor_units`.
- `orderLineSchema` in `models.js` is a different schema: `product_id`, `quantity`, `price_minor_units`. It is used only by `createOrderSchema` for `POST /`. The two are not shared.
- `handleOrderRequested` calls `orderRequestedSchema.validate(msg, { abortEarly: false })`. Joi rejects unknown keys by default, so a line with `sku` is currently nacked without requeue and dropped. This is why order must be released first.

Changes:
- `order/consumer.js`, `orderRequestedSchema` line object: add `sku: Joi.string().allow('').empty(null).default('')`.
- `order/consumer.js`, `buildOrderDoc`: in the `msg.lines.map((line) => ({...}))`, add `sku: line.sku ?? ''` to the object with `product_id`, `quantity` and `price_minor_units`. The stored array stays named `lines`.
- `order/models.js`, `orderLineSchema`: add the same `sku` rule. `createOrderSchema` picks it up, so the direct `POST /` path also stores `sku` through `lines: value.lines`.
- `order/routes.js`, `GET /:order_id`: replace `lines: doc.lines` in the `response` object with `lines: doc.lines.map((line) => ({ ...line, sku: line.sku ?? '' }))`. Orders stored before the change then return `sku: ""`.
- `order/routes.js` swagger comment: add `sku` (string, optional, default `""`) to the `OrderLine` schema. Add `sku` to the `lines` entry of the `POST` example.

**Event price-key mismatch (needed for AC-3).**
- `checkout/routes.py` `_payload_lines` emits each event line with `price_minor_units`. Its comment says the event carries that name.
- The consumer's inline line schema requires `price_snapshot_minor_units`.
- As read from the code, a real event from checkout fails the consumer's validation. The SKU could then never reach an order, so AC-3 could not hold.
- Decision: make the consumer accept either price key and change nothing on the checkout side, so no price name changes and no price value changes.
  - In `orderRequestedSchema`, make both `price_snapshot_minor_units` and `price_minor_units` optional integers `>= 0`, and add `.or('price_snapshot_minor_units', 'price_minor_units')` on the line object.
  - In `buildOrderDoc`, use `price_minor_units: line.price_snapshot_minor_units ?? line.price_minor_units`.
- Dev must first confirm the mismatch in `order/tests/consumer.test.js` (the `orderRequested` helper) and in `checkout/tests/test_checkout.py` (`test_outbox_carries_order_fields_on_payment_success`). If the two sides turn out to agree already, skip this paragraph's change.
- This clarifies what AC-3 needs. It is not a new AC.

### 3.2 Catalog (Python)

- `catalog/models.py`, `Product`: add `sku: str = ""` after `sellable`. `ProductSearchResponse.products` is `List[Product]`, so search gets it too.
- `catalog/routes.py`, `_to_product(doc)`: add `sku=doc.get("sku") or ""` to the `Product(...)` call.
  - `get_product` and `search_products` both build products only through `_to_product`, so both are covered.
  - Search still matches on `name` only.
- `catalog/routes.py`: extend the `get_product` description ("Returns the product name, price in minor units, and sellable flag") to also mention `sku`.

### 3.3 Cart (Python)

- `cart/models.py`, `CartLine`: add `sku: str = ""` after `price_snapshot_minor_units`. `CartResponse.lines` carries it.
- `cart/routes.py`, `add_item`:
  - After `catalog_product = catalog_response.json()`, read `sku = catalog_product.get("sku") or ""`.
  - In the `lines.append({...})` for a new line, add `"sku": sku`.
  - The `if existing_line:` branch only increments `quantity` and is left as is. The first-add snapshot rule already used for the price applies to `sku` too.
- `cart/routes.py`, `_to_cart_response`: `CartLine(**line)` already works, because the model default `""` covers stored lines with no `sku` key. No code change is needed there. Carts created before the change therefore serialize with `sku: ""`.
- `update_item` (PATCH) does not call catalog and keeps each stored line dict as it is. No change.
- `GET /cart/{cart_id}` is how checkout sees the cart, so the line `sku` reaches checkout through it.

### 3.4 Checkout (Python)

- `checkout/models.py`, `CheckoutLine`: add `sku: str = ""`. Stored `CheckoutRecord.lines` without `sku` still load.
- `checkout/routes.py`, `_checkout_lines`: add `sku=line.get("sku") or ""` to the `CheckoutLine(...)` call.
- `checkout/routes.py`, `_payload_lines`: add `"sku": line.get("sku") or ""` to each dict. Both mappers change in the same story so the stored line and the event line cannot diverge.
- The `OrderRequested` outbox payload lines become `{product_id, quantity, price_minor_units, sku}`. The price key is unchanged (see 3.1).
- Unchanged: `checkout/relay.py` (publishes `OutboxRow.payload` as is, same exchange `ecom.events`, same routing key `order.requested`), `checkout/consumers.py` (`OrderCreated` handling and cart clearing), `checkout/outbox.py`, and `GET /checkout/{id}` (returns no lines).
- In-flight data: outbox rows written before the change are published without `sku` and rely on the order defaulting.

## 4. Event contract: `OrderRequested` on `ecom.events`, routing key `order.requested`

- No new topic, queue, routing key or event type, and no version bump.
- Each `lines[]` element gains an optional `sku` string (`""` when none).
- Messages already queued in `order.requested.queue` have no `sku` and must be accepted and turned into orders with `sku: ""` (AC-4).
- `OrderCreated` (`order.created`) is unchanged.

## 5. File touch list (existing paths only, no new files)

| File | Change |
|---|---|
| `order/consumer.js` | `orderRequestedSchema` line `sku`, price-key tolerance, `buildOrderDoc` |
| `order/models.js` | `orderLineSchema` `sku` |
| `order/routes.js` | `GET /:order_id` line mapping, swagger `OrderLine` and example |
| `order/tests/consumer.test.js` | New cases (section 7), existing expectations updated |
| `catalog/models.py` | `Product.sku` |
| `catalog/routes.py` | `_to_product`, route description |
| `catalog/tests/test_catalog.py` | New cases. Existing exact-dict assertions gain `"sku": ""`. |
| `cart/models.py` | `CartLine.sku` |
| `cart/routes.py` | `add_item` snapshot |
| `cart/tests/test_cart.py` | New cases. Existing exact-dict assertions on `lines` gain `"sku": ""`. |
| `checkout/models.py` | `CheckoutLine.sku` |
| `checkout/routes.py` | `_checkout_lines`, `_payload_lines` |
| `checkout/tests/test_checkout.py` | New cases. Update the outbox payload assertions. |
| `checkout/tests/test_distributed_checkout.py` | End-to-end check with a SKU (needs live services, like the rest of that file). |

Not touched: `payment/*`, `identity/*`, `checkout/relay.py`, `checkout/consumers.py`, `checkout/outbox.py`, all `db.py` and `main.py` files, and `*/requirements.txt`.

The existing tests compare whole JSON bodies with `==`, so adding the always-present `sku` key breaks them until updated. These updates are expected and are not a regression.

## 6. Risks

| # | Risk | Mitigation |
|---|---|---|
| R1 | Order drops new-format events (Joi unknown-key rejection) if checkout emits `sku` before order is released. | Release order first. Order's change is safe for old messages. Story order is order, then catalog, then cart, then checkout. |
| R2 | The price-key mismatch (section 3.1) blocks AC-3 regardless of `sku`. | Dev confirms it first, then applies the consumer-side tolerance. |
| R3 | `_checkout_lines` and `_payload_lines` drift apart. | Change both in one story and assert both the stored line and the outbox payload line in tests. |
| R4 | `null` from Joi: `.allow(null)` keeps `null` instead of applying the default. | Use `.empty(null).default('')` plus `?? ''` in builders. A test sends `sku: null`. |
| R5 | A Pydantic `response_model` silently drops a field that is not declared. | `sku` is declared on `Product`, `CartLine` and `CheckoutLine`. Tests assert the key is present. |
| R6 | An old catalog without `sku` feeds a new cart. | `catalog_product.get("sku") or ""`. Covered by the AC-2 test. |
| R7 | A cross-database read slips in. | None is added. The existing `test_database_isolation*` tests and the source scans in them still apply. |

## 7. Verification (one check per AC)

| # | Check | AC | Files |
|---|---|---|---|
| 1 | Seed a product with a `sku`. `GET /products/{id}` and `GET /products/search` both return that `sku`. | AC-1 | `catalog/tests/test_catalog.py` |
| 2 | A product with no `sku` (or `sku: null`) returns `sku: ""` on lookup and search. It is added to a cart with line `sku: ""`. It is checked out and ordered with every step succeeding and the order item `sku: ""`. | AC-2 | `catalog/tests/test_catalog.py`, `cart/tests/test_cart.py`, `checkout/tests/test_checkout.py`, `order/tests/consumer.test.js` |
| 3 | A product with a `sku` goes through add-to-cart (catalog fake returns `sku`), checkout (outbox payload line has the `sku`), and `handleOrderRequested`. The stored order item and the `GET /:order_id` line show the same `sku`. | AC-3 | `cart/tests/test_cart.py`, `checkout/tests/test_checkout.py`, `order/tests/consumer.test.js`, `checkout/tests/test_distributed_checkout.py` |
| 4 | A cart line stored without `sku` serializes with `sku: ""`. A checkout record or outbox payload without `sku` still loads and is published. An `OrderRequested` message without `sku` creates the order with item `sku: ""`. An order stored without `sku` is returned with `sku: ""`. | AC-4 | `cart/tests/test_cart.py`, `checkout/tests/test_checkout.py`, `order/tests/consumer.test.js` |

Test fakes (`_FakeAsyncClient` in cart and checkout tests, `createCollection` and `createHarness` in `consumer.test.js`) keep their shape. Only the payloads they return change, with and without `sku`.

## 8. Out of scope

- Editing or generating SKUs, any admin screen, and search by SKU.
- SKU format or uniqueness rules.
- Refreshing a cart line's `sku` when catalog data changes. The `sku` is a snapshot taken at add time, like `price_snapshot_minor_units`.
- Backfilling old carts, checkouts or orders. AC-4 expects an empty SKU for them.
- Changes to prices, totals, payment, identity, the outbox and relay flow, refunds, or `payment_reference` idempotency.

---

# Story summaries

- `01-app`: Story 01-app: Catalog returns `sku` on product lookup and search
- `02-app`: Story 02-app: Cart lines carry the `sku` snapshotted from catalog
- `03-app`: Story 03-app: Order accepts, stores and returns `sku` on each order item
- `04-app`: Story 04-app: Checkout copies `sku` into the stored line and the `OrderRequested` event line

---

_Single-ticket pack: order is trivial (no multi-split)._
