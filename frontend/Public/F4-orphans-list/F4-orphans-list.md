# F4 — Orphans list

**Status:** Proposed · **Depends on:** F1, F2

## What the mockup shows

Filter rail (country, urgency, age band, funding state — each with live counts)
+ a sortable card grid (most urgent / newest / lowest funded / random), URL
params reflecting filters (`?country=syria,morocco&urgency=high,medium`), load-more
pagination.

## Current state

- Filters exist: `src/components/orphans/OrphanFilters.tsx`.
- Card component exists: `src/components/orphans/OrphanCard.tsx`.
- Pagination via infinite scroll exists (`useInfiniteScroll` hook), not
  "load more" button — different UX pattern than the mockup but functionally
  equivalent; not necessarily a gap, a choice to revisit or keep.
- Theme avatars and privacy fields are gaps inherited from F1/F2, not specific
  to this page.
- Not confirmed in the audit: whether filter counts (e.g. "Syria · 218") are
  live from the backend or hardcoded — verify against the actual orphans list
  endpoint before assuming this needs new backend work.

## Gap

1. Funding-state filter (urgent / unfunded / partial / fully funded) as a
   distinct filter facet — likely needs a backend annotation (per-orphan funding
   percentage bucket) if not already exposed; the existing `DonationItem` status
   machine has the raw data (`AVAILABLE`/`RESERVED`/`DONATED` per item), but
   rolling that up to an orphan-level "funding state" bucket for filtering is new
   aggregation, not new data.
2. Age-band filter (depends on F2's age-band field/property landing first).
3. Sort-by-"lowest funded" and sort-by-"random" — confirm these sort options
   exist on the current list endpoint; not separately audited.

## Backend design

- No new model. Likely additions to the existing orphans list endpoint:
  - A funding-state annotation per orphan (aggregate over `DonationItem.status`
    for that orphan's items) for the filter facet and the funding pill shown on
    each card.
  - Filter param support for `age_band` (once F2's age-band exists) and the
    funding-state bucket.
  - Sort param support for "lowest funded" (orders by the new funding
    aggregate) and "random" (likely a seeded random ordering, not pure
    `ORDER BY RANDOM()` at scale — needs a real pagination-safe approach if the
    list is large enough to paginate while randomized).

## Open questions

1. Live filter counts (e.g. "high urgency · 142") — confirm whether the current
   API already returns facet counts or whether this needs a new
   aggregation endpoint.
2. "Random" sort + pagination is a known hard problem (re-randomizing each page
   load breaks "load more" continuity) — needs a concrete approach (seeded
   shuffle keyed by session, or accept it's "newest" with a random tiebreaker)
   before implementation.
