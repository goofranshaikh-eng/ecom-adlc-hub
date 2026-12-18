# ecom

A new single-merchant store, backend only. Clients call HTTP APIs to find a product, add it to a cart, pay the price shown, and look up the paid order. Guest and signed-in checkout both work. Catalog, cart, checkout, payment, order, and identity are separate services inside the app repo. Each service owns its own data and publishes Swagger UI for its endpoints. No storefront, no web UI, no tax, shipping fee, or coupons in v1.

Repos:

- `app`