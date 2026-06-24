# F13 — Success page

**Status:** Proposed · **Depends on:** F11

## What the mockup shows

Confirmation with a per-line "what was funded" breakdown (monthly sponsorships
marked "started today", one-off items marked "this period only"), a "next
monthly charge" reassurance banner with a manage-plan link, and a 3-step
"what happens next" timeline.

## Current state

`src/app/[locale]/donation/success/page.tsx` exists, clears the cart, shows a
checkmark, links to account/donations and orphans. It's a one-off-only success
page today — no per-line breakdown distinguishing monthly vs. one-off (because
that distinction doesn't exist yet), no next-charge banner.

## Gap

Once F11's `Sponsorship`/dual-checkout model exists, this page needs to render
both checkout results together (the one-off `Donation` and the newly-created
`Sponsorship`) as one combined confirmation, even though they came from two
separate Stripe sessions. That's a frontend orchestration problem (fetch both
results after redirect, likely via two reference/session IDs in the success URL)
more than a new backend endpoint.

## Backend design

No new model. The success page needs to fetch:
- The `Donation` by reference (existing).
- The new `Sponsorship` by its ID/reference (needs a reference scheme — mirror
  `Donation.reference`'s `DON-{year}-{seq}` pattern, e.g. `SPN-{year}-{seq}`,
  for consistency and so support/admin can refer to it the same way).

## Open questions

1. If a checkout had both a one-off and a monthly component (two Stripe
   sessions per F11), how does the success redirect carry both references
   back to this page? Likely both session success URLs point to the same
   success page with different query params, requiring the frontend to
   reconcile "did both legs complete" before showing a unified confirmation —
   work out the redirect choreography as part of F11/F12's implementation, not
   here.
