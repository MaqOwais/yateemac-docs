# Template: Idea → Execution (frontend + backend-api)

This is the standard shape for a feature/frame doc in this repo, from first idea to
shippable code in **both** `yateemac` (frontend) and `yateemac-api` (backend). It's
grounded in the actual conventions documented in each repo's own `CLAUDE.md`,
`README.md`, `docs/code-review-process.md`, and `docs/release-checklist.md` — not
invented process. Where a section maps to one of those conventions, it says so.

Copy this file into a frame/feature's folder as `TEMPLATE-FILLED.md` (or replace the
existing design doc once it's mature enough to follow this shape) and fill in each
section. Delete instruction text (in *italics*) as you go; an empty section with
nothing to say is fine to remove, but don't skip a section because it's hard —
that's usually the section carrying the real risk.

---

# [Frame/Feature ID] — [Name]

**Status:** Idea / Proposed / Approved / In Progress / Staging QA / Shipped
**Author(s):**
**Date:**
**Affected repos:** `yateemac` (frontend) / `yateemac-api` (backend) / both
**Depends on:** *(other frames/features this needs first)*
**Blocks:** *(other frames/features waiting on this)*
**Design doc required?** *(per both repos' `CLAUDE.md` "Design docs" section: yes if
this touches the data model, auth/payment flow, public API contract, or crosses
service boundaries; a clear PR description is enough otherwise — say which, and why)*

## 1. Idea

*One paragraph. What's the problem or opportunity? Where did this come from — a
mockup frame, a user request, a bug, a strategic decision? Link the source.*

## 2. Goals

*Bullet list. What does "done" mean for this, concretely?*

## 3. Non-goals

*Bullet list. What's explicitly out of scope, and why — saves re-litigating scope
mid-implementation.*

## 4. Current state (audit before designing)

*Don't design against what you assume exists — check. For each relevant area, state
EXISTS (file path) / PARTIALLY EXISTS (what's there, what's missing) / DOES NOT
EXIST. This is what separates a real design doc from a wishlist.*

**Backend (`yateemac-api`):**
- Models (`apps/<app>/models.py`):
- Endpoints (`apps/<app>/urls.py`, `admin_urls.py`):
- Choices/enums (`apps/core/choices.py`):
- Permissions/scoping (`apps/core/permissions.py`, `admin_scope.py`):

**Frontend (`yateemac`):**
- Pages/routes (`src/app/[locale]/...`):
- Components (`src/components/...`):
- Data layer (`src/lib/...`):
- i18n keys (`messages/{en,ar,fr}.json`):

## 5. UX / design

*Reference the source mockup/frame if there is one. Describe the screens/states
(loading, empty, error, success). Note anything that needs new copy — every new
piece of donor-facing or admin-facing text needs a key in **all three** locale files
(`en`, `ar`, `fr`) per `yateemac/CLAUDE.md`'s i18n rule; a key present in only one
locale is a bug, not a follow-up.*

## 6. Data model (backend)

*New models/fields, with type and purpose. Follow existing conventions: translatable
fields via django-parler (`TranslatedFields`) if user-facing text varies by locale;
`HistoricalRecords` on every model (audit trail is the house standard, not optional);
status/lifecycle fields as a `TextChoices` enum in `apps/core/choices.py`, not a raw
string. State the migration shape (additive vs. requires backfill) — see §11.*

| Model | Field | Type | Notes |
|---|---|---|---|

## 7. API design (backend)

*Endpoint table: method, path (note the locale prefix — most routes live under
`i18n_patterns` per `config/urls.py`, except Stripe webhooks), permission class,
request/response shape. Reuse existing permission helpers
(`IsPlatformAdmin`/`IsAdminConsoleUser`/`HasCharityRole`/`CharityScopedQuerysetMixin`)
rather than inventing new ones unless the access pattern is genuinely new.*

| Method | Path | Permission | Purpose |
|---|---|---|---|

*OpenAPI schema impact: `schema.yml` is committed and CI checks for drift
(`docs/code-review-process.md`). New/changed endpoints need
`python manage.py spectacular --fail-on-warn --file schema.yml` regenerated as part
of the PR, not deferred to release.*

## 8. Frontend implementation

