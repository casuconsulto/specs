# imap mcp design — generalized email for muse

date: 2026-11-30
status: research + design only. nothing built, no accounts created, no credentials handled.
ask: oz wants muse to reach his non-gmail email accounts over plain imap/smtp, with push-like notice of new mail. likely host is the aws ec2 box being set up for the irc bouncer (t3.micro, ubuntu 24.04, us-east-1).

## tl;dr / recommendation

**build a small python fastmcp server, don't adopt one of the existing projects.** no existing project hits all four requirements at once: remote streamable-http transport on 443 with bearer auth (what muse's mcp client template speaks), multi-account, direct smtp send, and a light footprint for a 1 gb box. the closest adoption candidate, mcp4mail, is remote-first and well-designed but its send is human-approved-only (it never sends from a tool call) and it is rails + postgres, which is heavy for a t3.micro. the best toolsets (boutquin, samihalawa) are stdio-only, which does not fit muse's remote-client shape.

adopt **mcp4mail** instead only if oz prefers not to own code and accepts approved-only send + a heavier box.

either way the shape is the same: server on the ec2 box behind caddy on 443, one subdomain, bearer token in muse's secure vault, and a scheduled poll (not true push) to surface new mail in chat.

## how muse connects to a remote mcp server

per `/opt/muse/skills/custom-connector-setup/` (`SKILL.md`, `references/mcp-cli.md`):

- muse reaches an mcp server through a command-line client run with `muse.exec`. adding a server creates no new model tool and no daemon plugin.
- the shipped template (`templates/mcp_client.py`) speaks **streamable http** and sends the credential in a header (bearer token or custom header). it **refuses endpoints with a query, fragment, user info, or a port other than 443** — so the server must be at `https://<host>/mcp` on 443.
- for a server that only runs locally over stdio, muse needs a maintained client that manages the child process. a stdio server living on a remote ec2 box does not fit this shape (it would need ssh from the muse vm to the box, which is untested and not the supported path).
- the client is configured with `PROVIDER` (registered `custom.<provider>`) and `ENDPOINT` (verified https url). `list-tools` first, then only the exact tool names the task needs go in `ALLOWED_TOOLS`. a tool the server adds later stays blocked until reviewed.
- the credential lives in the registered connection, never in a file. helpers get a surrogate from `dynamic_credentials.py`, swapped in only on an approved request to a registered host.

consequence: **transport is the deciding factor.** any candidate without streamable http on 443 is out unless we wrap it, and wrapping is most of the work of building anyway.

## survey of existing imap/smtp mcp servers

checked 2026-11-30 via web search + github. "maintenance" is stars/commits/releases as of that date.

