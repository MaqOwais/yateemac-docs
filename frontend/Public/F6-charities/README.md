# F6 — Charities list & detail (public)

**Status:** Proposed · **Depends on:** none

No public charities page exists — charity browsing is admin-only today. The
`Charity` model already has every field the mockup's grid needs (name,
country, mission, joined_at); this is a missing **public endpoint**, not
missing data. Needs `GET /api/charities/` and `GET /api/charities/{ref}/`,
reusing the admin charity serializer's aggregation logic with sensitive fields
(banking, contact) stripped.

See [F6-charities.md](F6-charities.md) for the full doc.
