# casu paste — pastebin service + tcpbot paste providers

status: seq complete 2026-12-28, building as estate module.
provenance: `spec-provenance/casu-paste-provenance.md`.

a pastebin under casuconsulto.click that tcpbot (and tacitus, and oz
by hand) posts long output to instead of dpaste, plus a provider
layer in tcpbot so the paste destination is a dispatch table, not a
hardcoded chain: casu first, dpaste and ix.io as fallbacks.

## verified current state (2026-12-28)

- tcpbot paste path is one method: `Util::PasteMaker#paste` in
  `classes/Util.rb` (tcpbot-merge @ 3a1fc1c). dpaste.org
  `POST /api/` with `content`, `title`, `expiry_days=7`, then
  ix.io over plain http (`f:1`). title is also prepended into the
  body. no timeouts set, no url host validation, returns url or
  nil, failures only `puts`. note the parameter mismatch:
  `title`/`expiry_days` are dpaste.com api v2 fields; dpaste.org
  documents `content`, `lexer`, `expires`, `format`, `filename`
  (docs.dpaste.org/api, checked 2026-12-28). the 7-day expiry
  tcpbot thinks it requests is not in dpaste.org's documented
  parameter set — its documented default is 30 days. the adapter
  rewrite fixes this to `expires=604800`.
- callers of `paste(...)`: `PluginBase#reply_or_paste` (the
  overflow path every plugin inherits), Ollama (long ai answers,
  thinking traces, token ledgers, quotas), Artism (2), CodeView,
  Regices, URLThief, Unixfun (2). ai.models long listings ride
  `reply_or_paste`.
- two stray paste mechanisms beside it: `plugins/Pastebin.rb`
  (`:paste <plugname>`) shells out to a `pastebin` cli instead of
  using PasteMaker, and `Util` builds a `Pastebinrb` client with a
  hardcoded api key in source that nothing calls. gems `pastebin`
  and `pastebinrb` are both in the Gemfile. docs claim a
  dpaste → ix.io → sprunge.us chain; sprunge is not in the code
  and sprunge.us answered 404 on 2026-12-28. docs and code
  disagree; code wins.
- no paste property exists: deploy-budget registry (96 projects)
  has no paste/minifier entry, casu kb has no paste topic, and
  `paste.casuconsulto.click` does not serve (curl 000).
- up-service is live (`up.casuconsulto.click/health` 200) and its
  `/txt/<id>` modality stores text/json up to 5mb under 16-hex
  ids, cache 1y, nosniff, public sidecar json at `/<id>.json`,
  uploads gated by short-lived hmac tokens minted by the bouncer
  api. it is a file store: no title, language, expiry, delete,
  burn, rendering, or session auth.

## reuse vs sibling: sibling

paste is its own service, not an up modality. the shapes fight:
up urls are immutable and cached for a year, paste needs expiry,
disable, and burn to actually revoke; up ids are content-store
handles with a public metadata sidecar, paste metadata (title,
creator, view count) stays private; up creation auth is a
bouncer-minted upload token, paste needs a session for oz and
scoped api tokens for tcpbot/tacitus. bolting lifecycle onto up
would compromise both. reuse the patterns instead: clean urls,
nosniff, inline disposition with a real filename on raw/download,
caps enforced server-side, lazy tenant on the shared host.

## the service

host: `paste.casuconsulto.click` (oz, 2026-12-28). dev tier first, promotion is oz's call, per
estate convention. bun/javascript backend (oz, 2026-12-28:
a go daemon isn't required for a simple text service, no real
gain over bun here; language named per his rule — go/javascript
primary, nothing new in python without stated justification.
the casu verb is javascript like the rest of casu, the mcp
module lives in existing casu-mcp), lazy-module tenant,
sqlite wal (bun:sqlite),
registry + driver manifest + og identity at promotion, static
fallback page.

### ids and slugs

shared convention with the minifier, separate namespace and
service:

- every paste gets an 8-char base62 id, crypto-random. not
  la.playa's deterministic hash: a track id is public, paste
  content is not, and a content-derived id is guessable by
  anyone holding the content. collision = regenerate.
