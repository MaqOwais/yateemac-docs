# Donor-facing: Campaign pages

**Status:** Proposed · **Backend:** `campaigns/backend-design.md` in this repo ·
**Admin counterpart:** `campaigns/admin-frontend-design.md` in this repo
**Implementation home:** lives here until final, then summarized into
`yateemac/docs/campaigns-donor-frontend.md` for execution.

## Context

`docs/req_camp.md` asks for a Donorbox-style campaign experience for donors, plus a
**"camp tab" in the header** alongside the existing **Orphans** nav item. This doc
covers the public (non-admin) side: browsing campaigns, viewing a campaign's
progress, and donating — modeled on Donorbox's campaign page (hero, progress bar,
donate panel with preset amounts, updates feed).

## Routes

| Route | Page |
|---|---|
| `/{locale}/campaigns` | List — browsable/filterable grid of active campaigns |
| `/{locale}/campaigns/[slug]` | Detail — hero, progress, donate panel, updates |
| `/{locale}/campaigns/[slug]/donate/success` | Post-checkout success (mirrors `/donation/success`) |
| `/{locale}/campaigns/[slug]/donate/cancel` | Post-checkout cancel (mirrors `/donation/cancel`) |

`?preview=<token>` on the detail route renders a draft/paused campaign for an admin
following a preview link from the admin console (backend doc §4) — same page
component, no separate "preview mode" UI chrome beyond a small non-interactive
banner ("Preview — this campaign isn't published yet") so a charity reviewing the
link doesn't mistake it for live.

## Header nav

A new top-level **Campaigns** link in the main site header, next to **Orphans**
(currently the only cause-browsing nav item — see the header component used across
`/[locale]/page.tsx` and friends). Matches `req_camp.md`'s "camp tab for donor" note.

## List page (`/campaigns`)

Grid of cards (cover image, title, charity name, category chip, progress bar +
amount raised / goal, days left, urgency badge if high). Filters: category, country
— same filter-row pattern the orphans list already uses. Fetches
`GET /api/campaigns/` (cursor-paginated, `DefaultCursorPagination` per the backend
doc) via a new `src/lib/campaigns.ts` (`fetchCampaigns`, `fetchCampaign`), mirroring
`src/lib/orphans.ts`'s shape.

## Detail page (`/campaigns/[slug]`)

Three-part layout, Donorbox-style:

1. **Hero** — cover image, title, charity attribution (logo/initials chip + name,
   linking to nothing yet since charity public profiles aren't in scope here),
   verified badge if `is_verified`.
2. **Progress + donate panel** (sticky on desktop, like Donorbox's right rail) —
   progress bar (`amount_raised` / `goal_amount`), donor count, days left (hidden if
   `deadline` is null), then the donate UI:
   - Preset amount buttons from `preset_amounts` (e.g. `$25 / $50 / $100`) + a custom
     amount field — same `FInput`-style numeric entry the existing donation flow uses.
   - Optional message field + "donate anonymously" checkbox, posting to
     `CampaignDonation.is_anonymous`/`message` (a display-only opt-out of public
     attribution — not to be confused with `docs/anonymous-donations.md` in the
     backend repo, which covers guest/no-account checkout and is a separate,
     unrelated feature this flow does not depend on).
   - **Donate** button: if unauthenticated, same redirect-to-login-with-`next`
     pattern the orphan donate flow uses (`intent=donate` query param); if
     authenticated, creates a `CampaignDonation` then calls a new
     `startCampaignCheckout(reference)` in `src/lib/payments.ts` (sibling to the
     existing `startCheckout`, posting to
     `/payments/campaign-checkout/` instead of `/payments/checkout/`) and redirects
     to the returned Stripe Checkout URL — same two-step shape
     (`create → checkout`) the orphan donation flow already uses
     (`createDonation` then `startCheckout`, see `[id]/page.tsx`).
3. **Description + updates** — rendered rich-text message to donors, then a
   chronological feed of `CampaignUpdate`s (type badge, date, snapshot amount,
   body, image gallery) — this is the part of a Donorbox campaign page that builds
   donor trust after the initial ask, so it's a first-class section, not a
   collapsed/secondary tab.

## Success/cancel pages

Thin wrappers around the existing `/donation/success` and `/donation/cancel` page
components — same Stripe redirect contract (`session_id` query param if needed),
just pointed at the campaign instead of the orphan donation flow, and linking back to
`/campaigns/[slug]` instead of `/orphans/[id]`.

## i18n

Campaign `title`/`description` and update `title`/`body` come pre-localized from the
API (the backend resolves the active locale's translation server-side via parler,
same as orphans/charities) — no client-side translation switching needed beyond the
existing locale-prefixed API calls `src/lib/api.ts` already does.

## Open questions

1. **Card grid vs. Donorbox's list-with-filters layout** for `/campaigns` — proposed:
   card grid (consistent with the existing `/orphans` list's visual language) rather
   than copying Donorbox's denser list, since the two products serve adjacent but
   not identical audiences on this site.
2. **Anonymous donation checkbox copy/placement** — no existing precedent on the
   orphan donation flow to reuse (checked: no `is_anonymous`-style field exists
   there today), so copy/placement is a fresh small-UX decision at build time.
3. **Preview banner visual treatment** — placeholder description above; finalize at
   build time, not a blocker for the data/route design.
