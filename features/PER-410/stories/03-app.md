# Story 03-app: Order accepts, stores and returns `sku` on each order item

**Repo:** `app`

## Overview

The order service (Node.js, Express, Joi, its own `order_db`) builds orders from the `OrderRequested` event on `ecom.events` (routing key `order.requested`). This story makes it:

- accept an optional `sku` on each event line,
- keep it on the stored order item, and
- return it when the order is read.

The HLD contract applies unchanged:

- The field is named `sku` and is a string.
- The empty value is `""`. It is always present in output and never `null` or omitted.
- A missing or null input is read as `""` and is never an error.

This story ships **before** the checkout story (Story 4). `orderRequestedSchema` has no unknown-key allowance. Joi rejects unknown keys by default, so `handleOrderRequested` would nack and drop a line that carries `sku`.

**Event-shape fix needed for AC-3.** `checkout/routes.py`, `_payload_lines`, emits each event line with `price_minor_units`, and a comment there notes that the event uses that name. `orderRequestedSchema` requires `price_snapshot_minor_units`, so as the code reads today, an event built by checkout fails validation.

In the same `OrderRequested` payload, checkout sets `shopper_id` to `None` for a guest and `email` to `None` when none is given. `json.dumps` turns these into `null`, and the consumer's `Joi.string()` rejects `null`.

This story therefore makes the consumer tolerate both quirks:

- It accepts either price key.
- It treats a `null` `shopper_id` or `email` as absent.

No price name or price value changes on the checkout side. These are clarifications of what AC-3 needs, not new acceptance criteria.

## Acceptance Criteria

1. Given an order request whose line has a SKU, when the order is placed, then the stored order item and the order returned by `GET /:order_id` show that same `sku`. (AC-3)
2. Given an order request whose line has no `sku` (missing or null), when the order is placed, then the order is created and its item has an empty `sku`, never an error. (AC-2)
3. Given an order request sent before this change (no `sku`, and possibly the price key checkout actually sends), when it is consumed after this change, then the order is created with an empty `sku` on its items. (AC-4)
4. Given an order already stored without a `sku` on its items, when it is read, then the response succeeds and each item has an empty `sku`. (AC-2)

## API changes

All changes are additive. No path, method, status code, exchange, routing key or queue changes.

- **Event `OrderRequested`** (consumed from `order.requested.queue`):
  - Each `lines[]` element may carry `sku`. A missing key, `null` and `""` all read as `""`. A non-string value (for example a number) fails validation, and the message is nacked without requeue as for any other invalid message.
  - Each `lines[]` element may carry `price_snapshot_minor_units` or `price_minor_units`, at least one of them, as an integer `>= 0`. If both are present, `price_snapshot_minor_units` wins.
  - `shopper_id` and `email` may be `null`, which is read as absent.
  - `OrderCreated` (`order.created`) is unchanged.
- **`GET /:order_id`** (`order/routes.js`, `router.get('/:order_id', ...)`): every element of `lines` in the 200 response includes `sku`. It is `""` for an order stored without one. The 400, 404 and 500 responses are unchanged. Verify the mount prefix in `order/index.js`.
- **`POST /`** (`order/routes.js`, `router.post('/', ...)`): each element of `lines` in the request body may carry an optional `sku` string. The response `{ order_id }` is unchanged.
- Existing callers:
  - Checkout's `relay.py` publishes the event. It does not call order over HTTP.
  - No code in this repo calls `GET /:order_id` except tests.
  - Swagger comments in `order/routes.js` are updated so `/docs` shows the field.

## Data model changes

- The stored order document in `order_db.orders` keeps its shape. The array stays named `lines`. Each element is now `{ product_id, quantity, price_minor_units, sku }`.
  - Orders written after this change always carry `sku` (`""` when none was sent).
  - Orders stored before this change have no `sku` and are read as `""` by the `GET` handler.
  - No migration and no backfill.
- `orderLineSchema` (Joi, `order/models.js`) gains `sku`. `createOrderSchema` uses it through `lines`.
- `orderRequestedSchema` (Joi, `order/consumer.js`) gains the same `sku` rule on its inline line schema. It also gains the price-key and `null` tolerance described above.
- No other service's database is read or written. The `payment_reference` unique-index idempotency path is unchanged.

## Interfaces

No exported signature changes.

