# F9 — Transparency

**Status:** Proposed · **Depends on:** none

## What the mockup shows

A standalone page: a money-flow SVG diagram (donors → Yateemac ops/fees cut →
charities → % to children), a per-charity breakdown table (raised / delivered /
avg delivery time), and downloadable audited financial statement PDFs by year.

## Current state

- `apps/stats` has admin-only KPIs: `AdminDashboardKpisView`,
  `AdminRaisedVsDeliveredView` (6-month raised-vs-delivered series),
  `AdminSponsorshipCoverageView`. These are platform/charity-scoped for the
  admin console, not public, and don't break down to the per-charity financial
  table the mockup wants.
- No audited-statement file storage/download mechanism found.
- No public financial-transparency endpoint exists at all.

## Gap

1. A public, simplified version of the existing raised-vs-delivered aggregation
   (reuse the query logic from `AdminRaisedVsDeliveredView`, strip anything
   charity-internal, surface platform totals + a per-charity breakdown).
2. Per-charity table needs `raised`, `delivered`, `avg_delivery_time` per
   charity — `raised`/`delivered` are derivable from existing `Donation`/
   `DonationItem` aggregates already used in the admin views; avg delivery time
   needs a date-diff aggregate (`delivered_at - confirmed_at`-equivalent) that
   may not currently exist as a query but is straightforward given the existing
   timestamp fields on `Donation`.
3. Audited PDF downloads — simplest as static files (S3/media, per
   `AWS_STORAGE_BUCKET_NAME` already configured for prod) linked from a small
   admin-managed list (year, file, filed-date) rather than a generated report —
   these are externally-audited documents, not system-generated.

## Backend design

- **New public endpoint**, e.g. `GET /api/transparency/summary/` — platform
  totals (raised, distributed-to-charities, ops/fee split) + per-charity
  breakdown array. Built from existing `Donation`/`DonationItem` data, no new
  model.
- **New small model** for audited statement files: `AuditedStatement` (year,
  file `FileField`, filed_at, file_size — mostly metadata around an uploaded
  PDF). Admin-managed via Django admin (doesn't need a full console CRUD API
  for something updated once a year).
- The 92/5/3 split (ops/fees/to-child) — confirm whether this is a real
  computed aggregate (sum of recorded ops costs / fees vs. total raised) or a
  fixed policy percentage stated for marketing purposes. If the latter, it's a
  constant, not a query — much simpler, but should be stated honestly as policy
  rather than implied as a live audit figure if that's what it actually is.

## Open questions

1. Real aggregate vs. policy constant for the 92/5/3 split — this matters for
   both correctness and honesty-in-advertising; get a real answer before
   shipping copy that implies it's measured.
2. Who uploads `AuditedStatement` records — platform admin only (likely yes,
   given it's the org's own financials, not per-charity).
