# Breakdown: PER-410, Products have a SKU, kept wherever the product is carried on

## Execution order

1. Story 1: catalog returns `sku` on lookup and search (`app`)
2. Story 2: cart lines carry the `sku` snapshotted from catalog (`app`)
3. Story 3: order accepts, stores and returns `sku` on each order item (`app`)
4. Story 4: checkout copies `sku` into the stored line and the `OrderRequested` event line (`app`)

Story 3 comes before Story 4 on purpose. Order's Joi schema rejects unknown keys today, so checkout must not emit `sku` until order accepts it. See "Cross-story dependencies".

### Story 1: Catalog returns `sku` on product lookup and search

**Repo:** `app`

#### Context
The catalog is where a product's SKU originates. This story adds an optional `sku` to the product the catalog returns, so every later step has something to carry forward. Products stored without a SKU keep working and show an empty `sku`.

#### Scope
- `catalog/models.py`
- `catalog/routes.py`
- `catalog/tests/test_catalog.py`

#### Implementation Pointers
- `catalog/models.py`, class `Product`: add `sku: str = ""` after `sellable`. `ProductSearchResponse.products` is `List[Product]`, so search picks it up automatically.
- `catalog/routes.py`, helper `_to_product(doc)`: add `sku=doc.get("sku") or ""` to the `Product(...)` call. This turns a missing or null stored value into `""`.
  - `get_product` (`GET /products/{product_id}`) and `search_products` (`GET /products/search`) both build products only through `_to_product`. Confirm that no other code builds a `Product`.
  - Search keeps matching on `name` only.
- `catalog/routes.py`, `get_product` route description ("Returns the product name, price in minor units, and sellable flag"): extend it to mention `sku`.
- `catalog/tests/test_catalog.py`: existing assertions compare whole product bodies with `==`. Add `"sku": ""` to the expected dicts for seeded products that have no SKU. This is an expected update, not a regression.

#### Acceptance Criteria
1. Given a product that has a SKU, when a client looks it up by id or by search, then the response includes that `sku`. (AC-1)
2. Given an existing product with no SKU (the key is missing or null in storage), when it is looked up by id or by search, then the lookup succeeds and the response has `sku` as an empty string, never an error. (AC-2)

#### Dependencies
`None`

#### Out of Scope
- Editing, generating or seeding SKUs, admin screens, and searching by SKU. This story adds no code that writes a SKU.
- Carrying the `sku` into the cart (Story 2), the order (Story 3) and checkout (Story 4).

#### Verification Approach
2 tests, both in `catalog/tests/test_catalog.py`:
1. A seeded product with a `sku`: `GET /products/{id}` and `GET /products/search` both return that `sku`. (AC-1)
2. A seeded product with no `sku` key and one with `sku: null`: lookup and search both succeed and return `sku: ""`. (AC-2)

The existing exact-body assertions are updated alongside these tests, so they are not counted as new tests.

### Story 2: Cart lines carry the `sku` snapshotted from catalog

**Repo:** `app`

#### Context
The cart already snapshots the price from catalog when an item is added. This story snapshots the `sku` the same way, so checkout can read it from the cart. Carts stored before the change must still load and show an empty `sku`.

#### Scope
- `cart/models.py`
- `cart/routes.py`
- `cart/tests/test_cart.py`

#### Implementation Pointers
- `cart/models.py`, class `CartLine`: add `sku: str = ""` after `price_snapshot_minor_units`. `CartResponse.lines` carries it.
- `cart/routes.py`, `add_item`:
  - After `catalog_product = catalog_response.json()`, read `sku = catalog_product.get("sku") or ""`. This covers an older catalog that sends no `sku`.
  - In the `lines.append({...})` for a new line, add `"sku": sku`.
  - Leave the `if existing_line:` branch alone. It only increments `quantity`, so the first-add snapshot rule that applies to the price applies to `sku` too.
