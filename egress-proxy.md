# egress proxy

status: slice 1 building 2026-12-30. design beyond the brief is inference until ratified at point of use.

provenance: [provenance/egress-proxy.provenance.md](provenance/egress-proxy.provenance.md)

language: javascript on bun (casu server module + cli verb). no new python.

## idea

outbound fetches by agents and tools route through one deny-default proxy surface on the casu api host. a fetch is allowed only when an unexpired grant matches it. anything else is refused and lands in a pending queue with its context, where oz decides. grants are created only by oz tapping approve or whitelist in the web interface: there are no seed grants, the cli cannot grant, and a pending request never self-approves by repetition.

## policy store

one json store (atomic write, mode 600), path var `CASU_EGRESS_STORE`, default beside the casu instance data. shape:

- `grants[]` — `{id, pattern, created_at, expires_at, created_by: "oz-web", source_pending_id?, note?}`. pattern grammar: `[scheme://]host-pattern[:port][/path-prefix]`, host-pattern exact (`api.example.com`) or suffix wildcard (`*.example.com`, matches subdomains at any depth, never the bare domain). a bare `*` host is refused at grant time. expiry defaults to forever: `expires_at: null` means the grant never expires — always allowed means forever. the web form defaults to forever everywhere (per-entry approve, batch approve, whitelist) and offers finite windows (1/7/30/90 days) as opt-in. expired finite grants match nothing and are listed as expired until revoked or pruned.
- `pending[]` — `{id, url, host, method, context: {actor, task, reason}, count, first_seen, last_seen, state: pending|approved|denied}`. repeat requests for the same host+method coalesce: count and last_seen advance, context keeps the latest non-empty fields. denied entries stay visible so a re-request after denial is recognisable; a new request against a denied host reopens it as pending with count continuing.
- `audit[]` — append-only decisions: grant created/revoked/expired-pruned, pending approved/denied/reopened, each with timestamp and actor (`oz-web` for taps). capped tail, oldest dropped first, cap named in code.

unknown pattern shapes, unparseable expiry, and wildcard-only hosts fail loud at write time; nothing is silently coerced. missing expiry is forever, not an error.

## proxy surface

`POST /casu/egress/fetch` on api.casuconsulto.click. auth: client bearer token (`CASU_EGRESS_TOKEN`, outside git); unconfigured token = surface closed 401, never open. body `{url, method?, headers?, body?, context?}`.

- hard-denied, never queued: non-http(s) schemes, credentials in url, localhost / private / link-local / metadata addresses and hostnames resolving to them by literal form. these are not oz's to whitelist by tap; they fail 403 `hard-denied` with reason.
- grant match (unexpired): fetch upstream, redirects followed manually hop by hop, every hop re-checked against policy; a redirect to an ungranted host stops, queues that host as pending with context noting the redirect chain, and returns 403 naming the hop. response returns status, headers (hop-by-hop stripped), body base64 with byte cap; oversize fails loud naming the cap.
- no match: enqueue/coalesce pending, return 403 `{error: "egress-denied", pending_id, host, queue_url}`. the caller gets a decision surface to point oz at, not a silent failure.

request headers pass through except host/connection/content-length and the proxy's own authorization. method default GET; body is utf8 or base64 per `body_encoding`.

## web interface

`GET /casu/egress/` — oz's tap surface, mobile-first, lowercase, no-js functional forms, collapsible sections with count badges, lists paginated.

auth: passcode login sharing `CASU_UI_PASSCODE_HASH`, session cookie hmac-signed with `CASU_UI_SECRET` (24h, HttpOnly, SameSite=Strict, Secure on https). unconfigured auth = 503 closed, never a placeholder. per-host passkey is a later slice, named owed.

sections:

- pending queue: each entry shows host, method, url, context (actor/task/reason), count, first/last seen. approve form per entry: pattern prefilled exact host, editable to `*.suffix`, expiry select; deny button. batch: checkboxes + approve-selected (exact-host patterns, chosen expiry) / deny-selected.
- whitelist: manual grant form (pattern + expiry + note).
- grants: active and expired listed separately, revoke per grant, batch revoke selected.
- audit tail: recent decisions, read-only.

every mutation is a form POST from the authenticated session; that tap is the only grant-creating act in the system.

## cli verb

`casu egress status|pending|check <url>|request <url> [--actor A] [--task T] [--reason R] [--fetch]`

- reads the central surface when `CASU_EGRESS_URL` + `CASU_EGRESS_TOKEN` are set, else the local store for status/pending/check.
- `request` registers a pending entry with context without fetching; `--fetch` performs the proxied fetch and prints the decision (allowed body to stdout only on request via `--out`).
- the verb cannot create, approve, or widen grants. revoke is also web-only in slice 1, so the tap surface is the single mutation door.

## registry + deploy

registry property `egress-proxy`, canonical surface api.casuconsulto.click/casu/egress/ (casu server module, one-process bun estate), service channel prod-direct through the driver, token observed live on the egress health route. store and secrets live on the box outside git; rollback is revert + redeploy, store survives.

## limits named

- application-level fetch proxy, not a raw CONNECT forward proxy: clients call the fetch api; transparent proxying for arbitrary binaries is a later slice if wanted.
- dns rebinding beyond literal-address checks is not fully closed in slice 1: hostnames are checked literally, resolution happens in fetch. grant patterns are host-shaped, so a granted public name resolving private is the residual; named, not hidden.
- body cap and timeout are constants in code, labeled inference.

## tailnet checks (2026-12-31)

tailnet peers are a grantable class, not hard-denied: cgnat 100.64/10, `*.ts.net` magicdns names, and fd7a:115c:a1e0::/48. every other private/reserved range stays hard-denied. rationale: checks against tailnet services (delegate capability probes, local-agent) made directly from the vm cost a platform approval card per new host; routed through this proxy — whose host is a tailnet member — the same check is one pending entry and oz's single tap, forever by default. there is no direct fallback on denial, because direct is the card path being replaced; denial returns pending_id + queue url.

- tailnet grants are exact-host only: `*.ts.net` / `*.tailnet.ts.net` wildcards are refused at grant time (whole-tailnet whitelist in one tap).
- pending entries carry `suggested_pattern`; for tailnet urls it scopes scheme+host+port (`http://100.x:47835/`), prefilled in the approve form and used by batch approve. other ports, other peers, other scheme stay denied.
- client route: `egressRoutedFetch` seam — tailnet urls through `POST /casu/egress/fetch`, loopback/public direct, unconfigured egress named in results (`tailnet_route: direct-unconfigured`). delegate list probes use it; `casu egress tailnet-check <url>` is the one-off verb form.
- first grants are oz's tap like all grants: the known delegate peers queue as pending with context; nothing is pre-granted.
