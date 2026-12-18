# Child tickets

- `01-app` → `PER-411`
- `02-app` → `PER-412`
- `03-app` → `PER-413`
- `04-app` → `PER-414`

## Sub-issues

| Sub-issue | Area | Repository | Title | Depends on | Order |
| --- | --- | --- | --- | --- | --- |
| PER-411 | app | `app` | Catalog returns `sku` on product lookup and search | None | 1st (parallel) |
| PER-412 | app | `app` | Cart lines carry the `sku` snapshotted from catalog | PER-411 | 2nd |
| PER-413 | app | `app` | Order accepts, stores and returns `sku` on each order item | None | 1st (parallel) |
| PER-414 | app | `app` | Checkout copies `sku` into the stored line and the `OrderRequested` event line | PER-412, PER-413 | 3rd |
