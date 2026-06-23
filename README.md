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
