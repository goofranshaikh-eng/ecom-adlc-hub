# Repo selection for PER-410

From the repo graph, providers first:

1. **app**: All the services on the SKU path live in this single repo, so it is the only repo that changes. Catalog stores the sku and returns it from GET /products/{id} and /products/search. Cart carries it on cart items, read from catalog. Checkout carries it into its checkout data and the ecom.events message. Order reads that event and shows the sku on each item. Missing SKUs default to empty, and consumers tolerate old events without a sku. Payment and identity are not on the path and stay unchanged.
