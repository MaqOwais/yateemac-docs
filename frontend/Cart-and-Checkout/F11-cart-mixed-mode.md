# F11 — Cart (mixed mode) ★

**Status:** Proposed · **Depends on:** none, but **introduces the recurring
sponsorship model** that F12, F13, F14, F15, F17 all then consume · **Backend:**
the largest single piece of new backend design in this entire frontend set

## What the mockup shows

A cart split into two sections — "Monthly sponsorship" (auto-renews each period,
cancel anytime) and "One-off donation" (this period only) — with a per-line
"Make this monthly instead?" toggle on one-off items, and an order summary
showing today's total charge as (one-off total) + (first month of recurring).

## Current state

- `DonationPlanContext` (`src/context/DonationPlanContext.tsx`) — localStorage-
  backed cart, add/remove/update, one-off only. No concept of a "mode" per line
  item.
- **No recurring/subscription concept exists anywhere** — not in
  `DonationItemType`, not in `Donation` (`apps/donations/models.py`), not in the
  Stripe integration (`apps/payments/` is PaymentIntent-only, zero
  `stripe.Subscription` calls per the backend audit). This is the most
  consequential gap in the whole mockup deck — it's the primary CTA on every
  orphan card (F4, F5) and the basis of F14/F15/F17.

## Gap

Everything. This frame requires designing recurring sponsorship as a first-class
backend concept before any frontend cart-mode work makes sense.

## Backend design — recurring sponsorship (do this once, here)

**Decision: use Stripe Subscriptions, not a manually-scheduled recurring
PaymentIntent.** Stripe's subscription primitive already handles billing-cycle
scheduling, retries/dunning on failed cards, and proration — reimplementing that
with a Celery beat task firing PaymentIntents on a schedule would duplicate
infrastructure Stripe already provides reliably, and the existing
`apps/payments` integration is built around Stripe as the source of truth for
payment events (via webhook), which a subscription-based design preserves.

- **New model: `Sponsorship`** (`apps/donations/models.py`, sibling to
  `Donation`): `user` FK, `orphan` FK, `status` (`ACTIVE`/`PAUSED`/`CANCELLED`,
  new `SponsorshipStatus` choice in `apps/core/choices.py`), `monthly_amount`,
  `stripe_subscription_id`, `started_at`, `paused_until` (null = indefinite
  pause), `cancelled_at`. A `Sponsorship` is the durable "I sponsor this child
  monthly" relationship; each month's actual charge still produces a `Donation`
  row (so the existing allocation/delivery pipeline is untouched) — link them via
  a new nullable `Donation.sponsorship` FK, set when a `Donation` originates
  from a recurring charge rather than a one-off cart checkout.
- **Checkout:** a cart with monthly items creates the `Stripe.Subscription`
  (via Stripe's Checkout Session in `subscription` mode, alongside the existing
  one-off `payment` mode session for the cart's one-off items — Stripe Checkout
  supports mixed-mode by running **two sessions**, not one, since Stripe doesn't
  support mixing one-time and recurring line items in a single Checkout
  Session). The mockup's "today's total charge" ($150 one-off + first $988
  monthly) reflects this: two separate charges, presented as one number to the
  donor.
- **Webhook additions** (`apps/payments/views/stripe_webhook.py`): handle
  `customer.subscription.created` (create/activate `Sponsorship`),
  `invoice.payment_succeeded` (create the month's `Donation` row, run the
  existing allocation logic), `invoice.payment_failed` (flag the `Sponsorship`,
  trigger a dunning-aware notification — Stripe retries automatically per its
  own settings), `customer.subscription.deleted` (mark `Sponsorship.CANCELLED`).
- **Per-line "make this monthly" toggle:** a frontend cart concept only — it
  determines which Stripe Checkout Session a cart line ends up in at checkout
  time, no backend model implication beyond the dual-session checkout above.

## Open questions

1. **Does a `Sponsorship` auto-fund all of an orphan's needs each month**, or
   does the donor pick specific recurring items (mirroring one-off's per-item
   picking)? The mockup's monthly tab implies "auto-funds all future needs" —
   simpler conceptually, but means the monthly charge amount has to be derived
   from the orphan's total monthly need total at each billing cycle, which can
   change between cycles (needs get added/removed). Stripe subscriptions
   support variable-amount invoicing, but this needs an explicit recompute step
   each cycle — confirm this is the intended behavior before building it.
2. **Dual-session checkout UX** — two Stripe redirects in one checkout flow is
   unusual; confirm whether Stripe Checkout's newer multi-mode support (if
   available on the account's API version) removes the need for two sessions,
   before committing to the two-session design above.
3. Does pausing a `Sponsorship` pause the Stripe subscription (Stripe supports
   `pause_collection`) or cancel-and-recreate on resume? Recommend
   `pause_collection` — preserves billing history and avoids re-running
   subscription creation.
