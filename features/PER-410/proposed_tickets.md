# Proposed tickets

## PER-410
- title: Products have a SKU, kept wherever the product is carried on
- repo: app
- ac: AC-1 (catalog returns `sku` on lookup by id and by search), AC-2 (a product with no SKU still works and shows an empty `sku`, never an error), AC-3 (the `sku` reaches each item of the placed order), AC-4 (purchases started and messages sent before the change still complete, with an empty `sku` on the order items)
