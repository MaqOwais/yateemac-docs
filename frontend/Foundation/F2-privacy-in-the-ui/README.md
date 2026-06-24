# F2 — Privacy in the UI

**Status:** Proposed · **Depends on:** none (foundational, pairs with F1) ·
**Blocks:** F4, F5, F10, F23

The largest gap in the whole audit. The mockup's "never shown" list (real name,
exact DOB, city/region, school names, family names, medical detail) is exactly
what `Orphan` stores and serves publicly **today** — `name` is the real name,
`birth_date` is exact, `city` is returned alongside `country`, and `avatar` has
no consent/EXIF/review gating. This isn't a frontend redesign; it's a data-model
change with a real migration question (what happens to already-stored real
names on existing rows) that needs a decision before any code lands.

See [F2-privacy-in-the-ui.md](F2-privacy-in-the-ui.md) for the full doc.
