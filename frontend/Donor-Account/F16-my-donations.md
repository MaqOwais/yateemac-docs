# F16 — My donations

**Status:** Proposed · **Depends on:** F11 (to include monthly-instance rows
and campaign-donation rows in the same table)

## What the mockup shows

A filterable/searchable table of every donation (one-off, monthly-instance, and
campaign) with reference, date, recipient, type chip, amount, status badge
(reusing the existing `Donation` status-machine badges), and a "Track" link per
row to the existing tracking timeline.

## Current state

`src/app/[locale]/account/donations/page.tsx` + `[id]/page.tsx` already exist
— per the audit, donations list with detail drill-down is implemented. This
frame is the closest to "done" of the whole Donor Account group.

## Gap

The table needs to also surface: (a) monthly-instance donations (each month's
charge from a `Sponsorship`, once F11 exists — these are still `Donation` rows
per F11's design, linked via the new `Donation.sponsorship` FK, so they may
already show up here once that FK exists, just need a "Monthly" type chip
added), and (b) campaign donations (`CampaignDonation`, a separate model per
`yateemac-docs/campaigns/backend-design.md` — these are NOT `Donation` rows, so
this table needs to merge two different models' rows into one unified list).

## Backend design

- The existing donations-list endpoint likely needs to become a **union
  query** (or the frontend makes two calls and merges) once `CampaignDonation`
  exists as a separate model — this is a direct consequence of
  `campaign-fundraising.md`'s decision to keep `CampaignDonation` and
  `Donation` as separate models rather than unifying them. Revisit that
  decision's "Alternatives considered" section if this merge proves awkward in
  practice — it explicitly flagged this tradeoff already.
- Type chip values: "One-off" (`Donation`, no `sponsorship` FK), "Monthly"
  (`Donation` with a `sponsorship` FK set), "Campaign" (`CampaignDonation`).

## Open questions

1. Confirm whether merging two models' rows for one list view is acceptable
   long-term, or whether it's worth a lightweight unified read-model (a DB
   view, or a denormalized "donation feed" table updated by signals) if the
   union-query approach gets slow/awkward at scale. Not urgent — defer until
   it's actually a problem.
