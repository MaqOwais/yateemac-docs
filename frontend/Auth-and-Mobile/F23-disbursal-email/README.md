# F23 — Disbursal email

**Status:** Proposed · **Depends on:** F1 (theme color), F2 (pseudonym/privacy
copy)

`send_delivery_update_email` already exists and is template-based via
SendGrid — a real disbursal email exists today. The gaps (theme-colored header,
pseudonym instead of real name, next-charge reassurance for sponsors,
preference-page links) are all inherited from F1, F2, F11, and F20
respectively rather than new to this frame; mostly new template variables, no
new model.

See [F23-disbursal-email.md](F23-disbursal-email.md) for the full doc.