- `handleOrderRequested(channel, rabbitMsg, deps = {})` in `order/consumer.js`: unchanged.
- `buildOrderDoc(msg)` in `order/consumer.js`: it is not exported and has one caller, `handleOrderRequested`, which passes the validated `value`. The return shape gains `sku` on each line.
- `orderRequestedSchema`, `createOrderSchema` and `orderLineSchema`: still exported under the same names. Only their accepted input widens.
- The `GET /:order_id` handler: unchanged signature, richer response.

## File plan

Only existing paths are touched. No new files.

### `order/consumer.js`

#### Function: `orderRequestedSchema` (a Joi constant)

- The inline `lines` item is `Joi.object({ product_id, quantity, price_snapshot_minor_units })`.
- In that item, replace `price_snapshot_minor_units: Joi.number().integer().min(0).required(),` with two optional keys: `price_snapshot_minor_units: Joi.number().integer().min(0),` and `price_minor_units: Joi.number().integer().min(0),`.
- After the closing `}` of that inline item object (the `Joi.object({...})` passed to `.items(`), chain `.or('price_snapshot_minor_units', 'price_minor_units')`. `.or` checks that the key is present, not truthy, so a price of `0` is valid.
- Add `sku: Joi.string().allow('').empty(null).default('')` to the same item, after the price keys. `.empty(null)` makes a `null` take the default instead of staying `null`, and `.allow('')` keeps an explicit empty string valid.
- At the top level of the schema, change `shopper_id: Joi.string().trim().min(1),` to `shopper_id: Joi.string().trim().min(1).empty(null),`. Make the same change to `email`. Checkout sends `null` for the one that does not apply.
- Leave every other key unchanged.
- `handleOrderRequested` calls `orderRequestedSchema.validate(msg, { abortEarly: false })` and passes the returned `value` to `buildOrderDoc`. The defaults and `empty(null)` rules therefore apply to what `buildOrderDoc` sees.

#### Function: `buildOrderDoc`

- Signature is unchanged: `buildOrderDoc(msg)`.
- In the `msg.lines.map((line) => ({...}))` object, which currently reads `product_id: line.product_id, quantity: line.quantity, price_minor_units: line.price_snapshot_minor_units,`, replace the price line with `price_minor_units: line.price_snapshot_minor_units ?? line.price_minor_units,`. Use `??`, not `||`, so a price of `0` is kept.
- Add `sku: line.sku ?? '',` after that price line. After Joi the value is already a string, and `?? ''` is a defensive default.
- The stored array stays named `lines`. The `if (msg.shopper_id)` and `if (msg.email)` checks already skip an absent value, so nothing changes there.

#### Function: `handleOrderRequested`

- No code change. Validation, the `existingOrder` lookup by `payment_reference`, the duplicate-key `11000` branch, `publishOrderCreated` and the ack/nack logic stay as they are.

### `order/models.js`

#### Function: `orderLineSchema` (a Joi constant)

- Add `sku: Joi.string().allow('').empty(null).default(''),` after `price_minor_units: Joi.number().integer().min(0).required(),`. It is the same rule as in `consumer.js`.
- `createOrderSchema` uses `lines: Joi.array().items(orderLineSchema)...`, so the direct create path picks it up. `POST /` stores `lines: value.lines`, so it stores `sku` with no change in `routes.js`.
- Leave `shipToSchema` and `createOrderSchema` unchanged. Any existing test that validates through `createOrderSchema` and checks only `error` is unaffected. If one compares the returned `value`, update its expected lines to include `sku: ''`. Verify in `order/tests/consumer.test.js`.

### `order/routes.js`

#### Function: `router.get('/:order_id', ...)` handler

- In the `response` object, replace `lines: doc.lines,` with `lines: doc.lines.map((line) => ({ ...line, sku: line.sku ?? '' })),`.
- `??` turns a missing key and a stored `null` into `""` and keeps a stored string. The 200, 400, 404 and 500 paths are otherwise unchanged.

#### Function: swagger comment for `components.schemas.OrderLine` and the `POST /orders` example

- Add to `OrderLine.properties`:
  ```
  sku:
    type: string
    default: ""
    description: Product SKU. Empty string when the product has none.
  ```
  Keep `required: [product_id, quantity, price_minor_units]` as it is.
- In the `POST` example, add `sku: WID-001` to the `lines` entry that has `product_id: prod1`.
- `OrderResponse.lines` refers to `OrderLine`, so the response schema picks it up.

