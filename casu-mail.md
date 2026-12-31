# casu mail

javascript/bun. slice 1.

## shape

casu owns a mail store/index fed by ses inbound -> s3, read/search
through scoped api + cli + mcp, send through ses behind a draft gate.

- ingest: ses receipt rule delivers raw mime to s3 bucket
  (`CASU_MAIL_S3_BUCKET`, prefix `CASU_MAIL_S3_PREFIX`); `casu mail
  ingest` / `POST /casu/mail/ingest` lists new keys (sigv4, no aws
  cli), parses mime (headers, text/plain, base64/quoted-printable),
  indexes into store, dedupes by s3 key + message-id. raw stays in s3;
  store holds parsed fields + snippet. unconfigured bucket = named
  unconfigured, never silent empty.
- store: json, atomic write, `CASU_MAIL_STORE` or
  `~/.cache/casu/mail.json`. messages, drafts, audit.
- api (casu server, `/casu/mail/*`): `GET health`, `GET status`,
  `GET messages?limit&offset`, `GET messages/<id>`,
  `GET search?q=`, `POST drafts`, `POST send`, `POST ingest`.
- scoped auth, separate bearer per scope, closed when unconfigured:
  `CASU_MAIL_TOKEN_READ` (list/read/search/status),
  `CASU_MAIL_TOKEN_DRAFT` (draft create), `CASU_MAIL_TOKEN_SEND`
  (send), `CASU_MAIL_TOKEN_INGEST` (ingest). wrong scope = 403 named,
  no token = 401.
- draft gate: send accepts only `{draft_id, confirm: true}`. no
  direct-send endpoint. draft records to/subject/body/created_by.
- verified-recipient gate: ses is sandbox (production denied
  2026-12-31, kb/auth); send refuses recipients outside
  `CASU_MAIL_VERIFIED_RECIPIENTS` (comma list) before calling ses.
  empty allowlist = send closed, named.
- send: sesv2 `SendEmail` sigv4 (`AWS_ACCESS_KEY_ID`,
  `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `SES_FROM` /
  `CASU_MAIL_FROM`). sent message indexed direction=out, audit entry
  with ses message id. provider errors named, draft stays unsent.
- cli: `casu mail list|read <id>|search <q>|status|ingest|draft
  --to --subject --body|send --to --subject --body --confirm`.
  remote via `CASU_MAIL_URL` + scoped tokens; local store fallback
  for read paths, local ses send when env present. `send` without
  `--confirm` creates the draft and stops at the gate.
- mcp: casu-mcp `mail` module (python, ecosystem-forced: casu-mcp is
  python/fastmcp), thin proxy holding scoped tokens server-side:
  mail_list/read/search/status/draft, mail_send(draft_id,
  confirm_send) refuses without confirm. endpoint
  mcp.casuconsulto.click/mail.

## limits slice 1

- inbound mx + ses receipt rule + bucket provisioning are oz/aws
  console acts; ingest is built and tested against fixtures + sigv4
  request shape, live ingest proof waits on bucket.
- html-only mail: text extracted crudely, attachments indexed by
  name only, bodies not stored.
- no threading/labels/rules; search is substring over
  from/to/subject/body.