- optional custom slug alias, same namespace, both resolve, id
  is canonical. slug: lowercase `[a-z0-9][a-z0-9-]{2,63}`,
  reserved words refused (`raw`, `api`, `login`, `healthz`,
  `robots.txt`, …). a slug never shadows an id and vice versa.
- ids and slugs are never reused after delete/disable; tombstone
  rows keep the namespace honest.

### who can do what

- creation is oz/tacitus-only for now. the service is defined
  as an api surface first (oz, 2026-12-28): public expansion is
  a possible later move, and when/if it happens it is a thin
  layer over the api service — public auth, rate limits, abuse
  handling, and takedown live in that layer, never as surgery
  on the core. so the core keeps creation behind scoped tokens
  with per-token rate limits and disable/delete from day one;
  a public layer is then just another token issuer with
  stricter policy, not a rewrite.
- oz by hand: per-host passkey (rp = `paste.casuconsulto.click`)
  + passcode fallback, estate auth shape, enrollment from
  session only.
- machines: scoped api tokens, hashed at rest, named, revocable,
  optional expiry, issued through casu vault conventions.
  tcpbot's token is create-only — no list, read-back, or delete.
  tacitus's token can create and manage. a leaked tcpbot token
  can spam pastes (rate-limited, disable-able) and nothing else.
- read is public by link: unguessable id is the capability, same
  as dpaste today. no listing, no search, no index page of
  pastes for anyone but the logged-in owner.

### routes

- `GET /` — create form when logged in, login when not. nothing
  else public lives here.
- `POST /api/` — the native create endpoint, speaking the
  dpaste dialect (see below). session or bearer token.
- `GET /<id-or-slug>` — rendered view: title, language, created
  and expiry, line numbers, copy button, raw link. content
  escaped always; highlighting client-side from a self-hosted
  bundle, no cdn, no external fonts. csp locked down,
  `x-robots-tag: noindex`, `referrer-policy: no-referrer`, og
  tags carry no title or content (a paste link pasted into a
  chat must not unfurl its contents).
- `GET /<id-or-slug>/raw` — `text/plain; charset=utf-8`,
  nosniff, inline disposition with filename from slug/title.
- `GET /api/pastes` + `PATCH`/`DELETE /api/pastes/<id>` —
  owner manage: list, retitle, disable, delete. disable serves
  410 and keeps the tombstone; delete purges the body.
- `GET /healthz` — minimal unauthenticated ok.

### api language: dpaste dialect, native

there is no pastebin standard — no rfc, no shared schema — but
there are de facto dialects with real client ecosystems. casu
paste does not invent a new one: its native api language is the
dpaste dialect, the one tcpbot already speaks, extended with
optional fields. a client written for dpaste works against casu
by host swap plus an auth header; a client written for casu
degrades gracefully against dpaste by dropping the extensions.

`POST /api/`, form-encoded (multipart accepted too, so
`curl -F 'content=<-'` works):

- `content` (required) — utf-8 text.
- `lexer` — highlighting key; `syntax` accepted as its alias
  (dpaste.com v2 spelling), `filename` infers lexer when neither
  is set. unknown lexer degrades to plain text.
- `expires` — `onetime` | `never` | seconds from the allowed
  set (3600, 86400, 604800, 2592000, 7776000). `expiry_days`
  accepted as alias (v2 spelling). invalid value → 400 listing
  valid values, dpaste-style.
- `format` — response shape: `url` (plain url + newline, the
  default here; dpaste.org defaults to a quoted url, a deviation
  named on purpose — plain is what shell pipelines want),
  `json` (`{id, url, raw_url, slug, lexer, title, expires_at,
  warnings[]}`), `default` (quoted url, dpaste-compatible).
- casu extensions, all optional, ignored-or-absent elsewhere:
  `title`, `slug`, `burn=1` (same as `expires=onetime`, kept
  separate so a burn paste can also carry an expiry ceiling).

