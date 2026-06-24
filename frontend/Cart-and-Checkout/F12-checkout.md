# F12 — Checkout

**Status:** Proposed · **Depends on:** F11 (recurring model)

## What the mockup shows

Single-screen checkout: Apple/Google Pay express buttons, contact fields, card
entry, a "donate anonymously" toggle, a UK Gift Aid toggle, an order summary
sidebar, pay button showing the combined total.

## Current state

- `src/components/donationPlan/CheckoutConfirmDialog.tsx` + `src/lib/payments.ts`
  (`startCheckout`) — creates a `Donation`, then redirects to a Stripe-hosted
  Checkout Session URL. This means the **frontend doesn't render its own card
  form today** — no Stripe Elements integration, because the existing flow
  delegates the whole payment UI to Stripe's hosted page.
- No Apple/Google Pay express path found (Stripe Checkout's hosted page does
  support these natively if enabled on the Stripe account — may already be
  "free" without frontend work, just an account-level Stripe setting; confirm
  before building a custom express-pay button).
- No anonymous toggle, no Gift Aid toggle found anywhere.

## Gap

1. **Mockup draws an embedded checkout UI; the current architecture uses
   Stripe-hosted redirect.** This is a meaningful architecture decision, not a
   small tweak — embedding Stripe Elements means building and PCI-scoping a
   custom payment form; staying with hosted Checkout means the mockup's exact
   visual (card fields inline on `staging.yateemac.org/checkout`) isn't
   achievable as drawn, only approximated (Stripe-hosted page has its own
   look). Decide which before designing further.
2. Anonymous toggle — needs a backend field (see below).
3. Gift Aid toggle — needs a backend field + the actual Gift Aid claim logic
   (UK tax reclaim), which is a compliance feature, not just a checkbox.

## Backend design

- **Anonymous toggle:** `Donation.is_anonymous` (new boolean field) — donor
  identity withheld from the charity-facing view, Yateemac still retains the
  record for receipts (per the mockup's own copy). Same flag name/intent as the
  one already designed for `CampaignDonation` in
  `yateemac-docs/campaigns/backend-design.md` §1 — reuse that precedent's
  reasoning, don't re-derive it.
- **Gift Aid:** new fields on `User` or a separate `GiftAidDeclaration` model
  (`is_uk_taxpayer_declared`, `declared_at`) — Gift Aid is a standing donor
  declaration, not a per-donation flag (a UK donor ticks it once, it applies to
  all future donations until revoked) — model it as donor-level state, not
  transaction-level, even though the mockup's checkout UI shows it as a
  per-checkout checkbox (that checkbox is just where a first-time donor sets
  the standing declaration).
- **Checkout embedding decision** drives whether any of F12's UI work even
  needs new backend endpoints — staying hosted-redirect means none of this
  page's *layout* is backend-relevant, only the anonymous/Gift-Aid fields are.

## Open questions

1. **Hosted-redirect vs. embedded Elements** — the single biggest open
   decision on this page; resolve before any implementation, since it changes
   the entire frontend approach.
2. Gift Aid is a real UK tax-reclaim mechanism with HMRC reporting obligations
   — confirm whether this is actually being implemented as a compliance
   feature (with the org actually filing claims) or is presentational only for
   now. Get a real answer; this isn't a frontend styling question.
