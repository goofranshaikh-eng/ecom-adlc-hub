# Plan — PER-410 (v1)

- made from: ticket
- source: LLM planner
- needs plan review: yes
- track hint: standard
- loop: feature_with_architecture
- delivery: delivery
- PR fixes run automatically: pr_fix_minor (other PR comments go to a person)

Adding a `sku` to catalog products and carrying it through cart, checkout, the order event and the placed order is a cross-service contract and stored-state change, so it needs an HLD and a story breakdown.

## Steps

1. [x] **analyst (requirements)** — The ticket describes behavior across several services and needs precise Given/When/Then requirements, including the empty-SKU and in-flight cases.
   - focus: Cover all four acceptance criteria. Make explicit that a missing SKU is empty, never an error, and that purchases started and events sent before the change still complete. Keep SKU editing, generation, search and admin screens out of scope.
2. [x] **architect (hld)** — The SKU crosses catalog, cart, checkout, the event on ecom.events and the order service, each with its own database, so the contracts and the backward-compatibility approach need to be designed.
   - focus: Define how the sku is added to the catalog response, the cart item, the checkout payload, the published event message and the stored order item. Ensure services remain independent (no cross-database reads) and old carts, checkouts and messages without a sku are tolerated as empty. Note the Python and Node.js service split.
3. [x] **scrum_master (breakdown)** — The work splits into separately pickable stories per service slice (catalog, cart, checkout/event, order).
   - focus: Order the stories by dependency: catalog first, then cart, checkout and the event, then order. Each story should keep the service working when the upstream SKU is absent.
4. [x] **designer (lld)** — Each story touches specific files in different services and languages, so a file-level plan is needed before coding.
   - focus: Give the file plan for models, schemas, handlers and event serialization per service. Specify default-to-empty handling on read for old stored data and old messages.
5. [x] **test_architect (tests)** — The acceptance criteria include edge cases (no SKU, in-flight purchase) that should be pinned as tests.
   - focus: Map tests 1:1 to the four acceptance criteria, including products without SKU, old-format events and carts started before the change.
6. [x] **merge_pack (pack)** _(auto)_ — Loop feature_with_architecture: Deterministic merged_plan.md from ordered specs and story summaries.
7. [x] **critic (consistency_check)** — Requirements, HLD, breakdown and stories must agree on the contract shape and field name across all services.
   - focus: Check that the `sku` field name, type and empty-value behavior are the same in every service and in the event.
8. [x] **architect_gate (review)** _(auto)_ — Human approval of specs and this plan before Dev.
9. [x] **dev** _(auto)_ — Loop delivery.
10. [x] **pre_pr_qa** _(auto)_ — Loop delivery.
11. [x] **open_pr** _(auto)_ — Loop delivery.
12. [ ] **pr_review** _(auto)_ — Loop delivery.
13. [ ] **merge** _(auto)_ — Loop delivery.

## Skipped roles

- **tpm_gate** — The ticket states scope, who is affected and acceptance criteria clearly, so no separate product sign-off is needed.
