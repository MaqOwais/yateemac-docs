# F1 — Profile color themes (the 12-theme system)

**Status:** Proposed · **Depends on:** none (foundational) · **Blocks:** F4, F5,
F14, F15, F18, F23

12 curated color themes (Cypress, Saffron, Olive, etc.), each a persisted,
admin-assignable identity for an orphan — not gendered, not selectable, not
named in donor-facing copy. Today's `OrphanInitialsAvatar.tsx` is a different
thing: a 5-color palette recomputed client-side from an ID hash, with initials
from the orphan's **real name**. Needs a new persisted `color_theme` field on
`Orphan` and is tightly coupled to F2 (pseudonym) — building the theme system
without the pseudonym first just re-themes the existing privacy leak.

See [F1-profile-color-themes.md](F1-profile-color-themes.md) for the full doc.
