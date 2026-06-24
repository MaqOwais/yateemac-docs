# yateemac-docs

Design docs, discussions, and contemplation **before** a feature is built — the
working space for figuring things out, separate from `yateemac` (frontend) and
`yateemac-api` (backend), which carry the finalized, execution-ready documentation
once a design here is settled.

## How this repo is used

1. A new feature/structural change gets a folder here (e.g. `campaigns/`) with one
   doc per concern (backend design, admin frontend design, donor-facing design,
   etc.). Docs are iterated on freely — amended, restructured, argued with — without
   touching the actual product repos.
2. Once a design is final, it's **summarized and articulated** into the respective
   repo's own `docs/` folder (`yateemac-api/docs/...`, `yateemac/docs/admin/...`) as
   the lightweight, implementation-facing version those repos' `CLAUDE.md`
   conventions expect. Implementation then proceeds against that summary.
3. The full discussion stays here as the historical record of *why*, even after the
   summary ships.

## Current contents

- `campaigns/` — Donorbox-style campaign fundraising feature (backend, admin
  console, and donor-facing frontend designs). Status: in progress, not yet
  finalized.
- `frontend/` — Full donor-site rebuild, 24 frames (F0–F23) derived from the
  `yateemac_frontend_mockups.html` deck: profile color themes, child-privacy
  model, recurring monthly sponsorship, mixed cart/checkout, an 8-screen donor
  account, public charities/campaigns directories, transparency/safeguarding
  pages, mobile views, and disbursal email. Each doc audits current
  `yateemac`/`yateemac-api` state against the mockup and proposes the backend
  model/endpoint changes needed. See `frontend/README.md` for the index and the
  cross-cutting findings (recurring sponsorship and the privacy model are the
  two biggest gaps, touching most other frames). Status: in progress, not yet
  finalized.
