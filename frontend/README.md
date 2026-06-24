# Frontend — Donor Site Rebuild

**Status:** In progress · **Source:** [`yateemac_frontend_mockups.html`](../yateemac_frontend_mockups.html)
(Donorbox-inspired donor-site mockup deck, 24 frames, F0–F23) · **Companion repos:**
`yateemac` (Next.js donor site), `yateemac-api` (Django backend)

This folder holds one design doc per mockup frame. Each doc follows the same shape:

1. **What the mockup shows** — summary of the frame's intent.
2. **Current state** — what already exists in `yateemac`/`yateemac-api` today, with
   file paths. Pulled from a full codebase audit (2026-06-24), not guesses.
2. **Gap** — what's missing to reach the mockup.
3. **Backend design** — model/field/endpoint changes needed in `yateemac-api`
   (or "none — reuses existing X").
4. **Open questions.**

Once a frame's design is final, it gets summarized into `yateemac`'s own
`docs/` and `yateemac-api`'s `docs/` for execution, per the workflow in this
repo's root README.

This 4-section shape was the starting structure for the initial audit pass: light
enough to write 24 of them quickly while surveying the gap. The repo root's
[`TEMPLATE.md`](../TEMPLATE.md) is the fuller shape (data model, API contract,
permissions, i18n, testing, migration/rollout, git workflow, definition-of-done) a
frame should grow into once it moves from "audited" to "ready to implement" —
mature each frame's docs toward that template as it gets picked up for execution,
rather than implementing straight off the lighter 4-section version.

## Cross-cutting findings from the audit (apply to multiple frames)

These showed up repeatedly across frames and are called out once here rather than
re-explained in every doc:

- **Recurring/monthly sponsorship does not exist anywhere** — not in the
  `Donation` model, not in Stripe integration (PaymentIntent only, no
  `stripe.Subscription` calls), not in the frontend cart. This is the single
  biggest gap in the mockup deck (it's the primary CTA on every orphan card) and
  affects F3, F4, F5, F11, F12, F13, F14, F15, F17.
- **Privacy model doesn't match the mockup at all.** `Orphan` has a real `name`
  (no pseudonym), exact `birth_date` (no age band), `city` (mockup wants
  country-only), and a single `avatar` ImageField with no consent/EXIF/theme
  fields. The frontend's `OrphanInitialsAvatar` is a deterministic color-from-ID
  system, not a curated 12-theme assignment, and there's no privacy footer copy,
  age-band display, or takedown mechanism. Affects F1, F2, F4, F5, F23.
- **The 12-theme avatar system is new** — closest existing thing is
  `OrphanInitialsAvatar.tsx`'s 5-slot ID-hash palette; the mockup's curated
  12-theme/pattern system is a redesign, not an extension.
- **Public charities and campaigns directories don't exist** — both are
  admin-only today (`/admin/charities`, and `apps/campaigns` has no public API at
  all, see `yateemac-docs/campaigns/backend-design.md` for that ongoing thread).
  Affects F6, F7.
- **Donor account is ~3 screens today** (dashboard, profile, donations), the
  mockup wants 8+ (my orphans, recurring plan, updates inbox, tax receipts,
  notification prefs, payment methods). Affects F14–F20.
- **`DonationItem`'s exclusivity state machine is solid and reusable** —
  `apps/donations/services/item_claim.py` (AVAILABLE → RESERVED → DONATED) is a
  complete, working implementation per `yateemac-api/docs/exclusive-donation-items.md`.
  Frames that touch per-item funding state (F4, F5, F11) build on this rather than
  redesigning it.

## Index

Each frame is a folder: `README.md` is the short summary, the same-named `.md`
file alongside it is the full design doc. Future iterations on a frame (extra
research, alternative explorations, etc.) add more files into that same folder
rather than growing the single file.

### Foundation
- [F0 — What changes](Foundation/F0-what-changes/)
- [F1 — Profile color themes](Foundation/F1-profile-color-themes/)
- [F2 — Privacy in the UI](Foundation/F2-privacy-in-the-ui/)

### Public
- [F3 — Home](Public/F3-home/)
- [F4 — Orphans list](Public/F4-orphans-list/)
- [F5 — Orphan detail ★](Public/F5-orphan-detail/)
- [F6 — Charities list & detail](Public/F6-charities/)
- [F7 — Campaigns](Public/F7-campaigns/)
- [F8 — How it works](Public/F8-how-it-works/)
- [F9 — Transparency](Public/F9-transparency/)
- [F10 — Safeguarding policy](Public/F10-safeguarding-policy/)

### Cart & checkout
- [F11 — Cart (mixed mode) ★](Cart-and-Checkout/F11-cart-mixed-mode/)
- [F12 — Checkout](Cart-and-Checkout/F12-checkout/)
- [F13 — Success page](Cart-and-Checkout/F13-success-page/)

### Donor account
- [F14 — Dashboard](Donor-Account/F14-dashboard/)
- [F15 — My orphans](Donor-Account/F15-my-orphans/)
- [F16 — My donations](Donor-Account/F16-my-donations/)
- [F17 — Recurring plan ★](Donor-Account/F17-recurring-plan/)
- [F18 — Updates inbox ★](Donor-Account/F18-updates-inbox/)
- [F19 — Tax receipts](Donor-Account/F19-tax-receipts/)
- [F20 — Notification prefs](Donor-Account/F20-notification-prefs/)

### Auth & mobile
- [F21 — Login & signup](Auth-and-Mobile/F21-login-signup/)
- [F22 — Mobile views](Auth-and-Mobile/F22-mobile-views/)
- [F23 — Disbursal email](Auth-and-Mobile/F23-disbursal-email/)

★ = highest-leverage frames per the mockup deck's own annotations (orphan detail,
mixed cart, recurring plan, updates inbox) — prioritize these if sequencing work.
