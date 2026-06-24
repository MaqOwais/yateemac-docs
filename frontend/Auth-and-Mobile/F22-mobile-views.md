# F22 — Mobile views

**Status:** Proposed · **Depends on:** all of the above (this is a responsive
treatment, not a separate feature) · **Type:** cross-cutting, no backend impact

## What the mockup shows

380px-width treatments of the orphans list (filter sheet instead of sidebar),
orphan detail (sticky bottom CTA), and donor account (bottom tab bar instead of
left sidebar nav).

## Current state

Per the frontend audit: MUI responsive breakpoints are used throughout, a
`useScreen` hook exists but is "not heavily used," no mobile-specific filter
sheet or bottom tab bar pattern was found, and the sticky-bottom-CTA pattern
already exists on the orphan detail page (`?intent=donate`) and is
mobile-compatible as-is.

## Gap

1. Filter sheet (bottom-sheet modal) for the orphans list on small screens,
   replacing the current sidebar — likely collapses/hides today rather than
   transforming into a sheet; confirm current small-screen behavior before
   assuming this is fully missing vs. just needing a UX upgrade.
2. Bottom tab bar for the donor account section on mobile, replacing the left
   sidebar nav — `acct-sidebar` in the mockup is a persistent rail; on mobile it
   should likely become 4 bottom tabs (Home/Orphans/Updates/Account per the
   mockup's example) rather than a hidden hamburger menu.

## Backend design

None — this is purely a responsive-layout frame. No new data, no new
endpoints. Worth noting only because every other frame's mobile rendering
depends on this one's patterns (bottom tab bar, filter sheet) being built once
and reused, rather than each page inventing its own mobile treatment.

## Open questions

1. Bottom tab bar's 4 destinations (Home/Orphans/Updates/Account) — confirm
   this is the intended fixed set across the whole donor account section,
   since the desktop sidebar has 9 items; the mobile tab bar necessarily
   collapses most of them under "Account."
