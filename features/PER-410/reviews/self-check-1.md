## Notes for the gate

- The HLD section 4.3 payload shape `{product_id, quantity, price_snapshot_minor_units, sku}` differs from the stories' `price_minor_units`. The HLD hedges with "Verify the exact existing key names", and the stories match the code, so this is not blocking.
- Story 3 also tolerates `null` `shopper_id` and `email` in the event. The tech stub and breakdown do not mention it. It is needed so a real checkout event passes validation, and it is not a new AC.
- `test_sku_reaches_placed_order` calls `/orders/{id}`. The repo map lists `GET /{p1}` and the swagger comments say `/orders`. Dev must confirm the mount prefix in `order/index.js`, as the story says.
- Story 4 tests 1 and 2 depend on `_seed_cart` returning the same dict the cart fake serves. The story tells Dev to check this and gives the fallback.

VERDICT: PASS
