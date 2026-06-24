# F15 — My orphans

**Status:** Proposed · **Depends on:** F11 (sponsorship model)

## What the mockup shows

A grid of every orphan the donor has a relationship with, each card tagged
"Monthly sponsor" or "One-off donor", showing relationship start date and total
given, plus an empty-slot "support another orphan" CTA card.

## Current state

**Does not exist** — not in the audit's list of current account subpages
(dashboard, profile, donations only). This is new from scratch.

## Gap

Everything — new page, new aggregation endpoint.

## Backend design

- New endpoint `GET /api/account/orphans/` — for the authenticated user,
  return distinct orphans reachable via (a) an active/past `Sponsorship` (F11)
  and (b) any `Donation` whose allocated `DonationItem`s belong to that orphan
  (existing `DonationItemAllocation` already links `Donation` → `DonationItem`
  → `Orphan`, so the one-off relationship is derivable from existing data with
  no new model — only the monthly relationship is new, via F11).
- Per-orphan response needs: relationship type (monthly/one-off — derive: has
  an active `Sponsorship` for this orphan → monthly; else → one-off), since-date
  (`Sponsorship.started_at` or earliest `Donation.created_at` for that orphan),
  total given (sum of `Donation.total_price` across all donations touching that
  orphan, plus completed `Sponsorship` invoice totals).

## Open questions

1. If a donor both sponsors monthly AND has past one-off donations to the same
   orphan, the mockup shows one card with one relationship type — confirm the
   monthly relationship "wins" for display purposes (likely yes, it's the
   more committed relationship) rather than showing both.
