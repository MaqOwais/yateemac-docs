# F4 — Orphans list

**Status:** Proposed · **Depends on:** F1, F2

Filters, cards, and infinite-scroll pagination already exist
(`src/components/orphans/`). Gaps: a funding-state filter facet (needs a new
per-orphan aggregate over `DonationItem.status`), an age-band filter (blocked
on F2), and confirming whether "lowest funded" / "random" sort options exist on
the current endpoint. Theme avatars and privacy fields are inherited gaps from
F1/F2, not new to this page.

See [F4-orphans-list.md](F4-orphans-list.md) for the full doc.
