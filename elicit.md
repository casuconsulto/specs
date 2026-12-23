# elicit — structured elicitation from oz over arbitrary data

provenance: oz, 2026-12-22 21:46 cst: "we build a lot of things like this
where you want to get reinforcement from me to figure out which way to do a
thing or you're trying to get feedback... formalize the system for doing
this with any general data, use the EC2 box, have an API for doing this work
and submit live results to it, then i can just tell you okay i'm done and
you can check it."

rename provenance: built 2026-12-22 under the former name **ratify**.
renamed **elicit** the same night on oz's "call it elicit"
(2026-12-22 23:04 cst). reason for the rename: ratification is one
session type, not the system. elicit is structured elicitation —
agents pose small answerable questions over arbitrary data, oz taps,
answers return as labeled data.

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
  note {prompt}, image-verdict {prompt, image_url, options[]}.
  payload is opaque beyond the fields the renderer reads; unknown fields
  round-trip. sealed data (a/b mappings, model names) never enters the
  service — it stays with the creating agent.
- response: item_id (unique — re-answering replaces), value (json:
  {choice} | {rating} | {note} combos), note, created_at, updated_at.
  partial saves are the norm; progress = answered/total.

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

## auth

- oz ui writes: passcode (shared casu passcode hash) -> hmac session
  cookie. passkey enrollment is a later slice (per-host rp rule,
  kb/auth.md); passcode is the bootstrap/fallback meanwhile.
- agent api: bearer token from ~/.config/elicit/agent-token (target
  path; still ~/.config/ratify/agent-token until the in-repo rename
  lands), assembled into the box .env by the driver (env_files), never
  in git/chat/logs.
- fails closed: unconfigured auth = 503, never a placeholder secret.

## storage / deploy

per-service sqlite, typed tables, wal, one db on the box outside the
deploy dist so redeploys never wipe responses. dev channel via driver,
token observed live. prod flip is oz's call. static fallback: session
export json via results endpoint.

urls (rename targets, oz 2026-12-22 23:04 cst):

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

## mcp interface (oz dec 22 2026, built same night as ratify)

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

## prod promotion (oz authorized dec 22 2026 22:35 cst, blocked)

oz authorized canonical ratify.casuconsulto.click (now
elicit.casuconsulto.click under the rename). blocked same night
by an execution-risk flag on ~/workspace/ratify: no running/building/
copying that source, so the driver service-channel deploy cannot run
until oz clears the flag. manifest currently dev-channel only; prod
needs a service spec added to the registry manifest (canonical caddy
host, unit, env_files mirroring dev, verify checks) plus dns for
elicit.casuconsulto.click (prod curl 000 at authorization time, under
the old name). the rename reconsideration that was open in chat at
authorization time (ratify -> maybe feedback, sampling-from-pool) was
settled later the same night: elicit, oz 23:04 cst. a rename touches
domain, registry slug, repo, env var names, mcp endpoint path/tool
prefix, and session urls already handed out — all pending flag
clearance.

## proposed: pool + sampler sessions (discussion, not ratified build scope)

provenance labels for this whole section: **oz-proposed** 2026-12-22
~22:37 cst (the direction: sessions over a pool with sampling, and
select-many passes over a grid, rather than only explicit item lists);
**tacitus-shaped** (the mechanics, vocabulary, and distinctions below
are tacitus's shaping/inference from that proposal, not oz's words,
except where quoted from earlier sections). nothing here is ratified
build scope; it is captured so the design discussion survives. a spec
amendment / oz go turns any of it into build work.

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
