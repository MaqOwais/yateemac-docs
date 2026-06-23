# Design: Campaign Fundraising (Donorbox-style campaigns)

**Status:** Proposed
**Author:** MaqOwais
**Date:** 2026-06-22
**Affected services:** `yateemac-api` (primary), `yateemac` (frontend follow-up — see
`campaigns/admin-frontend-design.md` and `campaigns/donor-frontend-design.md` in this
repo)
**Branch:** `feature/campaign` (in `yateemac-api` and `yateemac`)
**Implementation home:** this doc lives in `yateemac-docs` until the design is final,
then a summarized version moves into `yateemac-api/docs/` for execution.

## Context

`docs/req_camp.md` (monorepo notes) sketches a request for charity-run fundraising
campaigns, modeled on Donorbox: a charity sets a title, a fundraising goal, and a
message to donors; donors give directly to the campaign rather than to a specific
orphan; admins manage campaigns from the admin console and can **preview** an
unpublished campaign on the public site before it goes live.

An `apps/campaigns` app already exists on `develop`, but it is an unfinished scaffold:

- `Campaign`, `CampaignUpdate`, `CampaignUpdateImage` models exist (translatable via
  django-parler, audited via `simple_history`), with migrations already applied.
- `CampaignStatus`, `CampaignCategory`, `CampaignDonationStatus`, `CampaignUpdateType`
  choices exist in `apps/core/choices.py`.
- `Campaign` is registered in Django admin (`apps/campaigns/admin.py`) with a
  `TinyMCE`-backed translatable form — usable today for manual data entry, but not
  the admin **console** (the custom DRF-backed admin API the frontend talks to).
- `apps/campaigns/urls.py` is stubbed — the view imports are commented out. There is
  **no public read API**.
- There is **no admin CRUD API** at all — none of the `admin_urls.py` /
  `admin_views.py` / `admin_serializers.py` files that every other domain
  (`orphans`, `donations`, `projects`, `accounts`) has for the admin console.
- `apps/campaigns/serializers/campaign_list.py` is broken: wrong class name
  (`OrphanListSerializer`), references an undefined `rand` module, and the
  `get_cover_image` / `get_short_description` methods aren't wired to declared
  `SerializerMethodField`s. `campaign_detail.py` is empty.
- `Campaign.amount_raised` and `Campaign.donors_count` (in `models.py`) read from
  `self.campaign_donations` — a related name that **does not exist anywhere in the
  codebase**. There is no `CampaignDonation` model. Calling either property today
  raises `AttributeError`. The `seed_campaigns` management command's docstring
  explicitly confirms this: *"No CampaignDonation records are created."*
- No Stripe checkout wiring exists for campaign donations. The existing
  `CreateStripeCheckoutSessionView` (`apps/payments/views/stripe_checkout.py`) and the
  webhook handler (`apps/payments/views/stripe_webhook.py`) are hard-coded to the
  orphan-item `Donation` model (`apps/donations`).

So the real scope of this feature is: **finish the data model (add the missing
`CampaignDonation` + payment flow), then build the admin CRUD API, the public read
API, and the preview mechanism** — not a from-scratch design.

## Goal

1. A charity admin/financial staff member (or a platform admin) can create, edit, and
   publish a campaign: title, goal amount, message to donors (description), cover
   image, category, country/city, deadline, suggested donation amounts.
2. A donor can browse public campaigns, view a campaign's progress (amount raised /
   goal, donor count, days left), and donate a one-time amount via Stripe Checkout.
3. An admin can **preview** a draft/unpublished campaign on the public frontend before
   publishing, without making it visible to the public.
4. Everything follows existing project conventions: charity-scoped admin permissions
   (`IsPlatformAdmin` / `HasCharityRole` / `CharityScopedQuerysetMixin`), the
   PENDING → CHECKOUT_STARTED → CONFIRMED Stripe flow, django-parler translations,
   `simple_history` audit trail, drf-spectacular schema coverage.

## Non-goals

- **Recurring / monthly donations.** v1 is one-time donations only (decision: the
  existing `Donation` flow's complexity is already non-trivial; recurring requires
  Stripe Billing/subscriptions, dunning, and donor-facing subscription management —
  a separate project). `CampaignDonationStatus` already has no `ALLOCATED` /
  `IN_PROGRESS` / `DELIVERED` states (unlike `DonationStatus`), confirming campaign
  donations are cash-only with no delivery workflow — consistent with this scope.