#### Function: `router.post('/', ...)` handler

- No code change. `value.lines` already carries `sku` after `orderLineSchema` validation.

### `order/tests/consumer.test.js`

- Add the four tests and the local helper `fetchOrder` from `## Tests`. They reuse the file's existing helpers `orderRequested`, `rabbitMessage`, `createCollection`, `createHarness` and the existing `handleOrderRequested` import. Do not change the shape of any helper. Verify the exact names the harness exposes (`channel`, `deps`, `acks`, `nacks`, `published`) in `createHarness`. Also verify what `orderRequested(overrides)` puts in `shopper_id` and `email` by default, and that overrides replace those keys.
- Update existing assertions that compare whole stored or returned lines. A stored line now has `sku: ''`. Verify each such assertion in the file.
- The existing tests that use `price_snapshot_minor_units` keep passing, because the schema still accepts that key.

Not touched: `order/db.js`, `order/index.js`, `order/rabbitmq.js`, `order/package.json`, and every other service.

## Algorithm notes

Consume path:

1. Parse the message. A parse failure is nacked without requeue, as before.
2. Validate with `orderRequestedSchema`.
   - For each line, `sku` missing or `null` becomes `""`. A string is kept. A non-string fails validation.
   - For each line, at least one of the two price keys must be present. Otherwise validation fails, as it does today when the price is missing.
   - `shopper_id` or `email` set to `null` is treated as absent.
3. `buildOrderDoc(value)` maps each line to `{ product_id, quantity, price_minor_units, sku }`. The price comes from `price_snapshot_minor_units` when present, otherwise from `price_minor_units`.
4. The existing find-or-insert by `payment_reference`, the `OrderCreated` publish and the ack follow, unchanged.

Read path (`GET /:order_id`):

1. Find the order by `_id`.
2. Return each stored line with `sku` set to its stored string, or to `""` when it is missing or null.

Clarifications, which add no new acceptance criteria:

- Messages already sitting in `order.requested.queue` before the change have no `sku` and are accepted. They produce orders with `sku: ""`.
- An existing duplicate message for an order that already exists is handled as before. It does not rewrite the stored order, so it does not add a `sku`.
- The two creation paths (event and direct `POST /`) apply the same `sku` rule through the shared meaning of `""`.
- Nothing here reads another service's database or calls another service.

## Tests

Four tests, matching the breakdown's Verification Approach count (4). Each maps to one acceptance criterion of this story. All go in `order/tests/consumer.test.js`, using the file's existing helpers. Check each against the real helper signatures.

`fetchOrder` is a small local helper, not a test. It calls the `GET /:order_id` handler directly with a given collection, with no HTTP server.

