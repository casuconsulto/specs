# go — casuconsulto.click link minifier

status: live. canonical flipped by oz 2026-12-28; preview stays a separate instance.
provenance: `spec-provenance/go-provenance.md`.

a url shortener for oz: long links become
`go.casuconsulto.click/<code>`, created and managed by oz (and
tacitus, scoped), resolved by anyone holding the link. never an
open redirector — creation is the whole trust boundary.

## host and tier

- property label: `go`. canonical host
  `go.casuconsulto.click/<code>` — live, service instance on
  ec2 :8154, own db/passkeys/agent token/secret.
- preview host `go.preview.casuconsulto.click` — separate
  instance on ec2 :8153, own db/passkeys/agent token/secret.
  preview was a deliberate opt-in at birth (public-facing
  redirect surface), named here and in the registry.
- rejected hosts: apex codes (the hub catch-all owns the apex
  path space), `s.` / `l.` (one char, no estate precedent,
  illegible as a verb), `minify.` (long enough to defeat the
  purpose). `go` reads as the verb the link performs.
- real links live on canonical only. preview proof uses
  `example.com` targets only, and preview data is disposable
  — nothing created on preview migrates to canonical.

## codes: generated id + custom slug

every link has both forms available; either resolves:

- generated id: 8 chars, base62, alphabet `0-9A-Za-z` (the
  la.playa pattern), crypto-random, collision = retry. ids are
  case-sensitive.
- custom slug: optional alias chosen at creation, lowercase
  `[a-z0-9][a-z0-9-]{1,63}`. slugs are stored and matched
  lowercase only.
- one shared namespace. a slug never collides with an existing
  id or slug; a generated id never collides with an existing
  slug. a slug may not equal the lowercased form of any existing
  id, so the two forms can never be confused for each other
  case-insensitively.
- id and slug are two names for one link: shared target,
  disable, expiry, and click state. disabling or expiring the
  link disables both names at once.
- codes are never reused. disabled, expired, and deleted links
  keep tombstone rows so a code, once issued, never points at a
  second target.

## who can do what

- creation and management: oz only. resolve is public.
- oz by hand: per-host passkey (rp = the serving host —
  `go.preview.casuconsulto.click` on preview,
  `go.casuconsulto.click` after the flip; re-enroll once per
  surface) + passcode bootstrap/fallback, estate auth shape
  (kb/auth), enrollment from an authenticated session only.
- tacitus: an agent token scoped create + list-redacted —
  create a link (redacted response), list redacted rows
  (codes, both urls, state incl. tombstone, clicks, expiry;
  never a target, not even its host; search matches code/slug
  only, never targets). no inspect, edit, disable, or delete.
  redaction is enforced server-side by a view type with no
  target field; clients drop url/target again defensively. the token is self-minted (not oz-supplied, so no
  vault round-trip), written to `~/.config/go/agent-token`
  mode 600 for canonical (`agent-token-preview` for preview,
  distinct values, never shared across instances), wired to
  the service through the registry `env_files` mechanism
  (mode-600 env file on the box, constant-time compare,
  elicit precedent), revocable by rotation.
- no public creation, no anonymous api, no exceptions in v1.

## target validation

- `http` and `https` only. no other scheme, ever.
- refused: embedded credentials (`user:pass@`), `localhost`,
  private/loopback/link-local ip literals, and self-loops —
  targets on `go.casuconsulto.click` or
  `go.preview.casuconsulto.click`.
- length cap on the target (8192 chars), enforced server-side.
- reserved slugs refused: `api`, `login`, `logout`, `healthz`,
  `admin`, `manage`, `links`, `static`, `assets`,
  `robots.txt`, `favicon.ico`, and anything matching a route
  the service itself serves.
- the service never fetches the target — no preview, no unfurl,
  no health-checking of destinations. validation is syntactic;
  a stored link is inert until a browser follows it.

## redirect semantics

- the target is stored byte-exact as submitted, and the `302`
  `Location` header carries it back byte-exact — query string
  and fragment preserved exactly, no normalization, no
  re-encoding, no parameter stripping. this is load-bearing:
  real targets carry payload in the fragment, and a minifier
  that mangles the fragment breaks the link it exists to carry.
- `302`, never `301`: links stay revocable and retargetable,
  and browsers must not cache past a disable.
- response headers: `Referrer-Policy: no-referrer`,
  `X-Robots-Tag: noindex`, no cookies on resolve.
- unknown code: `404`. disabled or expired: `410`. neither
  leaks whether a code ever existed beyond that distinction,
  and neither renders the target.
- clicks: count + last-clicked timestamp per link, shared
  across id and slug. no raw ip logging, no user-agent log, no
  per-click rows.

## routes

- `GET /<code>` — resolve (id or slug), `302` as above.
  resolve lives on the go host only.