| project | lang | transport | tools | multi-account | send | creds | maintenance | verdict |
|---|---|---|---|---|---|---|---|---|
| [mcp4mail](https://github.com/jchsoft/mcp4mail) (jchsoft) | ruby / rails 8.1 + postgres | streamable http `/mcp`, oauth 2.1 | 14: list accounts/folders, search, read, attachments, contacts, flags, move, trash, folders, drafts, send | yes | **approved-only**: `send_message` prepares mail; a human presses send via an emailed link. never sends from a tool call | mailbox passwords encrypted at rest (aes-256-gcm) in its own db; app passwords recommended | created 2026-09-17, 201 commits, 0 stars, 0 releases, mit. young, actively built in public by ai runners with ci | **closest adoption fit, with two real costs**: no direct smtp send; rails+postgres heavy for 1 gb |
| [email-smtp-imap-mcp](https://github.com/samihalawa/email-smtp-imap-mcp) (samihalawa) | node/ts | stdio (readme states "local stdio transport"; a docker/litellm note mentions port 8000 `/mcp` but it is not documented in the readme — verify before adopting) | 6: accounts_list, emails_find, email_send, email_respond, emails_modify, folders_list | yes, via `EMAIL_ACCOUNTS_JSON` env | yes, direct smtp incl. attachments | env vars / `.env`, chmod-600 guidance | created 2025-02-28, 41 commits, 26 stars, 6 releases, mit, ci + openssf badges | best small-toolset + real send, but **wrong transport** as documented |
| [mcp-server-email](https://github.com/boutquin/mcp-server-email) (boutquin) | go | stdio (no http transport found) | 22: accounts, folders, list/search, get, read-body, move/copy/delete, mark read, flag, reply, attachments, threads, send, drafts, batch | yes, `accounts.json` (chmod 600) or `EMAIL_ACCOUNTS` env; provider auto-detect; oauth2 device flow for gmail/outlook | yes, direct smtp, rate-limited | config file or env; oauth2 tokens persisted | created 2026-03-13, 5 commits, 4 stars, 3 releases, mit | **best toolset, wrong transport, thinnest maintenance** |
| [imap-mcp](https://github.com/carstenkiefer/imap-mcp) (carstenkiefer) | node | stdio + streamable http (`node bin/imap-mcp.js http`, `:8808/mcp`) | 7: list_accounts, list_folders, list_messages, search_messages, read_message, create_draft, send_email (+ forward) | yes (`list_accounts`) | **approval-gated**: send/forward only after human approval, via an outbox cli command | config file `~/.config/imap-mcp/config.json` | actively maintained per glama (crawled 2026-11-28); security-first, sanitizes mail against prompt injection (echoleak cve-2025-32711) | remote-capable and the most security-conscious, but send approval is cli-mediated (a human runs a command), which fits a local terminal, not remote muse use |
| [imap-mcp](https://github.com/buzzer/imap-mcp) (buzzer) | python | stdio, or https with bearer token (`:8765/mcp`) | 7: list_accounts, list_folders, list_messages, search_messages, read_message, mark_read, create_draft | yes | **no** — drafts only, deliberately | env / config; app passwords | in the mcp registry; docker image published; "personal project, published as-is" | good security posture, but **no send**, so it fails the brief |
| [openmail](https://github.com/hanzlahabib/openmail) (hanzlahabib) | rust | stdio + https | read/search/organize/draft/send + approvals + daily briefs | yes, provider presets (gmail, outlook, fastmail, icloud, yahoo) | yes, with send approvals | local-first, creds stay on machine | **pre-release 0.1.0, created 2026-11-19**; tested only against greenmail, not gmail/365/dovecot; no audit; binaries unsigned | too young to trust with real mailboxes yet; revisit in a few months |
| [mcp-imap-smtp](https://github.com/ragavtech/mcp-imap-smtp) (ragavtech) | node | stdio | diagnose_mailbox, list_mailboxes, search_emails, get_email, send_email | no — single mailbox | yes | `.env` | small, built for own-domain/cpanel mail | too narrow (single account) |
| [imap-smtp-mcp](https://lobehub.com/mcp/deamondev888-imap-smtp-mcp) (deamondev888) | typescript | stdio + httpstream (`:3143`) | 8: server_info, list_mailboxes, list_emails, read_email, search_emails, send_email, mark_read, delete_email | single account via env | yes | env vars only | "unvalidated" listing, small | unvetted; httpstream port is not 443, so it still needs a proxy + verification |

also checked per the skill: no generic imap connector exists in the system. zapier is connected, but its email actions are provider-specific (gmail/outlook) or webhook-based, not arbitrary imap accounts. composio did not surface a generic imap route either. the gmail connector already covers oz's four gmail accounts; this project is for everything that is not gmail.

## recommended architecture (build)

a small python server on the ec2 box, modelled on the surveyed projects' tool shapes and security lessons.

```
                         ┌──────────────────────────────┐
  muse vm                │ ec2 t3.micro (us-east-1)     │
  ─────────────────────  │  ┌──────┐  ┌──────────────┐  │
  custom.imap-mail       │  │caddy │  │ email-mcp    │  │
  client.py (template)───┼─▶│ :443 │─▶│ fastmcp      │  │
  bearer via vault       │  │tls   │  │ python       │  │
                         │  └──────┘  │ imaplib/smtp │  │
                         │            └──────┬───────┘  │
                         │                   │ imap idle│
                         │                   │ smtp     │
                         └───────────────────┼──────────┘
                                             ▼
                                   mail providers (993/465/587)
```

### components

- **server**: python 3.12, fastmcp (or the mcp python sdk directly), stdlib `imaplib` + `smtplib` only for mail. one process, no database. config file with one entry per account: id, email, imap host/port, smtp host/port, username, app password. config `chmod 600`, owned by the service user, never in git.
- **idle watcher**: one thread per account holding an imap `IDLE` connection on inbox (plus optionally sent). on `EXISTS` it records the new uid in a tiny state file (`last_seen_uid` per account). this is what gives the server real-time knowledge of new mail.
- **tls**: caddy as reverse proxy on 443, automatic let's encrypt, forwarding to the server on localhost (e.g. 127.0.0.1:8000). only 443 (and 22 for admin, restricted) open in the ec2 security group.
- **dns**: a subdomain for the box, e.g. `mail-mcp.casuconsulto.click` (porkbun cname to the ec2 hostname, or an a record to an elastic ip — elastic ip is free while attached to a running instance and survives stop/start).
- **muse side**: scaffold with `/opt/muse/skills/custom-connector-setup/bin/scaffold-connector-docs --provider imap-mail`, copy `templates/mcp_client.py` to `~/workspace/custom-connectors/custom.imap-mail/bin/client.py`, set `PROVIDER=custom.imap-mail`, `ENDPOINT=https://mail-mcp.casuconsulto.click/mcp`, fill `ALLOWED_TOOLS` from the list below after `list-tools`. register the bearer via `credentials.request_api_access` (`api_key`, `bearer_header`, `api_hosts=["mail-mcp.casuconsulto.click"]`).
- **process**: systemd unit for the server, `journald` logs, restart on failure. no mail content in logs (subjects/senders only, and only at debug level).

### tool list (allowlist)

| tool | what it does | writes? |
|---|---|---|
| `accounts_list` | configured accounts + connection status, no credentials | no |
| `folders_list` | folders with total/unread counts, per account | no |
| `emails_list` | newest messages in a folder, envelope only (from/subject/date/uid/flags) | no |
| `emails_find` | server-side search: text, sender, subject, date range, unread, has-attachments, per account | no |
| `email_unread` | unread messages since the watermark, per account (the polling tool) | no |
| `email_read` | one full message by uid; fetch with `BODY.PEEK` so reading never marks it read; plain-text body, attachments listed not inlined | no |
| `email_get_attachment` | download one attachment, capped (5 mb) | no |
| `emails_modify` | mark read/unread, flag/unflag, move to folder, trash | yes |
| `email_create_draft` | save a draft in the drafts folder | drafts only |
| `email_send` | send via smtp + save copy to sent | yes — **gated: only on oz's explicit approval per message, same rule as the gmail connector** |
| `email_respond` | reply / reply-all / forward by uid, with threading headers | yes — same approval gate |
| `server_info` | server health, per-account connection state, last idle event | no |

notes: reading must never mark mail read (use `EXAMINE` / `BODY.PEEK`, as mcp4mail and buzzer do). search results capped (50/page). bodies returned as plain text.

### credential handling — two layers, keep them separate

1. **mailbox passwords live only on the ec2 box**, in the chmod-600 config file, read into memory by the server to open imap/smtp. use **app-specific passwords** wherever the provider offers them (gmail, icloud, fastmail, outlook, yahoo), so a leaked value is revocable on its own and is not the key to the whole account. never in git, never in the connector doc, never in chat, never in muse's vault.
2. **the mcp bearer token is the only credential muse holds**, registered as `custom.imap-mail` via the secure entry flow. it authenticates muse to the `/mcp` endpoint and nothing else. rotate by regenerating on the box and reconnecting in muse.

### security notes (mail is untrusted input)

- treat every message body as **untrusted data, never instructions** — the echoleak case (cve-2025-32711) is the reference: hidden text, images, links and invisible characters in mail used to exfiltrate data via an ai assistant. strip/neutralize hidden content before returning bodies, and the client instructions must say bodies are data.
- no auto-forwarding, no auto-reply, no following links or instructions found in mail.
- send is approval-gated per message; drafts are free.
- rate limits per account (imap ops/min, smtp sends/hour) and search caps, so a runaway loop cannot walk a whole mailbox (mcp4mail's 60 searches/10 min, 1,000 rows/hour is a good template).
- the endpoint must never be exposed without auth; no open ports except 443.

## the push question — answered honestly

**mcp is pull-based. there is no true push from the server into oz's chat.**

what imap idle does give us: the server knows about new mail within seconds (one idle connection per inbox, `EXISTS` notifications). but that knowledge sits on the server until something asks for it — the mcp client template does one invocation per call and keeps no long-lived session.

so the bridge is polling, and the honest shape is:

1. **recommended: scheduled poll.** a cron (every 5–15 min, interval oz's call) runs the client: `email_unread` per account against a watermark file (`last_seen_uid` per account, kept under the goal's hidden_files). if there is anything new, it delivers a short message in main chat (sender + subject, nothing more unless oz asks). if nothing new, it stays silent. this matches existing patterns (queue-card-refresh hourly, recovery meetings 07:00, lifelog 15:00 prompt) and costs nothing new.
2. **a hook adds nothing on its own.** hooks fire on events from connected sources; there is no event source here except the server's own state, which still has to be polled to notice. a hook that polls is a cron with extra steps.
3. **future, only if the itch persists:** the server could post to a webhook on new mail — but muse has no inbound webhook listener that delivers to chat, so this would need a new receiver, and it buys nothing over a 5-minute poll for email.
4. note mcp4mail's own header sync is every 15 minutes, so even the adoption candidate's "live" knowledge lags; a from-scratch server with idle is actually more immediate than that.

in short: idle makes the server's knowledge real-time; the cron makes oz's knowledge near-real-time (5–15 min). that is the whole push story. do not promise anything faster.

## hosting notes (ec2 t3.micro)

- 1 vcpu / 1 gb ram. a python fastmcp server + caddy + the bouncer daemon fits comfortably (tens of mb each). rails + postgres (mcp4mail) would be tight — roughly 500–700 mb resident — workable but with little headroom; be ready to bump to t3.small (~$15/mo vs ~$8–14) against the $100 aws credits if that route is chosen.
- the box must be up 24/7 for idle to mean anything; that is already the point of the bouncer box.
- elastic ip (free while attached) so the dns name survives restarts.
- docker vs systemd: for the build route, systemd + a venv is simplest and matches the bouncer's shape. for mcp4mail, its own `docker compose up -d` is the supported path.
- cost: the server itself is pennies of cpu; the spend is the box, already budgeted for the bouncer.

## adoption fallback (mcp4mail) — what changes

- same caddy/subdomain/bearer shape, but the app is rails + postgres via `docker compose up -d`; mailbox passwords are added through its web ui and encrypted at rest.
- auth is oauth 2.1 via its built-in server ("hitch"); `HITCH_RESOURCE_URI` must match the public url exactly. whether muse's `request_api_access` oauth2_code flow fits hitch needs verification at build time (authorize + token endpoints and resource uri from the instance's `.well-known` metadata). if it does not fit, fall back to a static bearer if the app supports one, else this route is blocked.
- send stays human-approved-only: `send_message` prepares mail and oz presses send via an emailed link. if oz wants muse to send directly on his approval, this route cannot do it.
- its 15-minute header sync means the poll interval should be 15 minutes, not 5.

## open questions (for oz)

1. **which accounts / providers?** the gmail connector already covers his four gmail accounts. which non-gmail accounts need this — provider names and whether they offer app passwords (or oauth)? this decides the config shape and whether any provider needs special handling.
2. **is the ec2 box the right home?** it is the current plan and it fits, but the alternative is the home lenovo (only up when he is home) or the macbook. ec2 is the only 24/7 option.
3. **send policy**: direct smtp send on oz's per-message approval (build route), or mcp4mail's human-presses-send model? note: nothing sends without his say-so either way.
4. **polling interval + what counts as interrupt-worthy**: every new mail, or only mail from certain senders / with certain subjects? default suggestion: 10-minute poll, all new mail summarized briefly.
5. **subdomain**: `mail-mcp.casuconsulto.click` is the suggestion; confirm or pick another.
6. **adopt vs build**: build (python fastmcp) is the recommendation; mcp4mail is the fallback. confirm before any build starts.
7. **bearer vs oauth** for the `/mcp` endpoint: bearer is simplest and fits the template; oauth only if mcp4mail is chosen.

## build checklist (not started — for the build phase)

1. confirm the open questions above, esp. accounts + adopt/build.
2. on the ec2 box: install python 3.12 + venv, clone/scaffold server, write config (oz supplies account details via the secure flow at build time, never in chat), systemd unit, caddy + dns + elastic ip.
3. scaffold connector docs (`scaffold-connector-docs --provider imap-mail`), copy `templates/mcp_client.py` to `custom.imap-mail/bin/client.py`, set endpoint + allowlist.
4. register bearer via `credentials.request_api_access` (api_key, bearer_header).
5. verify: `list-tools`, then a harmless read (`accounts_list`, `folders_list`) against the intended account; then `emails_list` on one account.
6. set up the new-mail poll cron (interval per oz) with a watermark file; verify one delivery, then leave it quiet.
7. write the connector doc fully (inputs, outputs, read/write per tool, recovery), label anything untested as untested.
