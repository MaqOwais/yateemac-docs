# F10 — Safeguarding policy

**Status:** Proposed · **Depends on:** F2 (this page documents the rules F2
implements — should ship together, or this page ships slightly after so it
doesn't promise rules the product doesn't enforce yet)

## What the mockup shows

A plain-language public policy page: what's never shown, photo-consent rules,
right-to-withdrawal (ties to F2's takedown), aging-out/retirement at 18, a
safeguarding-officer contact for reporting concerns, and a governance statement
(designated safeguarding lead's credentials).

## Current state

- `src/app/[locale]/privacy-policy/page.tsx` exists but per the frontend audit is
  an "empty placeholder" — generic privacy policy, not child-safeguarding
  specific content.
- No standalone safeguarding page exists.
- The actual mechanisms this page describes (consent gating, takedown SLA,
  retirement at 18) are F2's gaps, not yet implemented — this page would
  currently be describing a process the product doesn't yet enforce.

## Gap

This is almost entirely a **static content page** (copy, not data) — low
backend lift. The one piece needing real backend support is the "report a
concern" contact flow, if it's meant to create a tracked record rather than
just being a mailto link.

## Backend design

- If "report a concern" is just `mailto:safeguarding@yateemac.org` — no backend
  work at all.
- If it should be a tracked form (creates an internal ticket/record reviewable
  by the safeguarding lead) — new minimal model, e.g. `SafeguardingReport`
  (reporter contact, orphan ref if applicable, description, status,
  reviewed_by/reviewed_at) — same shape as the existing
  `CharityInvitationToken`-style simple admin-reviewable records already in
  `apps/accounts`.

## Open questions

1. Mailto vs. tracked form for reporting concerns — recommend starting with
   mailto (zero backend work) and upgrading to a tracked model only if volume or
   compliance requirements demand an audit trail.
2. Sequencing with F2: should this page go live describing rules not yet
   enforced (aspirational/roadmap framing) or wait until F2 ships? Recommend
   waiting — a public safeguarding policy that overstates current practice is a
   real reputational/legal risk, not just a documentation nicety.