- **Platform-run campaigns with no charity owner.** `Campaign.charity` stays a
  required `ForeignKey` (already modeled that way) — every campaign belongs to
  exactly one charity, mirroring `Orphan`/`DonationItem`.
- **Campaign-to-orphan linkage.** A campaign is a charity-level fundraiser, distinct
  from per-orphan donation items. Out of scope to relate the two in v1.
- **Donor comments/social proof feed, embeddable widgets, team fundraising pages**
  (Donorbox features beyond the brief in `req_camp.md`).

## Design overview

### 1. `CampaignDonation` model (new model in `apps/campaigns/models.py`)

**Decision: lives in `apps/campaigns/models.py`**, not `apps/donations`. Rationale:
it's conceptually a campaign sub-resource (`campaign.campaign_donations`, matching the
related name the model already assumes), and keeping it next to `Campaign` keeps the
campaigns domain self-contained and avoids a circular import (`apps.donations`
doesn't need to know about campaigns at all). `apps.payments` already imports
`apps.donations` models directly today (no abstraction layer), so the same
direct-import pattern is used for `apps.campaigns`.

Mirrors `Donation` (`apps/donations/models.py:115`) field-for-field where it makes
sense, dropping fields that don't apply (no delivery lifecycle):

| Field | Type | Notes |
|---|---|---|
| `reference` | `CharField(max_length=20, unique=True, editable=False)` | `CAMP-{year}-{seq:04d}`, same generation pattern as `Donation._generate_reference` |
| `campaign` | `ForeignKey(Campaign, related_name="campaign_donations")` | Matches the related name `Campaign.amount_raised` / `donors_count` already expect |
| `user` | `ForeignKey(User, related_name="campaign_donations")` | |
| `amount` | `DecimalField(max_digits=10, decimal_places=2)` | Matches `Donation.total_price`'s precision |
| `status` | `CharField(choices=CampaignDonationStatus.choices, default=PENDING)` | Reuses the **existing** `CampaignDonationStatus` choice in `apps/core/choices.py` — no new choice needed |
| `is_anonymous` | `BooleanField(default=False)` | Donor opts out of public attribution (e.g. on the updates feed / a future donor wall) — a display-only flag, unrelated to `docs/anonymous-donations.md`'s guest-checkout (no-account) feature, which `CampaignDonation` does not adopt in v1 (`user` stays a required FK, matching `Donation` as it exists today, before/independent of that doc's nullable-`user` proposal) |
| `message` | `TextField(blank=True)` | Optional donor message, a small Donorbox touch ("leave a message of support") |
| `stripe_payment_intent_id` / `stripe_checkout_session_id` | `CharField(blank=True)` | Same as `Donation` |
| `confirmed_at` | `DateTimeField(null=True, blank=True)` | Single lifecycle timestamp (no allocation/delivery timestamps needed) |
| `created_at` / `updated_at` | timestamps | |
| `history` | `HistoricalRecords()` | Matches every other model |

Status machine (subset of `Donation`'s, since there's no delivery phase):

```
PENDING → CHECKOUT_STARTED → CONFIRMED → COMPLETED   (COMPLETED set immediately after CONFIRMED; see note below)
        ↘ FAILED                       ↘ REFUNDED
CHECKOUT_STARTED → CANCELLED  (donor abandons checkout)
```

`CampaignDonationStatus` already defines `CONFIRMED` and `COMPLETED` as distinct
states (mirroring `Donation`), but since there's no delivery pipeline for a campaign
donation, `CONFIRMED` and `COMPLETED` are functionally the same event here — the
webhook sets `CONFIRMED` and `confirmed_at` together, and `COMPLETED` is left for a
hypothetical future step (e.g. a thank-you/receipt flag) rather than introduced now.
`Campaign.amount_raised` already filters on `{CONFIRMED, COMPLETED}`
(`models.py:131`), so this requires no change to the existing property.

A `can_transition_to` / `transition_to` pair is added, copying `Donation`'s pattern
exactly (same `ALLOWED_STATUS_TRANSITIONS`-style dict), so the webhook and checkout
view read the same way as the existing payment code.