```js
// Calls the GET /:order_id handler with the given collection, no HTTP server.
async function fetchOrder(collection, orderId) {
  const db = require('../db');
  const original = db.getOrdersCollection;
  db.getOrdersCollection = () => collection;
  delete require.cache[require.resolve('../routes')];
  const router = require('../routes'); // destructures db.getOrdersCollection at load
  db.getOrdersCollection = original;

  const layer = router.stack.find(
    (l) => l.route && l.route.path === '/:order_id' && l.route.methods.get,
  );
  const res = {
    statusCode: 200,
    body: undefined,
    status(code) { this.statusCode = code; return this; },
    json(body) { this.body = body; return this; },
  };
  await layer.route.stack[0].handle({ params: { order_id: orderId } }, res);
  return res;
}

test('order line sku is stored and returned', async () => {
  const collection = createCollection();
  const harness = createHarness(collection);
  const payload = orderRequested({
    payment_reference: 'pay_sku_1',
    lines: [
      { product_id: 'prod1', quantity: 2, price_snapshot_minor_units: 1000, sku: 'WID-001' },
    ],
  });

  await handleOrderRequested(harness.channel, rabbitMessage(payload), harness.deps);

  const order = collection.orders.find((o) => o.payment_reference === 'pay_sku_1');
  assert.equal(order.lines[0].sku, 'WID-001');
  const res = await fetchOrder({ findOne: async () => order }, order._id.toString());
  assert.equal(res.statusCode, 200);
  assert.equal(res.body.lines[0].sku, 'WID-001'); // AC-3
});

test('order line without sku or with null sku gets an empty sku', async () => {
  const collection = createCollection();
  const harness = createHarness(collection);
  const missing = orderRequested({
    payment_reference: 'pay_nosku_1',
    lines: [{ product_id: 'prod1', quantity: 1, price_snapshot_minor_units: 1000 }],
  });
  const nulled = orderRequested({
    payment_reference: 'pay_nosku_2',
    lines: [{ product_id: 'prod2', quantity: 1, price_snapshot_minor_units: 500, sku: null }],
  });

  await handleOrderRequested(harness.channel, rabbitMessage(missing), harness.deps);
  await handleOrderRequested(harness.channel, rabbitMessage(nulled), harness.deps);

  assert.equal(harness.nacks.length, 0);
  assert.equal(collection.orders.length, 2);
  for (const ref of ['pay_nosku_1', 'pay_nosku_2']) {
    const order = collection.orders.find((o) => o.payment_reference === ref);
    assert.equal(order.lines[0].sku, '');
  } // AC-2
});

test('event from before the change is consumed with an empty sku', async () => {
  const collection = createCollection();
  const harness = createHarness(collection);
  // Shape checkout emits today: price_minor_units, and null for the unused identity field.
  const checkoutShaped = orderRequested({
    payment_reference: 'pay_old_1',
    shopper_id: null,
    email: 'guest@example.com',
    lines: [{ product_id: 'prod1', quantity: 2, price_minor_units: 1500 }],
  });
  const snapshotShaped = orderRequested({
    payment_reference: 'pay_old_2',
    lines: [{ product_id: 'prod2', quantity: 1, price_snapshot_minor_units: 0 }],
  });

  await handleOrderRequested(harness.channel, rabbitMessage(checkoutShaped), harness.deps);
  await handleOrderRequested(harness.channel, rabbitMessage(snapshotShaped), harness.deps);

  assert.equal(harness.nacks.length, 0);
  const first = collection.orders.find((o) => o.payment_reference === 'pay_old_1');
  assert.equal(first.lines[0].sku, '');
  assert.equal(first.lines[0].price_minor_units, 1500);
  assert.equal(first.shopper_id, undefined);
  assert.equal(first.email, 'guest@example.com');
  const second = collection.orders.find((o) => o.payment_reference === 'pay_old_2');
  assert.equal(second.lines[0].sku, '');
  assert.equal(second.lines[0].price_minor_units, 0); // AC-4
});

test('stored order without sku is returned with an empty sku', async () => {
  const withoutKey = {
    _id: new ObjectId(),
    payment_reference: 'pay_stored_1',
    ship_to: { street: '1 Main St', city: 'Springfield', postal_code: '12345', country: 'USA' },
    lines: [{ product_id: 'prod1', quantity: 2, price_minor_units: 1000 }],
    total_minor_units: 2000,
    created_at: new Date(),
  };
  const withNull = {
    ...withoutKey,
    _id: new ObjectId(),
    lines: [{ product_id: 'prod1', quantity: 2, price_minor_units: 1000, sku: null }],
  };

  for (const doc of [withoutKey, withNull]) {
    const res = await fetchOrder({ findOne: async () => doc }, doc._id.toString());
    assert.equal(res.statusCode, 200);
    assert.equal(res.body.lines[0].sku, '');
    assert.equal(res.body.lines[0].price_minor_units, 1000);
  } // AC-2
});
```

| # | Test | Story AC | Ticket AC |
|---|---|---|---|
| 1 | order line sku is stored and returned | 1 | AC-3 |
| 2 | order line without sku or with null sku gets an empty sku | 2 | AC-2 |
| 3 | event from before the change is consumed with an empty sku | 3 | AC-4 |
| 4 | stored order without sku is returned with an empty sku | 4 | AC-2 |

The ticket's AC-1 (catalog returns the `sku`) is not verified in this story. It is covered by Story 1.

## Out of scope

- Making checkout emit `sku` on the event line (Story 4).
- Any change to payment, `payment_reference` idempotency, the `OrderCreated` publish, the outbox or the relay.
- Backfilling stored orders.
- Editing, generating or seeding SKUs, admin screens, searching by SKU, and SKU format or uniqueness rules.
- Changes to prices, totals, payment or identity. The price-key tolerance only lets the consumer read the key checkout already sends. It changes no price name or value on the checkout side.
- Changes to the catalog, cart or checkout services.
