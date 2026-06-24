# F23 — Disbursal email

**Status:** Proposed · **Depends on:** F1 (theme color in the email header), F2
(pseudonym/privacy footer copy)

## What the mockup shows

An HTML email with a theme-colored header band (orphan's avatar/initial +
theme gradient), photo grid, a delivery-details audit table (donation ref,
project ref, recipient, charity, amount, date), next-charge reassurance for
sponsors, a privacy-footer line, and unsubscribe/preference links. Framed
around the idea that a donor sponsoring 3 children gets 3 visually distinct
(by theme color) emails over time.

## Current state

`send_delivery_update_email` already exists (`apps/notifications/tasks.py`,
SendGrid template-based per `CLAUDE.md`'s documented email types) — there is a
real disbursal-adjacent email today. It almost certainly doesn't theme its
header by orphan color (F1 doesn't exist yet) or use a pseudonym (F2 doesn't
exist yet) — both are inherited gaps, not new ones specific to this frame.

## Gap

1. Theme the existing SendGrid template's header band with the orphan's
   `color_theme` (F1) — likely a SendGrid dynamic-template variable
   (primary/accent hex codes passed into the template context) rather than
   server-rendered HTML, consistent with how the existing template-based
   emails already pass variables.
2. Use `pseudonym` (F2) instead of `name` in the subject line and body —
   straightforward once F2's field exists; today's template presumably
   interpolates the real name.
3. The next-monthly-charge reassurance block — blocked on F11 (no recurring
   concept to reference).
4. Unsubscribe/preference links pointing at F20's actual preference page —
   blocked on F20 existing.

## Backend design

No new model. This is template/variable changes to the existing
`send_delivery_update_email` task + its SendGrid template, plus passing
additional context variables (`color_theme` hex codes, pseudonym, and — once
F11 exists — next-charge date/amount for sponsors).

## Open questions

1. Confirm the current `send_delivery_update_email` template's exact variable
   contract (what SendGrid template ID, what dynamic data it currently
   receives) before planning the new variables — not independently audited
   here, this doc only confirms the task/email exists, not its template
   internals.