### 2. Public read API (`apps/campaigns/urls.py`, `apps/campaigns/views.py`)

Mounted at `/{locale}/api/campaigns/` (already wired into `config/urls.py`, just
unused). Two endpoints, list + detail, following the `orphans` app's public-API shape:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/campaigns/` | GET | Paginated (`DefaultCursorPagination`, matches `orphans`), filterable by `category`, `country`, `status=active` (default — published campaigns only) |
| `/api/campaigns/<slug>/` | GET | Full detail incl. `translations`, `updates` (nested, newest-first — `CampaignUpdate.Meta.ordering` already set), `amount_raised`, `donors_count`, `days_left` |

`AdminCharityListSerializer`-style fix-up: replace the broken
`campaign_list.py`/`campaign_detail.py` with corrected serializers:

- `CampaignListSerializer` (fixes the class name, drops the `rand` bug, computes
  `amount_raised`/`donors_count`/`days_left` from the model properties already
  defined, uses `AbsoluteFileUrlMixin` + `get_file_url` for `cover_image` exactly
  like `AdminCharityListSerializer` does for charity logos).
- `CampaignDetailSerializer` (new) — adds `translations` dict (parler
  `apply_translations`/`read_translations` helpers already exist in
  `apps.core.parler_utils`, reused as-is) and nested `updates`.

**Visibility rule:** the public list/detail queryset is filtered to
`status=CampaignStatus.ACTIVE` (or `COMPLETED`, so finished campaigns stay visible
with their final total — Donorbox keeps closed campaigns visible). `DRAFT`,
`PAUSED`, `CANCELLED` are hidden from the public endpoints — **except** when a valid
preview token is presented (see §4).

### 3. Admin CRUD API (`apps/campaigns/admin_urls.py`, `admin_views.py`, `admin_serializers.py`)

New files, following the exact pattern of `apps/orphans/admin_charity_views.py` /
`admin_charity_serializers.py` (read earlier while researching this doc). Mounted at
`/{locale}/api/admin/campaigns/` (new line in `config/urls.py`'s `i18n_patterns`
block, alongside the other `api/admin/*` routes).

| Endpoint | Method | Permission | Notes |
|---|---|---|---|
| `/api/admin/campaigns/` | GET | `IsAdminConsoleUser` + `CharityScopedQuerysetMixin` | Charity staff see only their charity's campaigns; platform admins see all (optionally narrowed by `?charity=<id>`, same as `AdminCharityListView`) |
| `/api/admin/campaigns/` | POST | `HasCharityRole(ADMINISTRATOR, FINANCIAL)` | Create — always starts `status=DRAFT` regardless of payload (mirrors `AdminCharityCreateSerializer` forcing `active=True, verified=False` server-side) |
| `/api/admin/campaigns/<id>/` | GET/PATCH | `HasCharityRole(ADMINISTRATOR, FINANCIAL)` (write) / `IsAdminConsoleUser` (read) | `status` transitions (`DRAFT → ACTIVE`, `ACTIVE → PAUSED`, etc.) go through a small `can_transition_to` check on `Campaign` too — reuses the same pattern as `Donation`, prevents e.g. publishing a campaign with no `goal_amount` |
| `/api/admin/campaigns/<id>/preview/` | POST | `IsAdminConsoleUser` | Issues a signed preview link — see §4 |
| `/api/admin/campaigns/<id>/updates/` | GET/POST | `HasCharityRole(...)` | `CampaignUpdate` CRUD, scoped through `campaign__charity` (matches the existing `scope_charity_field="orphan__charity"` pattern used for nested resources) |

`AdminCampaignWriteSerializer` accepts the same shape the public detail serializer
returns translations in (`{"en": {"title": ..., "description": ...}, "ar": {...},
"fr": {...}}`), exactly like `AdminCharityCreateSerializer`/`AdminCharityWriteSerializer`
already do for charities — this is the convention the frontend admin forms (charity
add/edit) are already built against, so campaign forms can reuse the same pattern.

