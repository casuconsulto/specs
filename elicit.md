# elicit — structured elicitation from oz over arbitrary data

provenance: `spec-provenance/elicit-provenance.md`.

status: built (dev), 2026-12-22. ratification sessions, api, ui, and mcp interface built; prod promotion authorized 2026-12-22 but blocked (see prod promotion). sections marked proposed are unratified discussion, not build scope; their mechanics are unratified inference until a spec amendment / oz go.

provenance: [provenance/elicit.provenance.md](provenance/elicit.provenance.md)

built 2026-12-22 under the former name **ratify**; renamed **elicit**
the same night. ratification is one session type, not the system.
elicit is structured elicitation — agents pose small answerable
questions over arbitrary data, oz taps, answers return as labeled data.

replaces the recurring one-off surfaces (markus a/b judge, ratify.html,
groups.html, hn calibration, corrections) that each reinvented verdict
capture, broke in the ios file viewer when js-rendered (static-first
lesson, same night), and ended in export-json-by-hand. (ratify.html /
groups.html above are predecessor surfaces, historical names, not this
system.)

## shape

an agent creates a **session** of items over the api. oz opens the session
in the ui, taps verdicts; every response saves live to sqlite on the box.
oz says "done" in chat; the agent GETs results. no files change hands.

session types so far: **ratification** (a decision is waiting on oz's
answers; the session carries a decision_rule) is the built one.
sampling-from-pool sessions are proposed, not built — see
"proposed: pool + sampler sessions" below, labeled unratified.

## data model

- session: id (slug), title, purpose, created_by, decision_rule
  (free text, e.g. "8+/12 one side = flip signal"), status
  open|done|closed, created_at, updated_at.
- item: id, session_id, position, kind, payload (json, general data).
  kinds: pairwise {prompt, a, b, a_label?, b_label?},
  verdict {prompt, subject?, options[] default right/wrong/other},
  choice {prompt, options[]}, rating {prompt, min, max},
  note {prompt}, image-verdict {prompt, image_url, options[]},
  tuple {prompt, type, members: [{label?, ...type fields}]}
  (custom presentation as a declarative kind, not arbitrary code:
  generalized x-tuple of one data type; a future type is a new member
  renderer not a new kind; labels default a/b/c/… by position, no other
  labeling; answer is subset selection — which members match the
  prompt — so a 2-member tuple reads a, b, neither (empty), both
  (all), and neither/both are valid perception data even when the
  sealed truth is one of each; freeform note per item).
  payload is opaque beyond the fields the renderer reads; unknown fields
  round-trip. sealed data (a/b mappings, model names) never enters the
  service — it stays with the creating agent.
- response: item_id (unique — re-answering replaces), value (json:
  {choice} | {rating} | {note} combos), note, created_at, updated_at.
  tuple value: {selected: [labels]} (empty = neither, distinct from
  unanswered). audio tuples may opt in to listen telemetry with
  payload track_listen: true (absent/false = nothing tracked or
  submitted; listened time is shown in the player ui, never
  invisible): value adds listen:{<label>:{played_s,plays,max_pos_s}}
  — played seconds are actual playback (seeking cannot inflate
  them), totals survive re-answering and page reloads, server
  clamps/merges. totals flush on pause/ended, periodically while
  playing, and page hide as listen-only saves that preserve
  selection/note and never count as answered before an answer.
  audio members may carry peaks (normalized
  amplitudes): waveform fills along progress with playhead,
  furthest-listened tick, and time readout, tap seeks, plain player
  without peaks.
  partial saves are the norm; progress = answered/total.

## tuple member types

grouping is free (x-tuple, subset selection); member type is the only
design surface. built types, presentation, sealed concern per type:

- text {text}: plain/markdown-length-aware; long text head + expand.
  sealed: author/model.
- image {src, alt?}: zoom/lightbox. sealed: source/family.
- audio {src, peaks?}: waveform-with-progress when peaks, plain player
  otherwise. sealed: artist/model.
- record {record: object}: structured key/value rows, nested values
  expand; the generic floor every corpus can emit. sealed: any field,
  by provider allowlist before creation.
- code {code|diff, lang?, path?}: pre block; diff lines marked +/- in
  text, never color alone. sealed: author, which side is the refactor.