- `cart/routes.py`, `_to_cart_response`: no code change. `CartLine(**line)` uses the model default `""` for stored lines that have no `sku` key.
- `cart/routes.py`, `update_item` (PATCH) does not call catalog and keeps each stored line as it is. No change.
- `cart/tests/test_cart.py`: existing assertions that compare whole `lines` bodies gain `"sku": ""`. Extend the `_FakeAsyncClient` catalog payloads with and without `sku`. Do not change the fake's shape.

#### Acceptance Criteria
1. Given a product that has a SKU, when a shopper adds it to a cart, then the cart line shows that same `sku`. (AC-3)
2. Given a product whose catalog response has no SKU (missing or null), when it is added to a cart, then the add succeeds and the cart line has an empty `sku`, never an error. (AC-2)
3. Given a cart started before this change whose stored lines have no `sku`, when the cart is read, then it succeeds and each line has an empty `sku`. (AC-4)

#### Dependencies
- Story 1: catalog supplies the `sku` that the cart snapshots. The cart code and its tests use a fake catalog and can be built without Story 1, but the SKU only flows end to end once Story 1 is in.

#### Out of Scope
- Re-fetching or refreshing a line's `sku` after add. It is a snapshot, like the price.
- Backfilling carts stored before the change.
- Passing the `sku` from the cart to the order (Stories 3 and 4).

#### Verification Approach
3 tests, all in `cart/tests/test_cart.py`:
1. The catalog fake returns a `sku`. Add the item, then `GET /cart/{id}`: the line shows that `sku`. (AC-3)
2. The catalog fake returns no `sku`, and separately `sku: null`. The add succeeds and the line `sku` is `""`. (AC-2)
3. A cart whose stored lines were written without `sku` (inserted directly into the test cart store) is read: the response succeeds and each line has `sku: ""`. (AC-4)

### Story 3: Order accepts, stores and returns `sku` on each order item

**Repo:** `app`

#### Context
The order service is a Node.js service with its own database. It builds orders from the `OrderRequested` event. This story makes it accept an optional `sku` on each event line, keep it on the stored order item, and return it when the order is read. It must be done before checkout starts sending `sku`, because today Joi rejects unknown keys and would drop new-format messages. It also makes sure an event from checkout can be turned into an order at all.

#### Scope
- `order/consumer.js`
- `order/models.js`
- `order/routes.js`
- `order/tests/consumer.test.js`

#### Implementation Pointers
- `order/consumer.js`, `orderRequestedSchema` (the inline `lines` item schema):
  - Add `sku: Joi.string().allow('').empty(null).default('')`. `.empty(null)` makes a null value take the default instead of staying null.
  - Price key (needed for AC-3): checkout's `_payload_lines` emits `price_minor_units`, while this schema requires `price_snapshot_minor_units`. First confirm the mismatch in the `orderRequested` helper in `order/tests/consumer.test.js` and in `checkout/tests/test_checkout.py` (`test_outbox_carries_order_fields_on_payment_success`). If it is real, make both `price_snapshot_minor_units` and `price_minor_units` optional integers `>= 0` and add `.or('price_snapshot_minor_units', 'price_minor_units')` on the line object. If the two sides already agree, skip this price-key change.
- `order/consumer.js`, `buildOrderDoc`: in the `msg.lines.map((line) => ({...}))`, add `sku: line.sku ?? ''`. If the price key was relaxed above, set `price_minor_units: line.price_snapshot_minor_units ?? line.price_minor_units`. The stored array stays named `lines`.
- `order/models.js`, `orderLineSchema` (used by `createOrderSchema` for `POST /`): add the same `sku` rule, so the direct create path stores `sku` through `lines: value.lines`.
- `order/routes.js`, `GET /:order_id`: in the `response` object, replace `lines: doc.lines` with `lines: doc.lines.map((line) => ({ ...line, sku: line.sku ?? '' }))`. Orders stored before the change then return `sku: ""`.
- `order/routes.js` swagger comment: add `sku` (string, optional, default `""`) to the `OrderLine` schema, and add `sku` to the `lines` entry of the `POST` example.
- `order/tests/consumer.test.js`: update existing expectations that compare whole stored or returned lines. Keep the shape of `createCollection` and `createHarness`.