errors are plain text with a meaningful message and a 4xx,
dpaste-style; `format=json` gets `{"error": "..."}` instead.
auth is bearer token or session on every dialect — speaking the
language never means speaking its openness.

secondary dialects, thin shims over the same core, same auth:

- hastebin: `POST /documents` raw text body → `{"key": "<id>"}`;
  `GET /documents/<id>` → `{"data", "key"}`; `GET /raw/<id>`
  plain text (alias of `/<id>/raw`). no title/expiry in the
  shape; defaults apply. editor plugins already speak this.
- ix: `POST /` multipart `f:1` → plain-text url; `read:1=1`
  maps to burn. root `GET /` stays the ui; only `POST /` is the
  shim.

manage operations (list, retitle, disable, delete) have no
dialect to borrow — no pastebin api standardizes them — so they
stay small json rest under `/api/pastes`, owner-only. creation
and reading, the parts other software touches, speak dpaste.

deliberately not spoken: pastebin.com's `api_post.php`
(`api_dev_key`/`api_paste_code`/`api_paste_expire_date` form
soup — biggest client base, worst shape; a shim is possible
later if a client we care about needs it, mapping private→
unlisted only) and PrivateBin (end-to-end encrypted, key in the
url fragment — a different product, not a dialect; borrow only
its expiry vocabulary and delete-token idea if ever needed).

### lifecycle and limits

- expiry options: 1h, 1d, 7d, 30d, 90d, never. default 90d for
  hand-made pastes; tcpbot asks for 7d explicitly (oz,
  2026-12-28). expired = body purged, 410.
- burn-after-read: first read by anyone other than the creator
  session/token serves, then purges. raw counts as a read.
  creator preview does not burn. in v1 (oz, 2026-12-28),
  plain — no click-through interstitial guard against link
  preview crawlers; revisit if a burn paste ever dies to one.
- caps: content 2mb, title 200 chars, language from a fixed
  allowlist (unknown language degrades to plain text, never an
  error). rate limits per token and per ip on create; no raw ip
  stored — view count + last-viewed only, like the minifier's
  click count.
- secret scanning on create: known shapes (private key blocks,
  aws/github-style tokens, bearer headers) produce a warning —
  in the ui before save, in `warnings[]` for api callers, and a
  flag in the manage list. never blocks, never logs content.
  tcpbot cannot act on a warning mid-channel; the flag is how
  oz finds it later.

### storage

one sqlite db, wal: `pastes(id, slug, title, language, body,
created_at, expires_at, burn, disabled_at, deleted_at,
creator, view_count, last_viewed_at, secret_flag)`,
`api_tokens(name, hash, scopes, created_at, expires_at,
revoked_at)`. body in the db is fine at a 2mb cap; no fts, no
search surface to feed.

## tcpbot provider layer

core sees one interface; provider shapes stay in adapters.
dispatch table, open set, unknown provider name fails loud in
config validation, never silently falls through.

- new `classes/PasteProviders.rb`: registry populated by
  declaration — `casu`, `dpaste`, `ix` at launch. each adapter:
  `create(content, title:, language:, expiry_days:) ->
  Result(url, provider)` or raises `PasteError` with a reason.
  timeouts on every adapter (5s), https only (ix.io moves off
  plain http; verify its https endpoint at build time), returned
  url validated against the provider's host allowlist and
  stripped of whitespace/crlf before it can reach irc.
- `PasteMaker#paste` keeps its signature so no caller changes;
  it walks the configured order, first success wins, and returns
  url + provider. `reply_or_paste` and direct callers label
  honestly: fallback-served links say so — `for the rest, pls
  refer to: <url> (via dpaste)` — casu-served links stay bare.
  (open: label always vs fallback-only; fallback-only
  recommended, the url host already names casu.) every attempt
  logged with provider and outcome, no content.
- config: order + default from tcpbot config
  (`paste_providers = casu,dpaste,ix`), casu token from env,
  never source. title stops being prepended into the body for
  providers that take a title field; body-prepend stays only
  where the provider has nowhere else to put it (ix).
- language mapping lives in adapters (ruby → casu `ruby`,
  dpaste lexer name, ix ignores).