named debt, not built: pattern-grid (midi/tracker grid + play; sealed:
generator), theme/palette/font (live specimen; sealed: name),
video/gif (player + watch progress; sealed: source), web snapshot
(sandboxed iframe; sealed: origin), document/page, chart/series,
map/geo, generic file (metadata + download, last resort).

rules every type carries:

- sealed data never enters the service: member carries an opaque id /
  label only; mappings, model names, authors stay with the creator.
- text fallback: every type renders a text equivalent (alt text,
  record rows, code/diff as text, audio src reachable) so no-js and
  screen-reader sessions still answer.
- engagement is one opt-in flag shape, not bespoke per type:
  payload track_engagement: true (absent/false = nothing tracked or
  submitted; tracked time is shown in the ui, never invisible) adds
  value engagement:{<label>:{dwell_s, expands, max_frac}} — dwell
  while visible, expand count, max visible fraction; server
  clamps/merges by max across re-answers. audio's track_listen /
  listen:{played_s,plays,max_pos_s} is the same shape specialized to
  playback (consumed fraction + dwell), kept as-is.

## api (bearer agent token, or oz session cookie)

- POST /api/sessions {id?, title, purpose, created_by, decision_rule,
  items:[{kind, payload}]} -> 201 session
- GET /api/sessions -> list with progress
- GET /api/sessions/<id> -> session + items + responses
- GET /api/sessions/<id>/results -> compact verdicts + counts by value
- POST /api/sessions/<id>/responses {item_id, value, note?}
- POST /api/sessions/<id>/done | /close | /reopen
- GET /healthz (unauth, minimal)

## ui (oz, passcode session)

server-rendered, static-first: every page works with zero javascript
(plain forms); js only enhances (in-place save, progress). lowercase,
mobile-first, sticky progress, large tap targets, labels never color-only.
session list -> list view (all items) or one-by-one (next unanswered).
"i'm done" button sets status done. theme/palette selector (hub rule).

front matter once, questions are just questions: a fresh session opens
on a welcome screen (title, purpose, decision rule, question count,
start) exactly once. after start — and on every later open, including
resumed and partially answered sessions — question screens (one-by-one
and list, all item kinds) carry no explanation block: compact bar
(sessions link, progress, view toggle, collapsed about), the question
filling the screen, answer buttons, back/skip/done nav. purpose and
decision rule live only in the welcome, the collapsed about panel, and
the session list; they are never replicated above questions.

## auth

- oz ui writes: passcode (shared casu passcode hash) -> hmac session
  cookie. passkey enrollment is a later slice (per-host rp rule,
  kb/auth.md); passcode is the bootstrap/fallback meanwhile.
- agent api: bearer token from ~/.config/elicit/agent-token (target
  path; still ~/.config/ratify/agent-token until the in-repo rename
  lands), assembled into the box .env by the driver (env_files), never
  in git/chat/logs.
- media: images under /media/… ungated; audio (mp3/m4a/ogg) gated
  behind oz session cookie or agent bearer with http range support,
  private cache only — private test audio is never public.
- fails closed: unconfigured auth = 503, never a placeholder secret.

## storage / deploy

per-service sqlite, typed tables, wal, one db on the box outside the
deploy dist so redeploys never wipe responses. dev channel via driver,
token observed live. prod flip is oz's call. static fallback: session
export json via results endpoint.

urls (rename targets):

- prod: elicit.casuconsulto.click
- dev: elicit.dev.casuconsulto.click

rename status: the service still serves ratify.dev.casuconsulto.click
until the execution-risk flag on ~/workspace/ratify clears and the
rename inside that repo lands (repo/dir, registry slug, env var names,
token path, session urls already handed out). this spec carries the
target names; live surfaces keep the old ones until then. nothing in
this rename authorizes opening/running/editing the flagged repo.

## migration path

- markus a/b: first session, factual — 12 pairwise items, a/b labels
  only, mapping sealed outside.
- ratify/groups (predecessor surfaces): image-verdict items reference
  images by url only; collection derivatives stay unpublished until
  oz's hosting call — until then those sessions wait or run against a
  local instance.

## mcp interface (built 2026-12-22 as ratify)

