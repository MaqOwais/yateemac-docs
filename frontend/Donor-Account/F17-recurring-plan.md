# F17 — Recurring plan ★ (retention-critical)

**Status:** Proposed · **Depends on:** F11 (this is F11's model's management
surface)

## What the mockup shows

Plan summary stats (monthly commitment, next combined charge, payment method),
a list of active sponsorships each with change-amount / pause / switch-to-one-
off / cancel actions, and — the key retention pattern — a persistent "pause
instead of cancel" panel offering 1-month / 3-month / indefinite pause options,
framed as "your orphan stays reserved for you while paused."

## Current state

**Does not exist** — no recurring concept anywhere (per F11). New from scratch,
entirely dependent on F11's `Sponsorship` model landing first.

## Gap

Everything. This is purely a management UI over F11's model — no new data
modeling beyond what F11 already specifies, but several new state-changing
endpoints.

## Backend design

Uses `Sponsorship` (defined in F11). New endpoints:

- `PATCH /api/account/sponsorships/{id}/` — change `monthly_amount` (Stripe:
  update the subscription's price/quantity).
- `POST /api/account/sponsorships/{id}/pause/` — body: `{duration: "1month" |
  "3months" | "indefinite"}`. Sets `paused_until` accordingly (null for
  indefinite) and calls Stripe's subscription `pause_collection` (per F11's
  resolved question, preserving billing history rather than cancel+recreate).
- `POST /api/account/sponsorships/{id}/resume/` — clears `paused_until`,
  resumes Stripe collection.
- `POST /api/account/sponsorships/{id}/cancel/` — sets `status=CANCELLED`,
  cancels the Stripe subscription. Per the mockup's "your orphan stays
  reserved while paused" copy: **cancelling, unlike pausing, should release any
  exclusive hold on that orphan** (if such a hold exists — confirm with F4/F5
  whether "reserved for you" implies anything enforced at the data level, e.g.
  blocking other donors from starting a sponsorship on the same orphan while
  one is active/paused, or whether it's just messaging with no actual lock).
- "Switch to one-off" — cancels the `Sponsorship` and is otherwise just a
  frontend redirect into the one-off donate flow for that orphan; no special
  backend endpoint beyond the existing cancel action.

## Open questions

1. **Is "reserved for you while paused" an enforced exclusivity lock or just
   reassurance copy?** If enforced, this needs a real reservation concept
   analogous to `DonationItem`'s `RESERVED` status (per
   `apps/donations/services/item_claim.py`) but at the orphan-sponsorship level
   rather than the item level — a meaningfully different lock (one orphan can
   presumably have multiple simultaneous one-off donors for different items,
   but the mockup's language suggests at most one monthly sponsor "owns" an
   orphan at a time). Get a real product answer; this changes the data model.
2. Multiple sponsorships sharing one Stripe customer but billed as the
   mockup's "next combined charge" — confirm whether each `Sponsorship` is a
   separate Stripe subscription (simpler, multiple line items on the invoice
   list) or whether they should be consolidated into one subscription with
   multiple items (cleaner single invoice, more complex to add/remove
   sponsorships independently). Recommend separate subscriptions per
   sponsorship — easier to pause/cancel one without touching others.
