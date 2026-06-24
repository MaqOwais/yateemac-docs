# F3 — Home

**Status:** Proposed · **Depends on:** F1, F2 (orphan cards on this page inherit
those gaps) · **Backend:** mostly reuses existing `apps/stats`

## What the mockup shows

Single scrollable page: hero with two CTAs ("Browse orphans", "How it works"),
a compressed 3-step how-it-works strip, 3 featured orphan cards (full card
treatment — theme avatar, funding pill, needs chips, sponsor/donate buttons),
an impact-numbers strip (orphans supported, raised this year, partner charities,
delivery rate), and a trust strip listing partner charities + a transparency link.
Explicitly no carousels, no animated counters, no entry popups.

## Current state

- Hero exists: `src/components/home/HeroSection.tsx`.
- How-it-works strip exists: `src/components/home/HowItWorks/HowItWorksSection.tsx`.
- Featured orphans exists: `src/components/home/Orphans/FeaturedOrphansSection.tsx`
  — uses the current card/avatar system (see F1/F2 for its gaps).
- Impact numbers component **exists but is commented out**:
  `src/components/home/SoFarWeAre/SoFarWeAreSection.tsx` is built, just not
  rendered in `src/app/[locale]/page.tsx`. Backend already serves this data —
  `SoFarWeAreStatsView` (`/api/stats/`, cached 10 min) returns
  `registered_orphans`, `donors`, `supported_orphans`. The mockup wants 4 numbers
  (orphans supported, $ raised this year, partner charities count, delivery
  rate %) — close to what exists but not identical; check field-for-field before
  assuming it's a drop-in.
- Trust strip (partner charity names + transparency link) — not found; no
  component for this exists yet.

## Gap

1. Re-enable `SoFarWeAreSection` and reconcile its 3 fields against the
   mockup's 4 (add `partner_charities_count` and a delivery-rate metric to
   `SoFarWeAreStatsView` if not already computable from existing data).
2. Build the trust strip (charity name list + transparency link) — depends on
   F6 (public charities) existing in some form, even just a name list without
   full profiles.
3. Featured-orphan cards inherit F1 (theme avatars) and F2 (pseudonym/age-band/
   privacy footer) — no separate work here beyond what those frames define.

## Backend design

- Extend `SoFarWeAreStatsView` (`apps/stats/`) with 1–2 fields
  (`partner_charities_count`, a delivery-rate aggregate) rather than a new
  endpoint — it's already cached and public, just needs more fields in the
  response.
- No new model needed.

## Open questions

1. Is "partner charities" a simple `Charity.objects.filter(active=True).count()`,
   or does it need a curated subset (e.g. exclude charities with zero orphans)?
2. "Delivered in 30 days" rate — needs a definition (% of `Donation`s reaching
   `DELIVERED` within 30 days of `CONFIRMED`?) before it can be computed;
   `apps/stats/admin_views.py` already has `AdminRaisedVsDeliveredView` which may
   have the right aggregate logic to adapt for a public, simpler version.