- retire the strays in the same slice: `Pastebin.rb` `:paste`
  goes through the provider layer with language ruby instead of
  shelling out; the unused `Pastebinrb` client and its hardcoded
  key come out of `Util`, both paste gems leave the Gemfile, and
  that key gets revoked/rotated — it is in git history, removal
  alone does not unpublish it. docs' sprunge claim corrected to
  match code.
- candidate extra providers, evaluated not assumed: paste.rs
  answered 200 on 2026-12-28 and takes raw posts; 0x0.st is a
  file host with size-based retention, not a pastebin, and
  answered 500 to a head request. neither ships in v1; adding
  one later is one adapter + one config word, which is the
  point of the table.

## surfaces

paste produces an artifact, so it gets the full surfaces
treatment (oz, 2026-12-28, same concept as delegate-fetch):
every way of triggering it is an adapter over the one api
core, never a second implementation.

- the service api itself at `paste.casuconsulto.click`
  (dpaste dialect native, above), plus
  `api.casuconsulto.click/paste/...` json routing over the
  same handlers, following the minifier's `api.../go` pattern.
- `casu paste` verb: `create` (file or stdin, `--title`,
  `--lexer`, `--slug`, `--expires`, `--burn`), `list`,
  `disable`, `delete`, `doctor` (host reachable, token valid,
  expiry/burn counts, secret-flagged pastes named). talks to
  the api with tacitus's scoped token; no direct db access.
- casu-mcp module `paste`: tools with real descriptions and
  input schemas — `paste_create`, `paste_list`,
  `paste_disable`, `paste_delete` — so a conversation, mine
  or a foreign agent's, can trigger it programmatically.
  scoped like the other modules: create is the write, manage
  tools gated to the operator tier, content never echoed back
  in tool results beyond the url and metadata.

## slices

1. service core: db, ids/slugs, create/read/raw, expiry, burn,
   disable/delete, token auth, tests. dev tier.
2. ui: create form, rendered view, manage list, passkey +
   passcode, mobile-first, lowercase, no mockup wording.
3. tcpbot provider layer with casu adapter, shipped with order
   still `dpaste,ix` until paste is promoted — no live behavior
   change rides along unproven.
4. surfaces: `casu paste` verb + casu-mcp `paste` module over
   the api, doctor checks wired.
5. promotion (oz's call): dns, registry, driver manifest, og,
   token issued to tcpbot, order flips to `casu,dpaste,ix`,
   live proof = a long tcpbot reply landing on paste.

## open decisions for oz

1. fallback labeling: fallback-only (recommended) vs always.
2. syntax highlighting in v1, or plain + line numbers first.

## tests

service: id/slug collision and reserved words, expiry purge,
compat dialect round-trips (dpaste/hastebin/ix shapes, auth
still enforced on each),
burn semantics (creator vs stranger, raw counts), disable 410,
token scopes (create-only cannot list/delete), caps, raw
headers, secret-scan warnings, auth refusals. tcpbot: fake
adapters for fallthrough order, labeling, url host validation,
timeout, config validation failing loud on unknown provider.


## module shape (oz, 2026-12-28)

paste is born as a module in the one-process bun estate
(one-process-bun-estate.md): modules/paste/manifest.js declares
hosts/paths, operations, isolation in-process, env/secret
needs; handler (req, ctx), own sqlite via ctx, token auth
unchanged. paste.casuconsulto.click routing, per-host passkey
rp, and tcpbot create-only token all stand as specced. if the
estate build lags, the same module runs standalone under bun
with a thin host shim — module first either way, no separate
service shape to fold in later.

fallback labeling (oz, 2026-12-28): label only when a fallback
provider served the paste — `(via dpaste)` / `(via ix)` suffix;
casu-served links bare. provider is obvious from the url anyway.

syntax highlighting (oz, 2026-12-28): in v1. no users yet, no
hurry — self-hosted bundle, no cdn, language allowlist, unknown
lexer falls back plain. seq complete 2026-12-28: host, expiry,
public-deferred, burn, fallback labeling, highlighting settled.