#### Acceptance Criteria
1. Given an order request whose line has a SKU, when the order is placed, then the stored order item and the order returned by `GET /:order_id` show that same `sku`. (AC-3)
2. Given an order request whose line has no `sku` (missing or null), when the order is placed, then the order is created and its item has an empty `sku`, never an error. (AC-2)
3. Given an order request sent before this change (no `sku`, and possibly the price key checkout actually sends), when it is consumed after this change, then the order is created with an empty `sku` on its items. (AC-4)
4. Given an order already stored without a `sku` on its items, when it is read, then the response succeeds and each item has an empty `sku`. (AC-2)

#### Dependencies
`None`

#### Out of Scope
- Making checkout emit `sku` on the event line (Story 4).
- Any change to payment, `payment_reference` idempotency, or the `OrderCreated` publish.
- Backfilling stored orders.
- Any SKU editing or search.

#### Verification Approach
4 tests, all in `order/tests/consumer.test.js`:
1. `handleOrderRequested` with a line that has a `sku`: the stored item has it, and the `GET /:order_id` response line shows the same `sku`. (AC-3)
2. `handleOrderRequested` with a line that has no `sku`, and with `sku: null`: the order is created and the item `sku` is `""`. (AC-2)
3. `handleOrderRequested` with an old-format line (no `sku`) using checkout's price key `price_minor_units`, and with `price_snapshot_minor_units`: both create the order with item `sku: ""`. (AC-4)
4. An order document stored without `sku` on its lines is fetched through `GET /:order_id`: the response lines have `sku: ""`. (AC-2)

### Story 4: Checkout copies `sku` into the stored line and the `OrderRequested` event line

**Repo:** `app`

#### Context
Checkout reads the cart over HTTP, stores its own checkout lines, and writes an `OrderRequested` outbox row that the relay publishes. This story keeps the `sku` from the cart on both the stored line and the event line, so the placed order shows it (Story 3). It must follow Story 3, so that order accepts the new field.

#### Scope
- `checkout/models.py`
- `checkout/routes.py`
- `checkout/tests/test_checkout.py`
- `checkout/tests/test_distributed_checkout.py`

#### Implementation Pointers
- `checkout/models.py`, class `CheckoutLine`: add `sku: str = ""`. Stored `CheckoutRecord.lines` without `sku` still load through the default.
- `checkout/routes.py`, `_checkout_lines`: add `sku=line.get("sku") or ""` to the `CheckoutLine(...)` call.
- `checkout/routes.py`, `_payload_lines`: add `"sku": line.get("sku") or ""` to each line dict. The existing key names, including the price key, stay as they are. This story owns both mappers, so the stored line and the event line cannot diverge.
- Not changed, but check them: `checkout/relay.py` (publishes `OutboxRow.payload` as it is, on exchange `ecom.events` with routing key `order.requested`), `checkout/consumers.py` (`OrderCreated` handling and cart clearing), `checkout/outbox.py`, and `GET /checkout/{id}` (returns no lines).
- `checkout/tests/test_checkout.py`: update existing outbox payload assertions (for example `test_outbox_carries_order_fields_on_payment_success`) to expect the `sku` key. Extend the `_FakeAsyncClient` cart payloads with and without `sku`. Do not change the fake's shape.
- `checkout/tests/test_distributed_checkout.py`: add one end-to-end case that follows a SKU from catalog to the placed order. Like the rest of that file it needs live services.

