# F20 — Notification preferences

**Status:** Proposed · **Depends on:** F18 (the per-type toggles map directly
to F18's update types)

## What the mockup shows

Email frequency (immediate / daily digest / weekly digest), per-type toggles
(disbursal / orphan milestones / charity broadcasts / campaign updates),
language selector, and a separately-gated marketing-newsletter opt-in (off by
default).

## Current state

**Does not exist.** No notification-preference fields found on `User`
(`apps/accounts/models.py`) per the backend audit. The existing notification
system (`apps/notifications/tasks.py`) sends 7 transactional email types
unconditionally — there's no per-user preference check anywhere in that
pipeline today.

## Gap

Everything: preference storage, digest-frequency scheduling (currently all
notifications appear to send immediately — a digest mode is new scheduling
logic, not just a flag), and gating the existing send tasks on these
preferences.

## Backend design

- **New model: `NotificationPreference`** (one-to-one with `User`):
  `email_frequency` (`IMMEDIATE`/`DAILY`/`WEEKLY`), per-type booleans
  (`notify_disbursal`, `notify_milestones`, `notify_charity_broadcasts`,
  `notify_campaigns` — matching F18's four types 1:1), `language` (already
  likely derivable from existing locale handling — confirm whether this
  duplicates something already on `User` before adding a new field), and
  `marketing_opt_in` (default `False`, kept structurally separate from the
  operational toggles above per the mockup's explicit framing).
- **Digest scheduling**: for `DAILY`/`WEEKLY` frequency, notifications can't
  fire immediately from F18's `DonorNotification` creation — instead, a Celery
  beat task (new) queries unsent `DonorNotification` rows per user on the
  appropriate cadence and sends one consolidated digest email. `IMMEDIATE`
  users keep the current "send on creation" behavior. This means F18's
  notification fan-out and F20's digest delivery are two different concerns
  (in-app feed vs. email delivery) that happen to share the same underlying
  `DonorNotification` rows — don't conflate "marked as read in the inbox" with
  "emailed yet," they need separate tracking (`DonorNotification.read_at` for
  the former, a new `emailed_at` for the latter, or reuse of the existing
  `EmailEvent` concept if it gets un-commented per the backend audit's finding
  that it currently exists but is disabled).

## Open questions

1. The audit found `apps/notifications/models.py`'s `EmailEvent` model is
   **commented out** — confirm whether re-enabling it is in scope here (it would
   be the natural place to track "has this notification been emailed yet" per
   the digest design above) or whether that's separate, pre-existing technical
   debt this frame shouldn't be responsible for resolving.
2. Per-type toggles being off should still allow the in-app F18 inbox to show
   those updates (toggle is about email delivery, not in-app visibility) — confirm
   this interpretation matches intent, since the mockup's copy ("What I want to
   hear about") could be read either way.
