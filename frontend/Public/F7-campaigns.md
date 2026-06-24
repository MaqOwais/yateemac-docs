# F7 — Campaigns (public)

**Status:** Proposed · **Depends on, and largely superseded by:**
`yateemac-docs/campaigns/` (an existing, more detailed design thread already in
progress for this exact feature)

## What the mockup shows

A public campaigns grid (themed cover band, title, progress bar, donor count,
beneficiary count, days-left, "Donate to campaign" CTA).

## Current state

Identical situation to what `yateemac-docs/campaigns/backend-design.md` and
`donor-frontend-design.md` already cover in depth: `Campaign`/`CampaignUpdate`
models exist, `urls.py` is stubbed, no `CampaignDonation` model, no public API,
broken serializers. See those docs rather than re-deriving here.

## Gap / Backend design

No new analysis needed — **this frame is the same feature** as the in-progress
campaigns design thread. The one difference worth flagging: that thread's
`donor-frontend-design.md` scoped the donate panel as **one-time only** (a
deliberate v1 decision, recorded there). This mockup's campaigns card doesn't
show a monthly option either, so the two designs agree — no conflict.

## Open questions

None beyond what's already tracked in `yateemac-docs/campaigns/`. Treat that
thread as authoritative for this frame; this doc exists only to cross-reference
it from the frontend-mockup index so F7 isn't mistaken for a second, separate
piece of work.
