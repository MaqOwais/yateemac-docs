# F14 — Dashboard

**Status:** Proposed · **Depends on:** F11, F18

The current account landing page shows basic stats and a menu, but the
mockup's monthly-recurring stat, next-charge banner, and updates-this-week
feed all depend on data sources (`Sponsorship`, the updates inbox) that don't
exist yet. Recommend a single new aggregate endpoint
(`GET /api/account/dashboard/`) composing those sources, rather than the
frontend making several parallel calls on the post-login landing page.

See [F14-dashboard.md](F14-dashboard.md) for the full doc.
