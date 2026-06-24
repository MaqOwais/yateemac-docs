# F5 — Orphan detail ★ (highest-leverage)

**Status:** Proposed · **Depends on:** F1, F2, F17 · **Backend:** biggest lift
in the Public group

Per-item funding granularity and the sticky donate bar already work — this
page is closer to the mockup than most. Missing: the "Sponsor monthly" tab
(blocked on F17's recurring model) and a recent-updates/milestones feed. Good
news on the latter: `apps/projects`'s existing `DeliveryUpdate` model (with
`Project.orphans` M2M) already has the right shape — reuse it via a new public
read endpoint rather than building a parallel milestone model.

See [F5-orphan-detail.md](F5-orphan-detail.md) for the full doc.
