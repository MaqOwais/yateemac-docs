# F16 — My donations

**Status:** Proposed · **Depends on:** F11

Already the closest-to-done frame in this group — donations list with detail
drill-down already exists (`src/app/[locale]/account/donations/`). The gap is
that this table needs to merge rows from two *different* models once
recurring (F11) and campaign donations (`CampaignDonation`, a separate model
per the campaigns design thread) exist — a direct consequence of keeping those
as separate models, already flagged as a tradeoff in that thread's
"Alternatives considered" section.

See [F16-my-donations.md](F16-my-donations.md) for the full doc.