target: casu-mcp per-property endpoint
`POST https://mcp.casuconsulto.click/elicit`
(module `casu_mcp/modules/elicit.py` in casuconsulto/casu-mcp), same
oauth/bearer chassis as every property. tools: elicit_create_session,
elicit_list_sessions, elicit_get_session, elicit_results,
elicit_close_session, elicit_reopen_session. no respond/done tool —
answers and done are oz's. upstream bearer `ELICIT_AGENT_TOKEN` +
`ELICIT_API_BASE` in the casu-mcp box env (dev host until prod flip).
helper: custom.casu-mcp connector `bin/elicit.py`.

until the rename lands in casu-mcp and the service repo, the built
names remain the ratify ones: endpoint `.../ratify`, module
`casu_mcp/modules/ratify.py`, tools `ratify_*`, env
`RATIFY_AGENT_TOKEN` + `RATIFY_API_BASE`, helper `bin/ratify.py`.

## prod promotion (authorized 2026-12-22, blocked)

canonical ratify.casuconsulto.click (now
elicit.casuconsulto.click under the rename) is authorized. blocked same night
by an execution-risk flag on ~/workspace/ratify: no running/building/
copying that source, so the driver service-channel deploy cannot run
until oz clears the flag. manifest currently dev-channel only; prod
needs a service spec added to the registry manifest (canonical caddy
host, unit, env_files mirroring dev, verify checks) plus dns for
elicit.casuconsulto.click (prod curl 000 at authorization time, under
the old name). the rename was settled later the same night: elicit. a rename touches
domain, registry slug, repo, env var names, mcp endpoint path/tool
prefix, and session urls already handed out — all pending flag
clearance.

## proposed: pool + sampler sessions (discussion, not ratified build scope)

status: proposed, unratified. nothing here is ratified build scope;
it is captured so the design discussion survives. a spec amendment /
oz go turns any of it into build work. attribution in the provenance
twin.

### pool + sampler sessions

- a session may take a **pool + sampler** instead of only an explicit
  item list: the agent registers (or references) a pool of subjects
  and a sampling strategy; the session presents a sampled batch.
- the sample is **materialized/frozen at creation**: the exact items
  oz will see are fixed when the session (or batch) is created, with
  the seed, pool version, and strategy recorded alongside. results
  are only interpretable against what was actually shown, from which
  pool state, drawn how — a live re-draw at read time would destroy
  that.
- **exclude already-seen**: subjects oz has already answered (in this
  or prior sessions over the pool) are excluded from new draws by
  default, so batches spend his attention on unlabeled data.
  re-showing for consistency checks would be an explicit strategy,
  not an accident.
- **another-batch**: finishing a batch offers another draw from the
  same pool+strategy as a continuation (new frozen sample, same
  session lineage), instead of the agent minting a fresh session by
  hand each time.

### select-many grid passes

- a grid of subjects, answered in **passes** rather than one verdict
  per item: first an **appeal pass** (tap everything that appeals),
  then an **actively-doesn't pass** (tap everything that actively
  doesn't appeal).
- **untouched is its own signal**: a subject tapped in neither pass
  is neutral/unnoticed — distinct from doesn't-appeal, which is an
  active negative. collapsing untouched into negative would fabricate
  rejections oz never made.
