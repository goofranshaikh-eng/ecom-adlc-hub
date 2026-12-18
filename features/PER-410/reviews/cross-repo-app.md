## ADLC cross-repo check

This PR changes files in **app** that provide contracts other services use. If a contract below changes or goes away, check its users before merging.

- `http::DELETE::/cart/{p1}` (http), provided at `cart/routes.py:232`
  - used by **app/checkout** at `checkout/consumers.py:43` (changed in this feature too)
  - used by **app/checkout** at `checkout/routes.py:113` (changed in this feature too)
- `http::GET::/cart/{p1}` (http), provided at `cart/routes.py:76`
  - used by **app/checkout** at `checkout/consumers.py:43` (changed in this feature too)
  - used by **app/checkout** at `checkout/routes.py:113` (changed in this feature too)
- `http::GET::/products/search` (http), provided at `catalog/routes.py:22`
  - used by **app/cart** at `cart/routes.py:137` (changed in this feature too)
- `http::GET::/products/{p1}` (http), provided at `catalog/routes.py:55`
  - used by **app/cart** at `cart/routes.py:137` (changed in this feature too)

_From the repo graph of the base branch. A warning only: it does not block the merge._
