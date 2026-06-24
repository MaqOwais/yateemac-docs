# F14 — Dashboard

**Status:** Proposed · **Depends on:** F11 (sponsorship model), F18 (updates feed)

## What the mockup shows

Landing page after login: welcome strip with a CTA, 4 quick stats (orphans
supported / monthly recurring + next charge date / updates this week /
tax-deductible total this year), a next-charge reassurance banner, and a "top
updates this week" feed of 3 items.

## Current state

`src/app/[locale]/account/page.tsx` exists today — per the audit it "shows
account stats and menu" but the specific stats shown weren't itemized; given no
recurring/updates-feed backend exists yet, it's safe to assume today's version
doesn't have the monthly-recurring stat or the updates feed, since neither's
data source exists. Read the current page directly before implementing to
confirm what subset already works.

## Gap

- Monthly-recurring stat + next-charge banner — blocked on F11.
- Updates-this-week feed — blocked on F18's updates-inbox aggregation existing
  (this page just needs the 3 most recent, F18 is the full inbox).
- Tax-deductible total — blocked on F19 (needs the same aggregate F19 computes
  for receipts, just summed rather than itemized).

## Backend design

No new model — this page is a thin aggregation view over: `Sponsorship` (F11),
the updates feed (F18), and the tax-receipt aggregate (F19). Likely a single
new endpoint `GET /api/account/dashboard/` that composes these three existing
(once built) data sources into one response, rather than the frontend making
4 separate calls — matches the existing pattern of purpose-built aggregate
endpoints elsewhere (`AdminDashboardKpisView` does the same thing for the admin
console).

## Open questions

1. Should this be a dedicated aggregate endpoint or 3–4 parallel calls to the
   underlying resources (sponsorships, updates, receipts)? Recommend the
   aggregate endpoint — fewer round trips on a page that's the post-login
   landing spot, where perceived load time matters most.
