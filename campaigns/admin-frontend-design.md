# Admin — Campaigns

**Status:** Proposed · **Depends on:** `yateemac` repo's `docs/admin/01`, `02`, `09`
(charities — campaigns are charity-owned, same scoping rules) · **Backend:**
`campaigns/backend-design.md` in this repo
**Implementation home:** lives here until final, then summarized into
`yateemac/docs/admin/11-campaigns.md` for execution.

## Context

Donorbox-style fundraising campaigns: a charity sets a title, goal amount, and a
message to donors; donors give directly to the campaign (not to a specific orphan).
Admins need to create/edit/publish campaigns, post progress updates, and **preview**
an unpublished campaign on the public site before going live (the explicit ask in
`docs/req_camp.md`).

## Screens

| Route | Screen |
|---|---|
| `/admin/campaigns` | List — searchable/filterable table |
| `/admin/campaigns/add` | Create form (page) |
| `/admin/campaigns/[id]` | Detail — progress, updates, donations |
| `/admin/campaigns/[id]/edit` | Edit form |
| `/admin/campaigns/[id]/updates/add` | Add update form |

## List

`AdminDataTable`. Columns: title, **charity (oversight only)**, category, country/city,
status chip (Draft/Active/Paused/Completed/Cancelled), goal amount, amount raised
(progress bar inline, same visual as the detail page's hero), days left, verified
badge. Header actions: **Add campaign**. Row click → detail.

Filters: status, category, country (mirrors the orphans list's filter row from `04`).

## Detail

`grid-profile` layout (same shell as `09`'s charity profile / `04`'s orphan profile):
sidebar card with cover image, title, charity chip, status/verified/urgency badges,
and a **Preview** button (top-right, always visible regardless of status); main column
with:

- **Progress** — amount raised / goal, donor count, days left, suggested-amounts
  list — read-only mirror of what the public donate panel renders, so an admin can
  sanity-check the numbers without leaving the console.
- **Description** — rendered translatable rich text (the donor-facing message),
  language tabs reusing `ParlerBar` in read mode.
- **Updates** — timeline of `CampaignUpdate`s (type badge, snapshot amount, published
  date), newest first. Action: **Add update**.
- **Donations** — paginated table of `CampaignDonation`s for this campaign (donor,
  amount, status, date), read-only; reuses the existing admin donations table
  component (`05`) with a campaign-scoped query instead of the global one.

Actions in the header: **Edit**, **Publish** (visible when `status=draft`, calls the
status-transition endpoint), **Pause**/**Resume** (when `active`/`paused`).

## Preview

Clicking **Preview** calls `POST /admin/campaigns/[id]/preview/`
(`campaigns/backend-design.md` §4 in this repo), which returns a signed,
15-minute `preview_url` pointing at the **public** site
(`/{locale}/campaigns/[slug]?preview=<token>`). The admin button opens it in a new tab
(`window.open`, `target="_blank"`) — no in-console iframe, since the public campaign
page needs its own full layout (header/footer/donate panel) for the preview to be a
faithful representation of what donors will see. A small toast confirms the link was
generated and copied to clipboard, so it's also easy to paste into Slack for a
charity to review.

The button is disabled (with a tooltip) if the campaign has no `goal_amount` or no
English title yet — same minimum-viable-content gate the public/published state
requires, so "preview" never shows a broken/empty page.

## Forms

Full-page forms (create + edit share one component), `02` field primitives:

- **Identity**: title (`FTransInput`, en/ar/fr via ParlerBar), charity (select —
  oversight only; single-charity mode pre-fills and locks it), category (`FSelect`
  from `CampaignCategory`), country/city.
- **Media**: cover image (`FDrop`).
- **Fundraising**: goal amount, deadline (date picker), preset donation amounts
  (a small repeatable chip-input — Donorbox shows 3–4 suggested amounts; default
  `[25, 50, 100]` matches the seeded example campaign in the backend's
  `seed_campaigns` command).
- **Message to donors**: description (`FTransTextarea` + rich text, same TinyMCE-class
  editor already used for orphan stories / charity mission text).

Create always lands in `Draft` (server-enforced, per the backend doc) — there's no
"publish on create" checkbox; publishing is a separate, explicit action on the detail
page so an admin can preview first.

## Updates form

Single page: type (`FSelect` from `CampaignUpdateType`), title/body
(`FTransInput`/`FTransTextarea`), published date (defaults to now), and an image
gallery upload (`CampaignUpdateImage`, ordered — reuse the multi-image upload pattern
from `06`'s delivery updates if one already exists, otherwise a simple ordered
`FDrop` list).

## Nav

Sidebar gains **Campaigns** (icon: `CampaignRounded` or `VolunteerActivismRounded`'s
sibling — final icon TBD at build time) between **Donations** and **Projects** in
`buildAdminNav` (`src/components/admin/shell/nav.tsx`), shown in both oversight and
single-charity scope (campaigns are charity-owned either way, unlike **Charities**
which only oversight sees).

## Scope

Oversight shows the charity column + a charity filter on the list, and the charity
select on the create form; single-charity hides both and locks every campaign to the
caller's own charity — same rule as orphans (`04`) and donations (`05`).

## Data layer

New `src/lib/admin/campaigns.ts`, following `src/lib/admin/charities.ts`'s shape
exactly: `fetchAdminCampaigns`, `fetchAdminCampaign`, `createAdminCampaign`,
`updateAdminCampaign`, `setCampaignStatus`, `requestCampaignPreview`,
`fetchAdminCampaignUpdates`, `createAdminCampaignUpdate` — all typed, all going
through the existing Axios instance (`src/lib/api.ts`), no new HTTP client.

## Open questions

1. **Preset-amounts editor UX** — chip-input vs. three fixed fields. Proposed:
   chip-input (ordered, 1–4 amounts) to match the backend's `JSONField` list shape
   without assuming a fixed count.
2. **Donations tab pagination size** — reuse the existing admin table's default page
   size (`AdminPageNumberPagination`, 20/page) unless a campaign donation volume
   warrants a different default; no reason to special-case this yet.
3. **Icon choice for the nav item** — placeholder above; pick during implementation
   to avoid blocking the design doc on a cosmetic detail.
