# F18 — Updates inbox ★ (engagement driver)

**Status:** Proposed · **Depends on:** F5's milestone-feed design (same data,
different scope)

Doesn't exist as a unified inbox. The four update types are scattered across
different levels of readiness: disbursal/milestones can reuse `apps/projects`'s
existing `DeliveryUpdate`, campaign updates already exist
(`CampaignUpdate`), but "charity news" has no model at all — genuinely new.
Needs a new `DonorNotification` read-tracking model (generic FK to whichever
underlying update, not a content duplicate) plus a new `CharityBroadcast`
model for the missing type.

See [F18-updates-inbox.md](F18-updates-inbox.md) for the full doc.
