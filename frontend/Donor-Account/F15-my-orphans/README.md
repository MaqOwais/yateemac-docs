# F15 — My orphans

**Status:** Proposed · **Depends on:** F11

Doesn't exist today. New endpoint needed (`GET /api/account/orphans/`)
returning distinct orphans the donor relates to via either an active
`Sponsorship` (monthly) or existing `DonationItemAllocation` records
(one-off) — the one-off relationship is already derivable from existing data
with no new model; only the monthly side is new, via F11.

See [F15-my-orphans.md](F15-my-orphans.md) for the full doc.
