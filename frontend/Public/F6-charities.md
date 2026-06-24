# F6 — Charities list & detail (public)

**Status:** Proposed · **Depends on:** none

## What the mockup shows

A directory grid of partner charities (flag, name, country, founding year,
1-line mission, orphan count, active-needs count, "Visit charity" link). No
detail-page mockup was actually drawn beyond the grid, but the nav implies one
exists (`/charities/[id]` analogous to orphan detail).

## Current state

- **No public charities page exists at all.** Charity CRUD is admin-only —
  `src/app/[locale]/admin/charities/` on the frontend, `AdminCharityListView`/
  `AdminCharityDetailView` (`apps/orphans/admin_charity_urls.py`) on the backend.
- The `Charity` model already has every field the mockup's grid needs: `country`,
  translatable `name`/`description` (mission), `joined_at`, plus computed-able
  orphan/need counts via existing relations — this is a missing **endpoint**,
  not missing **data**.

## Gap

A public read API + two frontend pages (`/charities`, `/charities/[ref-or-id]`).
Everything else (data, translations, branding via `initials`/`brand_color`) is
already modeled.

## Backend design

- **New public endpoints** (`apps/orphans/urls.py`, currently has none for
  charities at all — confirm and add):
  - `GET /api/charities/` — list, filtered to `active=True`, returning name,
    country, city, mission excerpt, `orphans_count`, `active_needs_count`
    (both already computed in the admin charity serializer per
    `AdminCharityListSerializer`'s pattern in `yateemac-docs/campaigns/backend-design.md`'s
    research — reuse that aggregation logic for a public-facing version with
    fewer fields, dropping anything admin-only like banking details).
  - `GET /api/charities/{ref}/` — detail, same privacy rule (no banking/contact
    internals).
- No new model. This is a serializer + URL addition mirroring the admin
  charity API's read side, with sensitive fields (`iban`, `bank_name`, contact
  email/phone) stripped.

## Open questions

1. Does the detail page need anything beyond what the grid card already shows
   (the mockup didn't draw a distinct detail layout)? If not, this could ship as
   list-only initially with detail deferred.
2. Should a public charity page link out to that charity's orphans (filtered
   `/orphans?charity=X`) — likely yes, but confirm the orphans list (F4) supports
   a charity filter param already.
