# F21 — Login, signup, MFA

**Status:** Proposed · **Depends on:** none

The most mature area of the whole mockup set — login/signup/MFA/password-reset
already exist and the backend's MFA system is fully built. Two additions:
magic-link passwordless login (reuse the same signed-token pattern already
designed for campaign preview links) and a giving-threshold-triggered forced
MFA (real UX-friction policy decision needing product sign-off, not just an
engineering threshold check).

See [F21-login-signup.md](F21-login-signup.md) for the full doc.
