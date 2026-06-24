# F13 — Success page

**Status:** Proposed · **Depends on:** F11

The existing success page (clears cart, shows checkmark) works for one-off
only. Once F11's dual-checkout-session design exists, this page needs to
reconcile and render results from **two separate Stripe sessions** (one-off +
monthly) as a single unified confirmation — mostly a frontend redirect-
choreography problem, no new backend model beyond a reference scheme for the
new `Sponsorship` resource.

See [F13-success-page.md](F13-success-page.md) for the full doc.