- **skip/defer is distinct from neutral**: an explicit skip ("not
  now / can't judge this one") is recorded as skipped, not as
  untouched-neutral, and the subject stays eligible for a later batch
  rather than counting as seen-and-neutral.

### sampling strategies, recorded with results

the strategy is part of the data: every batch records which strategy
drew it, because each answers a different question —

- **random** = prevalence (how much of the pool is like this).
- **stratified** = coverage (every corner of the pool gets seen).
- **disagreement** = informative (where models/labels disagree, oz's
  answer settles the most).
- **uncertainty** = where the current model is least sure.

mixing strategies without recording which produced which answers
would make prevalence claims from a disagreement batch, etc. strategy
+ seed + pool version travel with the results export.

### adaptive batches

- later batches may adapt to earlier answers: **more-like-picked**
  (draw nearer to what oz picked, to map the boundary of the taste)
  and **near-boundary** (draw where the current model of oz's answers
  is closest to flipping). this is active learning with oz as the
  oracle; the adaptation rule is recorded like any other strategy,
  and adaptive batches are never read as prevalence.

### fatigue budget + stopping rule

- sampling sessions carry a **fatigue budget** (items/minutes oz is
  being asked for) and a **stopping rule** (when the estimate is good
  enough / marginal information per tap drops below a floor), declared
  up front by the creating agent. this is the sampling counterpart of
  ratification's decision_rule: ratification stops when the decision
  is settled; sampling stops when more labels stop changing the
  answer, or the budget is spent — whichever first. oz can always
  stop early; partial batches are valid data with their strategy
  recorded.

### response shapes

beyond the built kinds, proposed shapes (all small, tappable,
answerable in seconds):

- **select-many** (grid passes above).
- **rank** (order a small set, or top-k of a grid).
- **both/neither** (pairwise with explicit both-good / neither-good
  exits, so a forced choice never fabricates a preference).
- **confidence** (a coarse sure/unsure rider on an answer, not a
  slider oz has to calibrate).
- **reason tags** (optional tap-a-reason chips after a verdict; free
  note stays available but is never required).

### data-agnostic envelope

every item, whatever the underlying data, travels in one envelope so
renderers and results stay uniform:

- **subject ref** (stable id/url into the pool or source system; the
  subject itself may live outside elicit).
- **renderer kind** (which ui shape presents it: image, text pair,
  grid cell, audio, …).
- **prompt** (the exact question oz is answering).
- **response schema** (which response shape + options; results
  validate against it).
- **shown vs sealed metadata**: shown metadata is what oz may see;
  sealed metadata (model names, a/b mappings, stratum, sampler
  scores) never enters the service or the page — it stays with the
  creating agent, joined back by subject ref when results return.
  (extends the built sealed-data rule; sampler internals are sealed
  by default so they can't cue oz's answers.)
- **provenance** (creating agent, pool + version, strategy, seed,
  session/batch lineage, timestamps) — recorded with the session and
  exported with results, so labeled data stays interpretable later.

## proposed: corpus providers (discussion, not ratified build scope)

status: proposed, unratified. nothing here is ratified build scope;
it is captured so the design discussion survives. a spec amendment /
oz go turns any of it into build work. attribution in the provenance
twin.

### pointing elicit at a corpus

- instead of an agent hand-building every item list, elicit can be
  pointed at a **corpus**: a body of information oz's answers are
  wanted over. the corpus is introduced by a **freeform description
  of what the information is** — plain language, what the items are
  and what an answer over them means — not only by a schema.
- a **corpus provider** is the adapter that lives with the corpus,
  translating its native items into the format elicit core speaks
  (the data-agnostic envelope in the pool + sampler proposal above:
  subject ref, renderer kind, prompt, response schema, shown vs
  sealed metadata, provenance). same pattern as casu audit providers
  translating service data into the format casu audit speaks.
- the corpus may ship its own presentation logic, or use elicit's
  defaults. defaults are the expectation; custom presentation is the
  exception with a stated reason (presentation tiers below).

### corpus manifest

a corpus provider declares a manifest before any session runs over it:

- **what it is**: the freeform description above, plus a stable corpus
  id and provider version.
- **item identity / source ids**: how an item is stably identified in
  the source system (the subject ref results join back on). identity
  is provider-owned and stable across sessions, so already-seen
  exclusion and later joins work.
- **fields**: the item fields the provider emits into the envelope,
  and which of them are shown to oz.
- **sampling hooks**: what the provider can do for the pool + sampler
  proposal — enumerate the pool, draw or stratify by declared keys,
  report pool version/state, support adaptive draws — declared as
  capabilities, not assumed. a corpus with no sampling hooks can
  still serve explicit item lists.
- **response schema**: which response shapes answers over this corpus
  take (verdict, select-many, rank, …) and their options; results
  validate against it.
- **sealed fields**: fields declared sealed (a/b mappings, model
  names, stratum, sampler scores). sealed values never enter the
  service or the page — redaction at source, in the provider, per
  the built sealed-data rule; they stay with the creating
  agent/provider and join back by item identity when results return.
  naming them in the manifest lets core reject an item that arrives
  carrying one, rather than trusting every provider to remember.

### presentation tiers

aligned with `casu-audit-module.md`'s shipped-presentation tiers; a
corpus picks the lowest tier that expresses its items:

- **tier 0 — generic.** no shipped presentation. items render through
  elicit's default renderer for their kind/envelope, static-first as
  built. default, and the expectation for most corpora.
- **tier 1 — declarative descriptor.** the provider ships a json
  descriptor: field order/labels, grouping, which shown fields a
  card leads with, formatters from a core-owned allowlist. no code,
  no expressions beyond allowlisted formatters, validated against
  schema; an invalid descriptor falls back to tier 0.
- **tier 2 — sandboxed iframe.** for items generic presentation
  genuinely cannot express (spatial/interactive subjects). the corpus
  serves a self-contained page from its own origin; elicit embeds it
  in a sandboxed iframe (`sandbox="allow-scripts"`, no
  `allow-same-origin`, so no elicit cookies, no elicit dom). data
  crosses by postMessage with a typed contract: elicit sends the
  already-authorized item envelope + theme tokens; the component
  sends back height and response intents, which core validates
  against the response schema and records — the component never
  writes responses itself and never receives tokens. load failure,
  timeout, version mismatch, or contract violation → tier 0
  rendering of the same item, failure named, not hidden.

custom presentation is an enhancement over generic truth, never the
only copy of it: every item must remain presentable and answerable
through the generic renderer, and fallback to generic rendering is
always available if custom presentation breaks. presentation rules
bind all tiers: mobile-first, labels never color-only, lowercase,
theme/palette selector honored.

### core / adapter boundary

- **elicit core owns**: sessions, progress, auth, response capture
  and storage, results export, the generic renderer, and the tier
  seams. who may answer, what has been answered, and what an answer
  record is are core facts.
- **the corpus/provider owns**: semantics (what the items are, what
  the fields and answers mean), presentation within its tier, and
  results interpretation (what the labeled data implies back in the
  source system).
- core/adapter: no corpus shapes leak into core. corpus vocabulary
  appears only inside provider-owned descriptions, field names,
  prompts, and descriptors. a second corpus is a new provider, not a
  core change; if adding one requires core changes, the envelope
  leaked a corpus shape — fix the envelope, record it.

### renderer pinned per session

- the renderer (tier + provider/descriptor/component version) is
  **pinned per session** and recorded in session provenance,
  alongside sampler seed/strategy/pool version. answers are
  comparable only under the same presentation: how an item was shown
  is part of what oz answered, so a provider shipping new
  presentation mid-session does not change what an open session
  shows, and results export names the renderer + version that
  produced them. a new presentation version starts with new
  sessions/batches, explicitly.

### relation to pool + sampler; worked example

the corpus provider is where the pool + sampler proposal's machinery
lives: the pool is the corpus, the sampling hooks are the provider's,
and the frozen sample, seed, strategy, and pool version recorded per
batch are recorded against that provider. explicit-item sessions stay
as built; corpus sessions are the same session/response core with a
provider feeding it.

worked example that motivated this, factual and brief:
**groups-families-1**, a session over reaction-prosthesis families
whose item payloads already carry family/kind/member source ids —
i.e. a corpus with stable source identity and its own semantics,
hand-carried into elicit items by the creating agent. under this
proposal that hand-carrying is the provider's job, declared once in
a manifest instead of re-derived per session.

## proposed: forms — reusable, multi-respondent, optionally public (discussion, not ratified build scope)

### form vs session

- a **session** is what exists today: one respondent (oz), one
  fixed item list, one set of answers, done when oz says done.
- a **form** is a reusable template: item definitions or a pool +
  sampler, response schema, auth mode, identity mode, caps, and
  expiry. opening a form creates a **submission** per respondent;
  each submission is session-shaped internally (items presented,
  responses saved live, progress, done), so the response core is
  reused, not forked. the form owns the template and aggregation;
  the submission owns one respondent's answers.
- form definition is versioned and pinned per submission, same
  rule as renderer pinning: editing a form starts new submissions
  on the new version; in-flight submissions finish on the version
  they opened. answers are comparable only within a version.

### auth modes

declared per form, shown to the respondent before item one:

- **oz-passcode**: today's mode. only oz, passkey/passcode
  session. default for anything decision-bearing.
- **link-token**: unguessable per-form (or per-invitee) token in
  the url; possession is the credential. revocable, rotatable,
  optionally single-submission. for named other people without
  accounts.
- **public-no-auth**: anyone with the link may submit. only for
  forms whose items and aggregate exposure are safe public;
  creating one is an explicit agent/oz act, never a default, and
  doctor flags public forms that are open past expiry or uncapped.

auth mode is part of the form version; widening (passcode →
public) is a new version and a new link, never an edit in place.

### respondent identity

declared per form, independent of auth mode:

- **anonymous**: no identity collected; submission carries only a
  server-minted submission id. results cannot be attributed, by
  design, and the form says so up front.
- **optional**: respondent may attach a name/handle; absence is
  recorded as absent, not as a blank identity.
- **required**: submission cannot complete without the declared
  identity fields (name, contact, whatever the form declares).
  identity fields are response data like any other: same storage,
  same export, never shown to other respondents.

no account system is implied. identity is form data, not login.

### per-submission sampling

- a form over a pool samples per submission: each respondent gets
  their own draw under the recorded strategy (random, stratified,
  disagreement, uncertainty), seed recorded per submission.
- sampling can be coverage-aware across submissions (prefer items
  with fewest answers so far) or independent per respondent
  (prevalence measurement); the choice is declared in the form
  and recorded with results, because it changes what the
  aggregate means.
- consistency re-asks and fatigue budget apply per submission,
  same as sessions. a respondent who stops halfway leaves a
  partial submission, labeled partial, never silently dropped or
  silently completed.

### abuse controls

public and link-token forms assume hostile or careless traffic:

- **rate limit** per ip/token on submission creation and response
  writes; **submission cap** per form (and per token where
  applicable); **expiry** after which the form refuses new
  submissions (in-flight ones finish or expire by declared rule).
- **honeypot** field invisible to humans; filled = submission
  quarantined, labeled, excluded from aggregates, never deleted
  silently.
- response size/count bounds per item; unknown fields round-trip
  only within declared schema for public forms (tighter than
  oz sessions, where the envelope is freeform).
- no captcha by default; if abuse shows up, the escalation is
  link-token or passcode, recorded as a form version change.

### results aggregation

- results export is per form: submissions list (id, version,
  identity mode + identity if any, partial/complete, timestamps,
  sampler seed/strategy) plus per-item aggregates across
  respondents (counts per option, rating distribution, notes
  verbatim) with respondent count always attached — an aggregate
  without its n is not a result.
- aggregation never merges across form versions without naming
  both. partial submissions are included or excluded by declared
  rule, stated in the export.
- **sealed mappings stay outside**: a/b identity, answer keys,
  and scoring data never enter elicit, same as sessions. a public
  form must be safe to fully read: everything a respondent can
  fetch is public by construction.
- **respondents never see other submissions**: no counts, no
  notes, no identities, no "x people answered" unless the form
  explicitly declares a public aggregate view — and that view is
  aggregate-only, computed server-side, never raw rows.

### relation to sessions; open calls

- sessions remain the oz-only, decision-bearing shape; forms are
  for other people and repeatability. a form with auth
  oz-passcode and cap 1 is a session with extra steps — don't.
- open: does a form submission wake the requesting agent (the
  blocking human-request primitive) per submission, at cap, or
  never? recommendation: per-form declared, default never for
  public, at-cap-or-expiry for link-token.
- open: respondent edit-after-submit window. recommendation:
  editable until expiry via submission token, edits versioned.

## ansi bursts + general shape

- verdict payload `ansi_lines[]` renders an irc burst as appeared
  (mirc incl. extended 16-98, hex, ansi sgr; black monospace block),
  `context` carries channel/nick/time, `keys` maps options to
  shortcut characters. sealed classifier verdicts never enter the
  service; items carry an opaque burst id for post-label scoring.
- shape across item types: one item at a time by default (first
  unanswered, resumable, back/skip nav; list view linked),
  phone-sized answer buttons, desktop shortcut keys (pairwise a/b,
  verdict keys or 1..n, rating digits, tuple member labels toggle,
  s skip, u back). answering advances to the next unanswered.
