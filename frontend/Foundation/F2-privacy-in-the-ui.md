# F2 — Privacy in the UI

**Status:** Proposed · **Depends on:** none (foundational, pairs with F1) ·
**Blocks:** F4, F5, F10, F23 — anywhere a child's identity is rendered

## What the mockup shows

A "shown publicly" / "never shown" split: pseudonym, gender icon, age **band**
(not exact age), country (not city), education level, sanitized story, donation
needs, and consent-gated photos are shown; real name, exact DOB, city/region/
facility address, school/teacher names, family member names, and detailed medical/
behavioral info are never shown. Plus four concrete UI patterns: a quiet privacy
footer line on every card/profile, age bands instead of exact ages, no
"share this orphan" social buttons (sharing routes to the org, not the child), ref-
code URLs instead of name-slugs, a soft 5-profile browse limit before nudging
account creation, and a sub-60-second admin takedown action.

## Current state

This is the largest gap in the whole audit. Today:

- `Orphan.name` (`apps/orphans/models.py`, translatable field) **is the real
  name** — there is no separate pseudonym field. Whatever's in `name` is what
  donors see, full stop.
- `Orphan.birth_date` is an exact `DateField`. No age-band derivation exists
  anywhere in the codebase (frontend or backend) — `OrphanType` just carries
  `birthDate` through.
- `Orphan.city` is a plain `CharField`, shown alongside `country` — the mockup
  wants country-only.
- `Orphan.avatar` is a single `ImageField` with **no consent flag, no EXIF
  stripping, no review-status field**. Whatever's uploaded is whatever's served.
- No ref-code-only URL convention confirmed either way — not specifically
  audited, but `Orphan.reference` already exists as a field (used in admin), so
  the building block for ref-based URLs is there.
- No soft browse limit, no takedown/retirement mechanism (`apps/orphans/models.py`
  has no `deactivated_at`/`retired_at`, only `active` and `verification_status`,
  per the backend audit) — pulling a profile today means an admin manually
  flipping `active=False` through the existing admin tooling, with no SLA and no
  donor-facing "neutral 404 + pause pending donations + notify sponsors" flow.
- No social-share component was found tied to orphan pages specifically (not
  confirmed absent, just not found in the audit — verify before assuming it's
  clean).

## Gap

Every bullet in "Current state" is a gap. This is not a frontend-only fix — the
real name, exact DOB, and city are stored and returned by the API today, so a
frontend-only redesign would just be presentational lipstick over a data leak.
The fix has to start in the data model.

## Backend design

- **`Orphan` model additions** (`apps/orphans/models.py`):
  - `pseudonym` — translatable `CharField` (parler), distinct from `name`. Public
    serializers expose `pseudonym`; `name` becomes admin/internal-only (already
    structurally easy since translatable fields are opt-in per serializer).
  - `age_band` — either a computed property (derive from `birth_date` server-side,
    e.g. "0–5", "6–8", "9–11", "12–14", "15–17") or a stored field set at
    intake. Recommend **computed property**, like `Campaign.days_left` already
    does elsewhere in the codebase — avoids a denormalized field going stale as
    birth_date doesn't change but band boundaries might be revisited.
  - Drop `city` from public serializers (keep the field — charities/admins still
    need it operationally — just stop returning it on donor-facing endpoints).
  - `photo_consent_reviewed` (bool) + `photo_consent_at` — gates whether `avatar`
    is ever returned by the public serializer; default `False`, so new uploads
    don't go live until reviewed.
  - `deactivated_at` / `takedown_reason` — for the sub-60s takedown: setting
    this should be a single admin action that (a) 404s the public detail
    endpoint immediately, (b) pauses any `DonationItem`s tied to the orphan
    (reuse `item_claim.release()` per the exclusive-items design), and (c)
    queues a neutral notification to existing sponsors (new notification type,
    see F23's doc for the email-template angle).
- **EXIF stripping** — add at upload time (Pillow's `Image.open(...).getexif()`
  removal, or a dedicated library) in whatever view handles `avatar` uploads;
  not yet located precisely in this audit — confirm the upload path before
  implementing.
- **Soft browse limit** — likely simplest as a frontend session-counter (5 views
  → signup prompt) rather than a backend rate limit, since it's a UX nudge, not
  a security control; no backend change needed unless abuse patterns emerge.

## Open questions

1. **Migrating existing orphan records.** Real names are already stored in
   `name` for existing rows. Does `pseudonym` get backfilled (auto-generate?
   charity staff manually assign?) or does this apply to new intake only, with a
   one-time charity-by-charity migration pass? This is the single biggest
   rollout question in the whole frontend rebuild — needs a decision before any
   code lands, not just a frontend design call.
2. **Age band boundaries** — the mockup uses 0–5/6–8/9–11/12–14/15–17 in some
   places and 0–5/6–11/12–17 in others (compare F1's filter rail vs. F4's age
   filter checkboxes) — pick one set and use it consistently.
3. Who can override the photo-consent gate, and is there an audit trail
   requirement (likely yes, given `simple_history` is already standard practice
   across this codebase)?
