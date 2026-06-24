# F1 — Profile color themes (the 12-theme system)

**Status:** Proposed · **Depends on:** none (foundational) · **Blocks:** F4, F5,
F14, F15, F18, F23 (everywhere an orphan avatar/identity renders)

## What the mockup shows

12 named color themes (Cypress, Saffron, Olive, Terracotta, Sage, Plum, Clay, Sea,
Mulberry, Mint, Sand, Indigo), each with a primary/soft/accent color triad + a
subtle geometric pattern. Every orphan is assigned exactly one theme at
registration; it becomes their visual identity everywhere (cards, profile,
cart lines, emails, receipts) at five avatar sizes (xs 24px → xl 120px). Themes
are explicitly **not** gendered, not donor-selectable, not orphan-selectable, not
labeled in donor-facing text, and not tied to demographics — the color is the
identifier, not a name.

## Current state

- `src/components/orphans/OrphanInitialsAvatar.tsx` exists and is fully wired into
  orphan cards/detail today, but it's a **different system**: a 5-color palette
  (theme's primary/secondary/info/success/error) selected by hashing the orphan's
  numeric/string `id`, rendering initials taken from the orphan's **real `name`
  field**. There's no "theme" concept stored anywhere — the color is recomputed
  client-side from the ID every render, not assigned/persisted.
- No theme field exists on the `Orphan` model (`apps/orphans/models.py`) — nothing
  to assign at registration, nothing for the admin to see/override, nothing for a
  theme to survive a redesign of the hash function (today, changing the hash
  algorithm would silently reshuffle every orphan's color).
- No pattern/texture system exists at all (current avatars are flat color fills).

## Gap

1. A **persisted theme assignment**, not a recomputed hash — needed so theme is
   stable across redesigns, edits, and (per F18) so emails sent over many months
   show a consistent color per child.
2. 12 curated theme definitions (not 5 generic MUI palette slots) with primary/
   soft/accent triads and pattern backgrounds, as design tokens.
3. A new `Avatar`-equivalent component supporting the mockup's 5 sizes + the
   "hero" variant (big initial, no consent-photo fallback shown unless approved —
   ties into F2).
4. Initials must come from a **pseudonym** (F2), not the real `name` — this frame
   and F2 are tightly coupled; building the theme system without the pseudonym
   field first just re-themes the existing privacy leak.

## Backend design

- **New field on `Orphan`:** `color_theme` — `CharField` with a 12-value
  `OrphanColorTheme` choices enum (mirrors the existing `Gender`/`CharityRole`
  enum pattern in `apps/core/choices.py`). Assigned automatically on creation
  (round-robin or random across the 12, admin-overridable) rather than left
  null/computed client-side.
- **Serializer change:** public orphan serializers (once a public read API exists
  per F4/F5 — currently donor-facing serializer specifics weren't separately
  audited here, follow up against `apps/orphans/serializers/`) add `color_theme`
  to their output. No new endpoint needed — it's a field, not a resource.
- **Admin:** the existing Django-admin/admin-console orphan create/edit forms
  (`apps/orphans/admin.py`, and the console's admin API) gain a `color_theme`
  select, defaulting to auto-assign with manual override allowed (e.g. to avoid
  two siblings getting visually-identical themes, an edge case worth a soft
  admin warning, not a hard constraint).

## Open questions

1. **Auto-assignment algorithm** — round-robin (even distribution) vs. random.
   Round-robin is simpler to reason about and avoids clustering; recommend it.
2. **Theme exhaustion** — with only 12 themes and (per the mockup) thousands of
   orphans, many will share a theme. Confirmed fine per the mockup's own framing
   ("recognize 'their' children by color" — this is about *recognition within a
   donor's own small set of sponsored children*, not platform-wide uniqueness).
3. Should `color_theme` be charity-scoped (unique within one charity) or
   platform-wide? No requirement stated; default to platform-wide (simpler) unless
   a charity reports visible collisions.
