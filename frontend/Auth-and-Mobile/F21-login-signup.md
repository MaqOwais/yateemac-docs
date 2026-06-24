# F21 — Login, signup, MFA

**Status:** Proposed · **Depends on:** none

## What the mockup shows

Email+password login with a "magic link" passwordless option, and an MFA
challenge screen gated on lifetime-giving threshold (">$1000 lifetime giving").

## Current state

`src/app/[locale]/auth/` already has login, signup, MFA, and password-reset
pages (per the frontend audit), and the backend's MFA system
(`MFAChallenge`, 6-digit code, 15-min expiry per `CLAUDE.md`) is fully built and
already documented in `yateemac-api`'s own docs — this is the most mature area
of the whole mockup set.

## Gap

1. **Magic-link passwordless login** — not confirmed either way in the audit
   (existing auth pages weren't inspected field-by-field); likely absent since
   `CLAUDE.md`'s architecture description only mentions JWT + MFA, no passwordless
   flow. Treat as new unless confirmed otherwise.
2. **MFA gated on lifetime-giving threshold** — today MFA is presumably
   optional/user-initiated (per `mfa_enabled` on `User`); a giving-threshold
   trigger that *forces* MFA onto an account once they cross $1,000 lifetime is
   new policy logic, not present today.

## Backend design

- Magic link: a new short-lived signed token (same `TimestampSigner` pattern
  already designed for campaign preview links in
  `yateemac-docs/campaigns/backend-design.md` §4 — reuse that approach rather
  than inventing a new token mechanism) emailed on request, exchanged for a
  session/JWT on click.
- Giving-threshold MFA: a computed check (sum of `Donation.total_price` for
  `CONFIRMED`+ statuses) at login time — if over threshold and `mfa_enabled` is
  False, either force-enable MFA enrollment or block login until enrolled.
  This is a policy decision with real UX friction implications (a returning
  big donor suddenly forced into MFA setup mid-login) — needs product sign-off,
  not just an engineering threshold check.

## Open questions

1. Is the $1,000 threshold a hard design requirement or illustrative mockup
   copy? Confirm before implementing a forced-MFA policy, given the UX
   friction it introduces.
2. Magic link vs. password — does this replace password login or sit
   alongside it (mockup shows both as options, "or use password" divider) —
   confirmed it's additive, not a replacement, per the mockup's own layout.