#### Acceptance Criteria
1. Given a cart line that has a SKU, when the shopper checks out and the order is placed, then the stored checkout line and the `OrderRequested` event line carry that same `sku`, and the placed order shows it on the item. (AC-3)
2. Given a cart line with no SKU (missing or null), when the shopper checks out, then every step succeeds and the stored line and the event line have an empty `sku`, never an error. (AC-2)
3. Given a purchase started before this change (a checkout record or an unpublished outbox row without `sku`), when it completes after this change, then it still loads, is published, and the order is created with an empty `sku` on its items. (AC-4)

#### Dependencies
- Story 2: the cart read (`GET /cart/{id}`) is where checkout gets each line's `sku`.
- Story 3: order must accept `sku` on event lines before checkout emits it, because order's validation rejects unknown keys today.

#### Out of Scope
- Changes to the relay, the exchange, the routing key or the queue, and any new event type or version.
- Changes to the `OrderCreated` handling, refunds, payment, prices or totals.
- Backfilling checkout records or rewriting existing outbox rows.

#### Verification Approach
4 tests:
1. In `checkout/tests/test_checkout.py`, the cart fake returns a line with a `sku`: the stored checkout line and the outbox payload line both carry it. (AC-3)
2. In `checkout/tests/test_checkout.py`, the cart fake returns a line with no `sku` and one with `sku: null`: checkout succeeds and both the stored line and the outbox payload line have `sku: ""`. (AC-2)
3. In `checkout/tests/test_checkout.py`, a checkout record stored without `sku` on its lines loads, and an outbox row written without `sku` is published unchanged by the relay path. (AC-4)
4. In `checkout/tests/test_distributed_checkout.py`, an end-to-end purchase of a product with a `sku` (live services, same as the rest of that file): the placed order shows the same `sku` on the item. (AC-3)

## Cross-story dependencies

- Release order: Story 1, Story 2, Story 3, Story 4. Stories 1 to 3 can be built independently, because each service defaults a missing `sku` to `""`. Story 4 must ship after Story 3, or in the same release.
- The planner focus listed order last. It is placed before checkout instead, because order's schema rejects unknown keys today and would drop new-format events. Putting order before checkout is the safe rollout and keeps the other planned dependencies (catalog, then cart) as asked.
- Every story keeps its service working when its upstream sends no `sku`. Each story has a test for that case.
- Coverage of the ticket's acceptance criteria:

| AC | Stories |
|---|---|
| AC-1 | Story 1 |
| AC-2 | Stories 1, 2, 3, 4 |
| AC-3 | Stories 2, 3, 4 |
| AC-4 | Stories 2, 3, 4 |

## Risks

- **Event drop on rollout:** if checkout ships before order, new-format events are nacked and lost. Mitigation: the Story 3 then Story 4 order.
- **Price-key mismatch:** the consumer expects `price_snapshot_minor_units` and checkout emits `price_minor_units` (as read from the code). If real, it blocks AC-3 regardless of `sku`. Story 3 confirms it first and fixes it on the consumer side only.
- **Mapper drift in checkout:** `_checkout_lines` and `_payload_lines` could diverge. Mitigation: both are in Story 4, and its tests check both.
- **Null handling:** a Joi `.allow(null)` rule keeps `null` instead of applying the default. Mitigation: Story 3 uses `.empty(null).default('')` plus `?? ''`, with a test that sends `sku: null`.
- **Silently dropped field:** a Pydantic `response_model` omits fields it does not declare. Mitigation: `sku` is declared on `Product`, `CartLine` and `CheckoutLine`, and tests assert the key is present.
- **Existing tests break on purpose:** whole-body `==` assertions fail once the always-present `sku` key is added. Each story updates the assertions of its own service.

## Open questions

- None that decide an acceptance criterion. The price-key mismatch is resolved in Story 3: confirm it, then make the consumer accept either key. If the code shows the two sides already agree, that part of Story 3 is skipped and its test 3 still checks both price keys.
