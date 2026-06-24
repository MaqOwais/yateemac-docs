# F18 — Updates inbox ★ (engagement driver)

**Status:** Proposed · **Depends on:** F5's milestone-feed design (same
underlying data, different scope — this is "all of a donor's updates", F5 is
"one orphan's updates")

## What the mockup shows

A persistent, filterable (by type: disbursal / orphan milestone / charity news
/ campaign) feed of all updates relevant to a donor, with unread markers,
photo thumbnails, and a "mark all as read" action. Framed explicitly as more
durable than email ("email is fragile; this is where lifetime value
compounds").

## Current state

**Does not exist** as a unified inbox. The underlying event types are scattered
across existing infrastructure at different levels of readiness:

- **Disbursal**: `apps/projects`'s `DeliveryUpdate` (per F5's finding) already
  has `notify_donor` and links to `donation`/`allocation` — the closest thing to
  a real "disbursal" record today, but it's project/delivery-stage data, not
  framed as a donor-facing feed item.
- **Orphan milestone**: same `DeliveryUpdate` model, per F5's open question
  about whether its `description` field doubles as milestone copy or whether a
  distinct type is needed.
- **Charity news**: no model found — charities have no "broadcast a note to all
  our donors" mechanism today.
- **Campaign updates**: `CampaignUpdate` already exists (per
  `yateemac-docs/campaigns/backend-design.md`) and is the most complete of the
  four types.
- **Read/unread state**: no per-user read-tracking found anywhere — this is new
  regardless of which event types get unified.

## Gap

1. A unification layer across (at least) `DeliveryUpdate` and `CampaignUpdate`
   into one donor-facing feed — these are different models with different
   shapes, so the API needs to normalize them into one response shape
   (type, title, body, published_at, image, related-entity-link).
2. A new "charity news" broadcast model — charity staff currently have no way
   to post a general update; this is genuinely new, not a unification of
   existing data.
3. Read/unread tracking per (user, update) pair.

## Backend design

- **New model: `DonorNotification`** (or similar) — a per-user, per-event
  **read-tracking + delivery record**, NOT a duplicate copy of the update
  content itself. Fields: `user` FK, `content_type` + `object_id` (generic FK
  to whichever update model — `DeliveryUpdate`, `CampaignUpdate`, or a new
  `CharityBroadcast`), `read_at` (null = unread), `created_at`. Generated when
  an update is published and donors who should see it are determined (e.g. all
  sponsors of the affected orphan/charity/campaign).
- **New model: `CharityBroadcast`** (charity FK, translatable title/body,
  published_at, image) — for "charity news" with no other natural home. Small,
  mirrors `CampaignUpdate`'s shape.
- **New endpoint** `GET /api/account/updates/` — joins `DonorNotification`
  rows for the current user against whichever underlying update model each row
  points to (via the generic FK), returns the normalized feed shape, supports
  `?type=` filtering and unread-count.
- **`POST /api/account/updates/mark-all-read/`** — bulk-sets `read_at` on the
  user's unread `DonorNotification` rows.

## Open questions

1. Fan-out cost: when a popular campaign posts an update, every donor to that
   campaign gets a new `DonorNotification` row — fine at current scale, but
   confirm this doesn't need a smarter fan-out (e.g. compute membership
   lazily at read time instead of writing N rows at publish time) before
   assuming the naive approach is fine long-term.
2. Does "charity news" need its own subscriber list (any donor who's ever
   given to that charity) or does it broadcast to literally every donor on the
   platform? The mockup's notification-prefs page (F20) implies it's
   charity-specific and opt-outable, suggesting the former.
