# F12 — Checkout

**Status:** Proposed · **Depends on:** F11

Today's checkout redirects to Stripe-hosted Checkout (no embedded Elements
form) — the mockup draws an inline card form, which is a real architecture
decision (hosted-redirect vs. embedded Elements) to resolve before designing
further, not a small tweak. Needs new fields for the anonymous toggle
(`Donation.is_anonymous`, reusing the same precedent already designed for
`CampaignDonation`) and Gift Aid (a standing donor-level declaration, not a
per-transaction flag, even though the mockup shows it as a checkout checkbox).

See [F12-checkout.md](F12-checkout.md) for the full doc.
