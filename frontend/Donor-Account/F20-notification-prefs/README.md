# F20 — Notification preferences

**Status:** Proposed · **Depends on:** F18 (per-type toggles map 1:1 to F18's
update types)

No preference storage exists; today's 7 transactional emails send
unconditionally. Needs a new `NotificationPreference` model (frequency +
per-type toggles + separately-gated marketing opt-in) and, for digest modes, a
Celery beat task — a real scheduling change, not just a stored flag. Worth
re-enabling the currently-commented-out `EmailEvent` model as the natural place
to track "has this been emailed yet" for digests.

See [F20-notification-prefs.md](F20-notification-prefs.md) for the full doc.
