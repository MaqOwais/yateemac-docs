# F17 — Recurring plan ★ (retention-critical)

**Status:** Proposed · **Depends on:** F11 (this is F11's model's management
surface)

Doesn't exist today; pure management UI over F11's `Sponsorship` model. New
endpoints for change-amount, pause (1mo/3mo/indefinite, via Stripe's
`pause_collection` to preserve billing history), resume, and cancel. Biggest
open question: does the mockup's "your orphan stays reserved while paused"
copy imply a real enforced exclusivity lock, or is it just reassurance text —
this changes the data model if real.

See [F17-recurring-plan.md](F17-recurring-plan.md) for the full doc.
