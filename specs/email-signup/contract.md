# email + password signup — endpoint contract for the frontend step

spec: `specs/community-design.md` §3.8 (branch `spec-email-signup`,
commit `68c7875` in `~/workspace/gigglebitch-api/`, local only).
backend: `gigglebitch` repo, `main` — **BLOCKED, not yet built**:
the fresh clone `~/workspace/email-signup` tripped an execution-risk
check and no git/test/deploy commands may run inside it until oz
gives an explicit go-ahead. the implementation is drafted in full
in this folder (`mailer.py` + `edits.md`); apply after the go-ahead.

## the flow

1. user submits handle + email + password → `POST /auth/register`.
   no session comes back. show "check your email".
2. user clicks the link in the mail. the link is a **frontend** link:
   `https://glitch.casuconsulto.click/?verify=<token>`
   (host from `GIGGLE_AUTH_FRONTEND_URL`, same base as the OAuth
   redirect). the frontend reads `?verify=` and POSTs it to
   `POST /auth/verify`. the API serves no redirect of its own, so
   the token never lands in the API's access logs as a query string.
3. `POST /auth/verify` returns the session — the user is now logged
   in, same as after a passkey/OAuth login.
4. later sign-ins use `POST /auth/login/email`.

## endpoints (all JSON, errors are `{"detail": ..., "errors": [...]}`)

### `POST /auth/register` — `{handle, email, password}`

- handle: passkey rules, 3–32 chars `[a-z0-9_]`. email: lowercased,
  must look like an address. password: at least 8 characters.
- success (200): `{"account": {"id", "handle", "created_at",
  "verified": false}, "email": "<lowercased>", "verified": false}`.
  **no `session_token`** — an unverified account holds no usable session.
- `409` taken handle; `409` taken email (the error names the
  resend/login path). `400` bad handle/email/password.
- `503` when no SMTP config is present: "email verification is not
  configured yet". **creates nothing** — the handle stays free.

### `POST /auth/verify` — `{token}`

- success (200): `{"account": {"id", "handle", "created_at",
  "verified": true}, "session_token": "<token>"}` — same shape as
  the other logins. store the session token as a Bearer token.
- `400` unknown, expired (~24h), or already-used token.

### `POST /auth/login/email` — `{email, password}`

- success (200): `{"account": {...}, "session_token": "<token>"}`.
- `401` wrong email or password — the response never says which,
  or whether the email exists.
- `403` right password, unverified account: "email not verified",
  pointing at resend.

### `POST /auth/verify/resend` — `{email}`

- always (200) `{"ok": true}` when the mailer is configured — even
  for an address with no account, even for an already-verified
  account. it never reveals whether the email exists. a fresh token
  is issued and pending ones are invalidated, but only when the
  address belongs to an unverified account; otherwise nothing is sent.
- `503` when no SMTP config is present (same for every address, so
  still nothing leaks).

## what the frontend needs to know

- `GET /auth/me` reports `verified` on the account, plus `email`
  (the address, or null). passkey/OAuth accounts are `verified: true`
  by construction.
- an unverified account cannot hold a session at all, so there is no
  "logged in but unverified" state to render — except the brief
  window the frontend itself creates between register and verify,
  which needs no session.
- the mailer transport is still oz's open call (Gmail SMTP vs
  Resend, Dec 7, 2026). until he picks, the live API has no SMTP
  config and register 503s — that is the expected live behaviour,
  not a bug. the code speaks plain SMTP either way; the choice
  lands as `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` /
  `SMTP_FROM` env vars, not a code change.
- linking an email credential onto an existing passkey/OAuth account
  is NOT built (registration creates a new account). follow-up, not
  this step.