`short_name`-style immutability doesn't apply here (campaigns use a `slug`, not a
generated short code), but the **slug is still generated server-side from the English
title** on create (via `django.utils.text.slugify`, with the same "exclude existing,
append suffix on collision" pattern `generate_short_code` uses for charities) — not
client-supplied, to avoid slug-typo/collision bugs in URLs.

### 4. Preview mechanism (signed link)

Decision: a short-lived **signed token**, not auth-gated rendering. This lets an
admin share a preview with a non-technical stakeholder (the charity itself, reviewing
copy before publishing) without giving them a login.

- `POST /api/admin/campaigns/<id>/preview/` (any `IsAdminConsoleUser` with access to
  that campaign) returns `{"preview_url": "https://.../{locale}/campaigns/<slug>?preview=<token>"}`.
- The token is generated with Django's `django.core.signing.TimestampSigner`
  (already a stdlib-adjacent dependency, no new package), signing the campaign ID:
  `signing.dumps({"campaign_id": id})`. `max_age` enforced at verification time —
  **15 minutes**, long enough to view and share a link in a Slack message, short
  enough that a leaked link doesn't stay valid indefinitely.
- The public detail endpoint (`GET /api/campaigns/<slug>/`) accepts an optional
  `?preview=<token>` query param. If present and the signature verifies (correct
  campaign ID, not expired), the `status=ACTIVE` visibility filter is bypassed **for
  that single request only** — no session, no cookie, nothing persisted.
- Invalid/expired/mismatched token → falls through to the normal visibility rule
  (404 if the campaign isn't published), never a 500 or a different error shape, so
  a stale link just looks like "campaign not found" rather than leaking whether the
  campaign exists.
- No new model/table — this is entirely stateless, which keeps it additive and
  trivially reversible (deleting the view code fully removes the feature with no
  migration).

### 5. Stripe checkout + webhook integration (`apps/payments`)

**Decision: a second, parallel checkout view + a `kind`-discriminated webhook
processor**, rather than generalizing `CreateStripeCheckoutSessionView` to handle both
`Donation` and `CampaignDonation`.

- New `CreateCampaignCheckoutSessionView` (`apps/payments/views/stripe_checkout.py`,
  same file) — same shape as `CreateStripeCheckoutSessionView` but looks up
  `CampaignDonation` by reference instead of `Donation`, and has no item-reservation
  step (`item_claim` doesn't apply — a campaign donation never "holds" anything).
  Mounted at `/{locale}/api/payments/campaign-checkout/`.
- `build_stripe_metadata` (`apps/donations/utils/stripe.py`) gains a sibling
  `build_campaign_donation_metadata`, identical shape but with `"kind":
  "campaign_donation"` added. The existing `build_stripe_metadata` is updated to add
  `"kind": "donation"` for symmetry (additive, doesn't change its existing keys).
- `StripeWebhookView._process_event` (`apps/payments/views/stripe_webhook.py`)
  branches on `metadata.get("kind")`: `"donation"` (or missing, for backward
  compatibility with any in-flight sessions created before this change) keeps the
  exact existing code path untouched; `"campaign_donation"` runs the analogous
  `CampaignDonation` lookup/transition logic. This is the smallest change that
  doesn't risk regressing the existing, already-in-production donation flow — see
  **Alternatives** for why a unified processor was rejected.
- No `item_claim`-equivalent reservation/exclusivity step: a campaign has no fixed
  inventory to reserve, so `CHECKOUT_STARTED` is set directly without locking
  anything, same as how `Donation.mark_checkout_started()` doesn't depend on item
  state, just simpler (no `extend_reservation` call needed).
- Success/cancel redirect URLs follow the existing pattern:
  `{FRONTEND_BASE_URL}/{locale}/campaigns/{slug}/donate/success` and `/cancel`
  (new pages on the frontend — see the frontend design doc).

### 6. Django-admin fix-up

`apps/campaigns/admin.py` already exists and works for manual data entry — no changes
needed there. It remains available as a power-user/ops fallback, same role it plays
for every other model (`orphans`, `donations`, etc. are all also registered in
Django admin *and* have a separate console API).

## Edge cases

- **Goal amount edited after donations exist.** Allowed (charities may need to revise
  a target), but `goal_amount` cannot be set below `amount_raised` — validated in
  `AdminCampaignWriteSerializer.validate_goal_amount`, mirroring how other admin
  serializers validate against live aggregates.
- **Publishing with `goal_amount` unset or zero.** Blocked: `DRAFT → ACTIVE`
  transition requires `goal_amount > 0` (campaigns model already requires
  `goal_amount`, this just enforces it's meaningful before going live).
- **Deadline in the past.** `days_left` already clamps to `0` (`models.py:163`); the
  campaign isn't auto-paused — a charity may keep a campaign open past its original
  deadline (common Donorbox behavior: deadlines are a soft urgency cue, not a hard
  cutoff).
- **Abandoned campaign checkout.** Same pattern as orphan donations: a Celery beat
  task (new, mirrors `release_expired_item_reservations`) sweeps
  `CHECKOUT_STARTED` campaign donations past a TTL and marks them `CANCELLED`. Unlike
  `DonationItem`, there's nothing to "release" (no reservation), so this is just a
  status cleanup for accurate admin reporting — not a correctness requirement.
- **Preview token for a campaign that's since been published.** Harmless — the
  preview bypass only matters when the normal filter would otherwise hide the
  campaign; if it's already `ACTIVE`, the token is simply redundant.
- **Preview token for a deleted/never-existing campaign ID.** `signing.loads` succeeds
  (the signature is valid), but the subsequent `Campaign.objects.get(id=...)` 404s
  through the normal not-found path.

## Migration & rollout

1. `apps/campaigns/migrations/0006_campaigndonation.py` — additive, new table only.
   No backfill needed (no campaign donations have ever been created — confirmed by
   `seed_campaigns`'s docstring).
2. `apps/payments` — no migration; webhook/checkout changes are code-only.
3. `config/urls.py` — add the one new `api/admin/campaigns/` line inside
   `i18n_patterns`.
4. Backward compatible throughout: existing `Donation`/orphan-item flow is untouched
   except for the additive `"kind": "donation"` metadata key, which nothing reads
   today (added only so the webhook's `kind` branch has a value to match against for
   *new* sessions; old in-flight sessions without the key fall through to the
   existing `donation` branch via the `or missing` rule in §5).

## Alternatives considered

- **Unify `Donation` and `CampaignDonation` into one polymorphic model** (e.g. a
  `donation_type` discriminator + nullable FKs to either `DonationItem` or
  `Campaign`). Rejected: `Donation`'s delivery lifecycle
  (`ALLOCATED`/`IN_PROGRESS`/`DELIVERED`, `item_claim` exclusivity) doesn't apply to
  campaigns at all, so a shared model would carry a pile of always-null fields and
  conditional logic. Two small, honest models is simpler than one model with two
  personalities — consistent with how `CampaignDonationStatus` was already defined
  as its own enum rather than reusing `DonationStatus`.
- **Generalize the single Stripe webhook processor with no `kind` branch** (e.g. try
  `Donation` lookup, fall back to `CampaignDonation` lookup by reference prefix).
  Rejected: implicit dispatch-by-guessing is fragile and harder to reason about than
  an explicit `kind` field set at checkout-session-creation time; it also risks a
  reference-prefix collision silently routing an event to the wrong model.
- **Auth-gated preview** (render unpublished campaigns to logged-in staff only, no
  token). Simpler (no signing, no query param), but not shareable with the charity
  itself or other non-staff stakeholders reviewing copy before launch — rejected per
  the resolved decision in this doc's review.
- **Make `Campaign.charity` nullable for platform-run campaigns.** Rejected for v1 —
  no current requirement for a charity-less campaign, and every permission/scoping
  helper (`CharityScopedQuerysetMixin`, `HasCharityRole`) assumes a charity exists on
  the row being scoped.

## Open questions

- **Currency.** `Campaign.goal_amount` has no currency field (implicitly USD, like
  `Donation.total_price`). Fine for v1 given the rest of the platform is USD-only
  end-to-end, but flagging in case multi-currency comes up before this ships.
- **Refund UX for campaign donations.** `CampaignDonationStatus.REFUNDED` exists, but
  this doc doesn't define an admin-initiated refund flow (the existing `Donation`
  refund path, if any, should be checked for reuse rather than designed fresh here).
- **Campaign deletion.** Not addressed — likely soft-delete/archive only
  (`status=CANCELLED`), never a hard delete, consistent with `Charity.active` being a
  flag rather than row deletion elsewhere in the codebase. Confirm before
  implementation.

## Implementation status

Not started. This document precedes any code change on `feature/campaign`.
