# F9 — Transparency

**Status:** Proposed · **Depends on:** none

No public financial-transparency endpoint exists; the admin console has
related KPI/raised-vs-delivered views (`apps/stats`) whose query logic can be
reused for a public, simplified version plus a new per-charity breakdown.
Audited PDF statements need a small new `AuditedStatement` model (admin-managed
file metadata, not generated reports). Open question worth resolving early:
is the 92/5/3 ops/fees/to-child split a real computed aggregate or a fixed
policy constant — matters for honesty, not just architecture.

See [F9-transparency.md](F9-transparency.md) for the full doc.
