# DONE checklist: OmniMesh (Omnibuild)

Derived from `todo.md` (not re-verified by running the app). Purpose: capture, explain, replay and prove recovery for Shopify and Stripe webhook deliveries.

## Role in the portfolio
Use this as the webhook receive / verify / record / replay layer for the e-bike dropshipping build instead of writing a separate webhook router. Keep it a reusable component; sell it standalone only if demand shows up.

## Open items from todo.md
- [ ] Destination-specific dead-letter alert thresholds and webhook test controls
- [ ] Operator role boundaries for sensitive workspace actions
- [ ] Customer-ready Shopify or Stripe live incident-response path
- [ ] Schema-healing: either validate rule creation and persistence, or keep it hidden (do not advertise it until it works)

## Integration with the e-bike build
- [ ] Define the event contract: which Shopify/Stripe events the e-bike store needs
- [ ] Idempotency key per delivery matches the e-bike idempotency store
- [ ] Forward verified events to the supplier-adapter queue
- [ ] Failed forwards land in the dead-letter view with replay
- [ ] Verified end to end with a Shopify test order

## Release
- [ ] Tests pass; signature verification covered by tests
- [ ] Deployed (vercel.json present); smoke check passes
- [ ] README states only capabilities that are actually deployed

## Kill / pause rule
No standalone sales effort until the e-bike store is running on it. Revisit as a product only after real incident data exists.
