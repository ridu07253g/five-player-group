# 5 SQUAD — status

## v2 (current) — persistent session
- Login happens once (`/api/start`, or automatically on first `/group`).
- Session lives in a background event loop with keepalive + reader pump.
- Login result cached to `/tmp/ff-squad-login.json` (0600, TTL 900s), so a dropped
  socket reconnects without a full login.
- `/group`, `/api/group`, `/api/invite` all use the shared session; concurrent
  invites are serialized on it.
- New routes: `/api/start`, `/api/status`, `/api/reset`; the landing page has a
  Bot session card. `?fresh=1` forces a new login, `?fast=1` trims invite waits.
- Extra speed: version config + Play Store app version are cached in memory for
  fresh logins.
- Tested locally with a stubbed login engine and fake socket (reuse, reconnect,
  fallback, concurrency, batch, endpoints). Real Garena login/invite was not run
  from the sandbox.

## v1 — initial Vercel port
- Routes: `/`, `/group?uid=`, `/api/group`, `/api/invite`.
- Logged in fresh on every request (slow).
