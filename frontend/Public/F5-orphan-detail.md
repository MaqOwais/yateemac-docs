# F5 — Orphan detail ★ (highest-leverage)

**Status:** Proposed · **Depends on:** F1, F2, F17 (monthly tab needs recurring
to exist) · **Backend:** biggest lift in the Public group

## What the mockup shows

Theme-colored hero band, funding progress card with countdown, a two-tab donate
panel ("Choose specific needs" one-off vs. "Sponsor monthly" recurring), a
per-item needs list with granular states (unfunded / partially funded with a
"$20 to fully fund" nudge / fully funded → CTA softens to "Next month"), an
"add all remaining to cart" summary callout, a recent-updates/milestones strip,
and a sticky bottom cart bar.

## Current state

- Page exists: `src/app/[locale]/orphans/[id]/page.tsx`. Per-item funding state
  and the sticky bottom cart bar (on `?intent=donate`) both already work —
  this page is closer to the mockup than most.
- **Missing the "Sponsor monthly" tab entirely** — only the one-off donate flow
  exists. This is the single biggest functional gap on this page, and it's a
  cart/checkout-level gap (F11, F17), not just a UI tab to add.
- **Missing the recent-updates/milestones section** — no component for this
  found. Backend has `apps/donations`'s delivery-update concept somewhere in the
  notification pipeline (`send_delivery_update_email` exists per the audit) but
  whether there's a donor-facing "milestones" feed distinct from raw delivery
  events wasn't confirmed — likely needs new aggregation either way.
- Per-item funding granularity ("$40 of $60 funded · add $20 to fully fund") —
  exists today using `DonationItem.price` + the exclusive-items status machine;
  this is the frame where that backend work already pays off without further
  changes.

## Gap

1. Monthly sponsorship tab — blocked on F17's recurring model existing at all.
2. Milestones/updates feed for a single orphan — new aggregation endpoint,
   likely `GET /api/orphans/{ref}/updates/` pulling from whatever delivery-update
   records already exist plus any new "milestone" record type (promotions,
   achievements — these read as charity-authored notes, closer to
   `CampaignUpdate`'s shape than to a `Donation` status change).
3. "Add all remaining to cart" — frontend cart logic, no backend gap (it's just
   summing currently-unfunded items already returned by the existing needs list).

## Backend design

- **Milestones — reuse, don't duplicate.** `apps/projects/models.py` already has
  `DeliveryUpdate` (project FK, optional `donation`/`allocation` FK, `stage`,
  `published_at`, translatable `description`, images via `DeliveryUpdateImage`,
  proof-of-delivery sign-off fields) and `Project.orphans` is a
  `ManyToManyField` to `Orphan`. This is real delivery-event data already
  authored by charity staff (`/admin/project-updates`) — not a milestone-specific
  model, but the right shape to read from. The "recent milestones" strip on this
  page should be a **new public read endpoint**
  (`GET /api/orphans/{ref}/updates/`) that joins through
  `Project.orphans → DeliveryUpdate` for that orphan, filtered to
  `published_at__isnull=False` and probably `proof_status=APPROVED`-equivalent —
  no new write model needed, no admin UI duplication.
- One gap: `DeliveryUpdate` is about delivery stage/proof, not really "Alex was
  promoted to Year 5" type milestones — that's charity-narrative content the
  current model doesn't obviously carry beyond the free-text `description`.
  Confirm with product whether delivery-update descriptions are expected to
  double as donor-facing milestone copy, or whether a distinct lightweight
  milestone type is still needed alongside this reuse.
- **Monthly tab:** no new backend work specific to this page — it consumes
  whatever F17 designs (a recurring sponsorship resource), this page just needs
  to render its existence/price.

## Open questions

1. Per above — is `DeliveryUpdate.description` sufficient donor-facing milestone
   copy, or does charity staff need a separate "milestone note" field/type?
2. Should the public updates endpoint require `notify_donor=True` (the field
   already exists on `DeliveryUpdate` to gate donor notification) as the same
   gate for public visibility, or are those two concerns (notify vs. display)
   meant to be independent?