- `GET /` — landing when logged out, the manage ui when
  logged in. no public listing of links anywhere.
- `POST /api/links` — `{url, slug?, expires_at?}` → `201` link
  view with both `id_url` and `slug_url`. session (full view)
  or agent token (redacted view, no target read back).
- `GET /api/links` — session full rows; agent token redacted
  rows only. `GET`/`PATCH`/`DELETE /api/links/<code>` —
  inspect, retarget, disable/enable, expire, delete: session
  only; the agent token is refused here.
- `GET /healthz` — minimal unauthenticated ok.
- api surface (oz 2026-12-28): the same management handlers
  under the estate api prefix — `api.casuconsulto.click/go/…`
  canonical, `/go-preview/…` preview, caddy handle with no
  prefix strip (tasks/budget precedent), instance serves only
  its own prefix (`GO_API_PREFIX`). `POST /go/links`,
  `GET /go/links`, `GET`/`PATCH`/`DELETE /go/links/<code>`,
  `GET /go/healthz`, `GET /go/api/auth`; auth per route
  identical to the go-host twins, agent token create +
  list-redacted by route on this surface too. returned link urls always point
  at the go host (`GO_PUBLIC_BASE`), never the api host. no
  resolve on the api host — never an open redirector there.
  `casu go create|list` rides this surface with the agent
  token; `CASU_GO_URL` points at it.

## backend

- go, `modernc.org/sqlite` (pure go, no cgo), one sqlite db,
  typed tables, wal.
- socket-activated, idle-exit after 600s — laziness default:
  no always-on process for a redirector that serves bursts.
- schema: `links(id, slug, target, created_at, expires_at,
  disabled_at, deleted_at, creator, click_count,
  last_clicked_at)`, `agent_tokens(name, hash, scope,
  created_at, revoked_at)`, plus the estate auth tables for
  passkey/passcode. tombstones are rows with `deleted_at` set
  and target purged; the code stays reserved.
- rate limits on create (session and token) and on resolve
  misses, so code-guessing is slow and loud in aggregate
  counters — without storing who guessed.

## ui

- mobile-first, sensible desktop; units get panes/tabs
  (links / create / settings), no scroll-through-chunks, no
  expanding-card stack as the primary surface.
- lowercase typography, theme/palette/font selector per hub
  convention, og/embed identity declared at scaffold.
- each link row shows both codes with copy buttons, target,
  click count, last clicked, expiry/disable state. create form
  takes target + optional slug + optional expiry, and shows
  both resulting urls.
- no mockup wording, no over-explaining copy, dead features
  wired or removed.

## estate wiring

- registry entry + driver manifest + og identity at promotion;
  preview named as opt-in in the registry from the start.
- static fallback: landing page + a stamped snapshot of the
  link table (codes and targets), same renderer, generated,
  verified, not deployed. it is the disaster copy of where
  every code points, not a second serving path. snapshot
  refresh against prod data needs a private/redacted route
  first — regenerating into `static/` in git would publish
  targets.
- surfaces (oz 2026-12-28, artifact-service ruling,
  delegate-fetch reference): `casu go create|list|doctor`
  verb + casu-mcp `go` module (`go_create`, `go_list`,
  `go_doctor`, real descriptions/schemas, full grant only —
  minting public redirects is send-as-oz adjacent, not
  operator tier) as adapters over the one api core, never a
  second implementation. connector client + exact-name
  allowlist in custom.casu-mcp. disable/delete deliberately
  not verbs/tools: oz-session only. born-visible casu stub +
  infra viewer entry from birth; debt named, not stranded.

## slices

1. service core: db, id/slug namespace rules, validation,
   byte-exact `302`, disable/expiry/tombstones, agent token,
   tests. preview host.
2. ui: passkey + passcode, manage panes, create form, theme
   selector. preview proof end-to-end with `example.com`
   targets only.
3. estate wiring: registry preview opt-in, driver manifest,
   static fallback generation, casu stub module + infra viewer
   entry.
4. promotion: done 2026-12-28 on oz's call — canonical dns,
   service instance, first real link created after the flip.
   oz passkey enrollment on the canonical rp still owed.

## tests

- namespace: id/slug collision both directions, slug equal to
  a lowercased id refused, reserved slugs refused, codes never
  reused after disable/delete.
- validation: scheme allowlist, credentials, localhost/private
  literals, self-loop hosts, length cap.
- redirect: byte-exact `Location` including query + fragment
  payload, `302` not `301`, headers present, `404`/`410`
  shapes, click count + last-clicked update, no ip stored.
- auth: agent token creates + lists redacted and nothing
  else (target never serialized to it on create or list,
  search q matches code/slug only, inspect/edit/delete
  refused), passcode fallback, unauthenticated refused.
- lifecycle: expiry and disable kill both names at once.
