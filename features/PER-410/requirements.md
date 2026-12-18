# Requirements — PER-410: Products have a SKU, kept wherever the product is carried on

## Scope

Every product in the catalog can have a SKU (`sku`), a short code the store uses to identify it. The `sku` is returned wherever the catalog returns a product. It is also kept by every other part of the store that holds or passes on a product's details, up to the placed order, so a store operator reading an order can see the `sku` of each item bought.

In scope:

- The catalog shows the `sku` of a product when a client looks it up by id or by search.
- Every other part of the store that holds or passes on a product's details after the catalog keeps the `sku` with the product, through to each item of a placed order.
- A product with no SKU keeps working at every step and shows an empty `sku`. A missing `sku` is never an error.
- Purchases started before this change, and messages sent before it, still complete. Their order items show an empty `sku`.
- Each part of the store keeps its own data. No part reads another part's database.

Who is affected:

- Client: any caller of the store APIs. It sees the `sku` wherever it sees the product.
- Store operator: reads a placed order and sees the `sku` of each item bought.

Clarifications (they explain the acceptance criteria below and add no new ones):

- "Empty SKU" means the `sku` is present in the response but has no value. It is the same for every product without a SKU and at every step.
- "Wherever the store carries the product forward" covers the steps from the catalog to the finished order that already hold product details: the cart, the checkout, the event that checkout sends about the purchase, and the placed order. Verify in `repo-outline/app` which of these hold product details today.

## Acceptance criteria

**AC-1: The catalog returns the SKU**

- **Given** a product that has a SKU
- **When** a client looks it up by id or by search
- **Then** the response includes that `sku`

**AC-2: A product without a SKU still works**

- **Given** an existing product with no SKU
- **When** it is looked up, bought, or ordered
- **Then** every step succeeds and the SKU is empty, never an error

**AC-3: The SKU reaches the finished order**

- **Given** a product that has a SKU
- **When** a shopper buys it and the order is placed
- **Then** the placed order shows that same `sku` on the item

**AC-4: Work in progress is not broken**

- **Given** a purchase that was started before this change
- **When** it completes after this change
- **Then** the order is created, with an empty SKU on its items

## Out of scope

- Editing or generating SKUs, and any admin screen.
- Searching products by SKU.
- Changing prices, payment, or identity.
- Any change that lets one part of the store read another part's database.

## Test plan

Each check maps to one acceptance criterion.

| Check | Verifies |
|---|---|
| Look up a product that has a SKU by id and by search; both responses include that `sku`. | AC-1 |
| Look up, buy, and order an existing product with no SKU; every step succeeds and the `sku` is empty. | AC-2 |
| Buy a product that has a SKU and place the order; the placed order shows the same `sku` on the item. | AC-3 |
| Start a purchase before the change, complete it after the change, including a message sent before the change; the order is created and its items have an empty `sku`. | AC-4 |
