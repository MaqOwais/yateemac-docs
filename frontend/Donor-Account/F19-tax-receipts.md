# F19 — Tax receipts

**Status:** Proposed · **Depends on:** F11 (Gift Aid declaration), F12 (Gift
Aid toggle origin)

## What the mockup shows

A UK Gift-Aid summary banner, year selector, an annual-statement card (total
given / donation count / Gift Aid total + PDF download), and a per-donation
receipts table with individual PDF links.

## Current state

**Does not exist.** No tax/Gift Aid infrastructure anywhere in `apps/accounts`
per the backend audit (no `tax_receipt_preference`, no `gift_aid_*` fields, no
PDF generation found).

## Gap

Everything: annual aggregation, per-donation receipt PDFs, and the Gift Aid
declaration's actual reclaim-total computation.

## Backend design

- **Annual aggregate**: `GET /api/account/receipts/{year}/` — sums
  `Donation.total_price` for `CONFIRMED`+ statuses in the user's donations for
  that year, plus the Gift Aid reclaim total (25% of UK-taxpayer-declared
  donations, per F12's `GiftAidDeclaration` model) — straightforward query, no
  new model beyond what F12 already introduces.
- **PDF generation**: per-donation and annual-statement PDFs need a generation
  mechanism — likely a Celery task (the codebase already uses Celery for
  async email/notification work) rendering a PDF template (WeasyPrint or
  similar; no PDF library currently in `requirements/base.txt` per the backend
  audit — this is a new dependency) and storing it (S3 in prod, same as
  avatar/cover-image storage) rather than generating on-demand per request.
- **Receipt immutability**: once a donation's receipt PDF is generated, it
  should not silently change if the donation record is later edited (tax
  documents need to be stable) — generate once at confirmation time, store the
  file reference on `Donation` (new field, e.g. `receipt_pdf`), regenerate only
  via an explicit admin action if ever needed.

## Open questions

1. New dependency (PDF library) — confirm this is acceptable before designing
   further; if PDF generation is meant to be deferred to a future phase, this
   page could ship first with on-screen receipts only (no PDF download) as a
   smaller first cut.
2. Does Gift Aid eligibility need country-of-residence verification beyond a
   self-declaration checkbox? (Real Gift Aid compliance in the UK has specific
   requirements — confirm whether this is being built to actual HMRC compliance
   standards or as a simplified approximation, same open question F12 raised.)
