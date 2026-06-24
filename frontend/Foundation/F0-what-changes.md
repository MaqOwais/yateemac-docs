# F0 — What this rebuild changes

**Status:** Proposed · **Type:** Overview, no implementation of its own

## What the mockup shows

A summary slide framing four substantive changes to the donor site, while stating
explicitly that the Stripe checkout flow, the donation tracking timeline, the
existing palette/typography, and the donor login path all stay as-is:

1. Recurring giving (monthly sponsorship) becomes the primary CTA everywhere, with
   a mixed-mode cart and a real plan-management surface (pause/change/cancel).
2. Donor account expands from 3 screens to 10.
3. Strict children's privacy: pseudonyms, age bands, country-only, no-photo
   default, no social-share on profiles, soft browse limit, sub-60s takedown,
   retirement at 18.
4. Profile color themes replace the current avatar system.

## Current state

Per the full-repo audit (2026-06-24):

- Checkout flow, donation tracking timeline, palette/typography, and donor login
  are indeed stable today and match the "stays the same" claim — confirmed via
  `src/lib/payments.ts`, `apps/donations/models.py`'s status machine, and
  `src/app/[locale]/auth/login/`.
- All four "changes" are **not started**: no recurring concept anywhere
  (frontend or backend), donor account has 3 screens
  (`src/app/[locale]/account/{page,profile,donations}.tsx`), privacy fields don't
  exist on `Orphan` (real name, exact DOB, city all stored and shown), and the
  current avatar system (`OrphanInitialsAvatar.tsx`) is a 5-slot ID-hash palette,
  not a curated 12-theme system.

See the README's "Cross-cutting findings" section — this doc is the index for all
four; F1–F23 carry the actual designs.

## Gap

Everything in the four bullets above is greenfield. This frame itself has no
gap to close (it's a summary), but it sets the sequencing expectation: privacy
(F1, F2) is foundational and should land before the public pages that depend on
it (F3–F5), since retrofitting privacy fields onto already-shipped public pages
showing real names/exact ages would be a second migration.

## Backend design

None directly — see F1, F2, F5, F11, F17 for the model changes this implies
(`Orphan` privacy fields, `CampaignDonation`/recurring sponsorship model, etc.).

## Open questions

1. **Sequencing.** Recommend: privacy model (F1/F2) → orphan list/detail (F4/F5)
   → recurring/cart (F11/F17) → donor account expansion (F14–F20) → everything
   else. Confirm before starting implementation.
2. Is the "stays the same" list actually frozen, or are there known issues in the
   current checkout/tracking flow worth fixing opportunistically while touching
   adjacent code? Out of scope for this doc either way — flag separately if so.
