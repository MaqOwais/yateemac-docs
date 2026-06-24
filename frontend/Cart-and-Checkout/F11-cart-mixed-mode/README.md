# F11 — Cart (mixed mode) ★

**Status:** Proposed · **Introduces the recurring sponsorship model** that
F12–F17 all then consume · **Backend:** the largest single design in this
entire frontend set

Recurring sponsorship doesn't exist anywhere — not in `Donation`, not in
Stripe (PaymentIntent-only), not in the cart context. This doc designs it from
scratch: a new `Sponsorship` model backed by **Stripe Subscriptions** (not a
manually-scheduled task), with mixed one-off + monthly checkout requiring
**two Stripe Checkout Sessions** (Stripe can't mix one-time and recurring line
items in a single session). Every other recurring-related frame (F12–F17)
builds on this one design rather than re-deriving it.

See [F11-cart-mixed-mode.md](F11-cart-mixed-mode.md) for the full doc.
