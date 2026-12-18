---
key: PER-410
type: story
status: todo
blocks: []
blocked_by: []
labels: []
repos: []
summary: Products have a SKU, and it is kept wherever the product is carried on
---

## Job

Every product in the catalog has a SKU, a short code the store uses to identify it. Wherever the store carries that product forward after the catalog, up to the finished order, the SKU goes with it, so staff can tell exactly what was bought.

## Who

* Client: any caller of the store APIs. It sees the SKU wherever it sees the product.
* Store operator: reads a placed order and can see the SKU of each item bought.

## What exists when this is done

A catalog product has a `sku`, returned wherever the catalog returns a product. Every other part of the store that holds or passes on a product's details keeps the SKU too, so a placed order shows the SKU of each item in it.

Products that have no SKU yet keep working and show an empty SKU. Things already in progress, and messages already sent before this change, are not broken. No part of the store reads another part's database.

## Acceptance criteria

1. **The catalog returns the SKU**

   **Given** a product that has a SKU

   **When** a client looks it up by id or by search

   **Then** the response includes that `sku`
2. **A product without a SKU still works**

   **Given** an existing product with no SKU

   **When** it is looked up, bought, or ordered

   **Then** every step succeeds and the SKU is empty, never an error
3. **The SKU reaches the finished order**

   **Given** a product that has a SKU

   **When** a shopper buys it and the order is placed

   **Then** the placed order shows that same `sku` on the item
4. **Work in progress is not broken**

   **Given** a purchase that was started before this change

   **When** it completes after this change

   **Then** the order is created, with an empty SKU on its items

## Out of scope

* Editing or generating SKUs, and any admin screen.
* Searching products by SKU.
* Changing prices, payment, or identity.