*Routes (`src/app/[locale]/...`), components and where they live by domain
(`src/components/<domain>/`), new `src/lib/<domain>.ts` functions calling the API
layer (reuse the existing Axios instance in `api.ts` — locale prefix, JWT, refresh
queue are handled there, don't reimplement). State management: extend an existing
context (e.g. `DonationPlanContext`) or component-local state — this repo has no
global store (Redux/Zustand), don't introduce one. Validation: Zod schema in
`src/schemas/` if this involves a form. Confirm compliance with the UI Design Rules
in `yateemac/CLAUDE.md` (MUI layout primitive order, no hardcoded spacing, Motion for
animation, MUI icons only) — these are "hard constraints," not style suggestions.*

## 9. Cross-cutting concerns

- **Translations:** every new string has a key in `en.json`, `ar.json`, `fr.json`.
- **Privacy/safeguarding:** if this touches orphan-identifying data, check it against
  this repo's `frontend/Foundation/F2-privacy-in-the-ui/` design before adding any
  field to a public serializer.
- **Admin help sync:** if this adds/changes an admin-console screen, update the
  matching article in `src/lib/admin/help.ts` (`Admin.help.sections.<id>`, all three
  locales, `authored: true` once written) — `yateemac/CLAUDE.md` treats this as part
  of the change, not a follow-up PR.
- **Accessibility:** *(call out anything specific — keyboard nav, screen-reader
  labels on icon-only buttons, color contrast for new theme colors, etc.)*

## 10. Async / infrastructure

*Celery tasks (new or modified), Stripe webhook event handling, SendGrid template IDs
(new `SENDGRID_*_TEMPLATE_ID` env vars need adding to both repos' env var tables and
`.env`/Heroku config vars), Redis/caching, S3 storage considerations (signed URLs
expire after 1 hour — don't have the frontend cache them).*

*If this adds a new media field (avatar, cover image, attachment, etc.): staging and
prod each have their **own S3 bucket and IAM user** (per `yateemac-api/README.md`'s
architecture diagram) — config vars (`AWS_STORAGE_BUCKET_NAME`,
`AWS_S3_REGION_NAME`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) get set
**per environment**, not once. New Heroku config vars of any kind (new
`SENDGRID_*_TEMPLATE_ID`, a new Stripe key, etc.) need setting on both the staging
and prod Heroku apps independently — note that explicitly here so it isn't
discovered missing mid-deploy.*

*If this adds or changes a Celery task: confirm whether it needs `celery beat`
(scheduled) or just the worker (`celery -A config worker`) — per the release
checklist, beat isn't running by default and existing scheduled tasks
(`release_expired_item_reservations`) already depend on someone remembering to
check it post-deploy. State which dyno(s) this needs running.*

## 11. Migration & rollout (backend)

*Is this additive (safe to deploy without data loss) or does it need a backfill /
two-phase migration (add nullable → backfill via `RunPython` → make non-null in a
later migration), per the pattern already used for the donation-type enum→FK
migration? Any one-off management commands needed post-deploy — these go into
`docs/release-checklist.md`'s "Pending data steps" section for the release that ships
this, and get removed from that doc once shipped everywhere.*

## 12. Testing plan

**Backend:** new `pytest` cases (`apps/<app>/tests.py` or a dedicated test module) —
`pytest -n auto --cov=apps` must stay green per the release checklist.
**Frontend:** no test suite exists yet (`yateemac/CLAUDE.md`) — `pnpm lint` and a
clean `pnpm build`/`tsc` are the bar; note specific manual QA steps here since
there's no automated coverage to lean on.

**Dev/prod database parity:** local `pytest` runs against **SQLite**
(`config.settings.dev`); staging and prod run **PostgreSQL**. If this feature uses
anything Postgres-specific — `JSONField` lookups/indexing, full-text search, certain
constraint types — say so here explicitly, since a green local test run won't catch
a Postgres-only failure. Either test against a local Postgres instance for this
feature specifically, or flag it for extra attention during the staging QA pass.

## 13. Alternatives considered

*What else was considered and rejected, and why — saves re-litigating the same
question later. Even one rejected alternative is worth recording if it was tempting.*

## 14. Open questions

*Genuinely unresolved questions blocking implementation — not rhetorical ones. Each
should have an owner or a "resolve by [date/milestone]" if it's actually blocking.*

## 15. Git workflow & branching

*Standard for both repos (`CLAUDE.md` → Git Workflow): branch `feature/<name>` off
`develop` in whichever repo(s) this touches, PR back into `develop`, `CODEOWNERS`
auto-requests reviewers, CI (backend: lint+tests+schema-drift; frontend: lint, no CI
yet — run `pnpm lint`/`pnpm build` locally) must be green, at least one teammate
review, `--no-ff` merge. Never branch off `staging`; it only receives merges.*

- [ ] Backend branch: `feature/<name>` off `yateemac-api`'s `develop`
- [ ] Frontend branch: `feature/<name>` off `yateemac`'s `develop`
- [ ] `CHANGELOG.md` `[Unreleased]` entry added in each affected repo

## 16. Documentation updates required at ship time

*This doc (in `yateemac-docs`) is the discussion record. At ship time, summarize the
**final** decisions into each repo's own lightweight docs — per this repo's own
README's stated workflow:*

- [ ] `yateemac-api/docs/<topic>.md` or `docs/admin/<NN>-<topic>.md` — backend design
      summary (if structural, per the design-doc rule in `yateemac-api/CLAUDE.md`)
- [ ] `yateemac/docs/admin/<NN>-<topic>.md` — frontend admin-console design summary
      (if applicable)
- [ ] `yateemac/src/lib/admin/help.ts` + `Admin.help.sections.<id>` (all 3 locales) —
      if an admin screen shipped or changed
- [ ] Both repos' `CHANGELOG.md` — entry under the release that ships this
- [ ] `schema.yml` regenerated (backend, if the API surface changed)

## 17. Definition of done (pre-staging checklist)

*Mirrors both repos' "audit before staging" expectations — don't merge a release
containing this work until these are true.*

- [ ] Backend: `pytest -n auto --cov=apps` green, `ruff check .` /
      `ruff format --check .` pass, `schema.yml` regenerated and committed.
- [ ] Frontend: `pnpm lint` clean, `tsc` clean, `pnpm build` succeeds.
- [ ] All new strings present in `en.json`, `ar.json`, `fr.json` — no missing/dead
      keys.
- [ ] Shared UI components used consistently (no one-off styling that duplicates an
      existing primitive).
- [ ] Admin help articles + backend/frontend `docs/admin/*` updated if behavior
      changed.
- [ ] `CHANGELOG.md` updated in every affected repo.
- [ ] Migration/backfill steps (if any) added to `docs/release-checklist.md`'s
      pending-data-steps section.
- [ ] Smoke-tested manually (admin console loads + the new/changed flow works
      end-to-end) — no automated frontend test suite to lean on instead.

## 18. Status log

*Short running log of phase changes — keep it terse, this isn't a changelog.*

| Date | Status | Note |
|---|---|---|
