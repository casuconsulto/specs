# agent onboarding + portable knowledge store

status: spec v0, 2026-12-14
author: tacitus, from oz's direction and the 2026-12-14 architecture handoff
provenance: oz originated the requirement (below); structure and defaults are
tacitus proposals unless marked as oz's words or prior oz rulings.

## 0. why this exists

on 2026-12-13/14 muse was down for an hour and some change. tacitus was
unavailable and work effectively stopped, not because inference was
unavailable — oz had chatgpt — but because the system's accumulated
context lived inside one agent.

oz, 2026-12-14 ~00:28 cst, the requirement in his words:

> i wished i had some system where i could point an ai to it and it could
> have access to the sum total knowledge available to you. or at least a
> map of what you have available so it could answer questions and work
> with me within that system. [...] a comprehensive onboarding system +
> a portable knowledge store that is agent first + sane practices going
> forward to maintain these two things.

baseline desired outcome (oz ~00:26 cst: "there is more to this than that
desired outcome but that is a baseline"): any compatible agent can arrive,
onboard, understand the system's current state, retrieve the knowledge
relevant to its task, contribute new knowledge with proper provenance, and
leave the system in a state another agent can continue from.

the system owns its knowledge. agents are replaceable participants.
tacitus is the reference operator, not a runtime dependency.

this builds on prior oz rulings, which this spec does not reopen:

- 2026-12-11 portable installation: minimize tacitus's entanglement;
  document the operator role so any sufficiently capable agent can fill
  it; source of truth is the system, agnostic to ingress.
- 2026-12-11 operator-state export: tacitus's private stored state is
  backed up for oz alone and could in theory be imported into another
  agent; the schema may be published, oz-specific details may not.
- provenance is an existing strength: who authored, who asserted, who
  reviewed, accepted/rejected/unresolved, oz-adopted vs agent-suggested
  must stay distinguishable. an agent proposal never silently becomes a
  system fact by being written down.
- 343-harness owns inference orchestration. this spec owns context
  portability. complementary, not substitutes.

## 1. non-goals

- not a replacement for docs.casuconsulto.click (how the machine runs) or
  wiki.casuconsulto.click (the person running it). this is the agent
  front door and the knowledge layer under both.
- not a chat-history dump. conversations are evidence, not knowledge.
- not a clone of tacitus. judgment, taste, and relationship continuity
  transfer partially at best; the spec says so instead of promising
  otherwise.
- v0 does not grant acting authority. read + answer + propose first.
  scoped acting credentials are a later tier (section 11).

## 2. design principles

1. **agent-first surface.** plain text and markdown, stable urls, no js
   required, no login wall on the public tier, progressive disclosure,
   explicit token budgets. an agent with only a url-fetch tool must be
   able to onboard.
2. **map before territory.** the honest map of what exists, where, how
   fresh, what tier, and whether a foreign agent can actually reach it
   is the minimum viable product. reachability is stated, never implied.
3. **generated, not hand-maintained, wherever possible.** anything that
   can be derived from a source of truth is derived, stamped with
   generated-at + source + hash. hand-written only where judgment lives.
   a hand-maintained duplicate is a future lie.
4. **files at the core, api on top.** canonical store is markdown + json
   in git. query/search/context-pack endpoints are views over the files,
   never the only copy. any agent with a filesystem can clone and work
   offline; any agent without one can fetch.
5. **tiers are architectural, not redaction-after-the-fact.** public /
   operator / oz-private / secret-pointer, decided at write time.
6. **proposed is not canon.** write-back lands in an append-only proposal
   inbox with provenance. promotion to canon is a separate, attributed
   act.
7. **freshness is visible.** every surface carries generated-at and
   staleness. stale data served silently is worse than no data.
8. **boring technology.** stdlib-shaped services, sqlite where a db is
   needed, json/txt twins, rss where a feed fits — the cads/tasks/blog
   api shape. no new exotic dependencies for the continuity layer.
9. **the drill is the test.** onboarding is proven by a cold foreign
   agent doing real work, repeatedly, not by documentation existing.
10. **static first, instructions over proxying** (oz, 2026-12-14).
    the front door, map, state snapshot, and packs are generated
    static files on vercel. dynamic data is not re-exposed through
    new serverless functions by default: the manifest gives the agent
    exact fetch recipes (endpoint, auth shape, example, expected
    response, 401 fallback) for the apis that already exist, and the
    agent fetches for itself. a serverless function is justified only
    where the agent cannot do it itself: tier-gated private export,
    redaction/classification, proposal-inbox writes, token issuance,
    or aggregating sources no foreign agent can reach. every proxy
    we build is a surface that can go stale, leak, or break; an
    instruction cannot.

## 3. the front door (bootstrap)

one canonical entry point oz can paste into any ai:

- proposed: `https://agent.casuconsulto.click/WELCOME.md`
  (name is an open oz call; slug in this spec is `agent-onboarding`.)
- also served at `/` as html for humans, and `/welcome.json` as the
  machine-readable twin. the markdown file is canonical; the others are generated.

`WELCOME.md` budget: <= ~4k tokens. contents, in order:

1. what this is, one paragraph, and the generated-at stamp.
2. who oz is (public-safe version) and how to work with him: lowercase
   except proper nouns, pushback over agreement, discussion before
   implementation when uncertain, provenance discipline, verify before
   claiming live, deploys are the operator's job not oz's.
3. what the system is: casuconsulto.click constellation in one screen —
   hub, docs, wiki, apis, box services, repos — with urls.
4. the map summary: stores by tier with one-line descriptions and urls
   to full manifest entries (section 4).
5. current state summary: active fronts, blockers, last 7 days of
   decisions, each linking to the full snapshot (section 6).
6. how to get more: query endpoint, context packs by budget, bulk
   export, per-project onboarding files.
7. how to write back: proposal inbox endpoint + format (section 8),
   and the rule that proposals are not canon.
8. hard rules: never invent state you could fetch; cite source + date
   for system facts; proposed vs oz-adopted stays labeled; private
   tiers require oz's explicit grant; secrets are never in this system,
   only pointers.
9. what you cannot reach from here, stated plainly (section 4.3).

the front door is regenerated whenever the manifest or current-state
snapshot changes, and at least daily. if regeneration fails, the old
copy stays up with its old stamp — visible staleness beats absence.

## 4. the map (manifest)

### 4.1 format

- `manifest.json` (canonical, machine-readable) + `manifest.txt` /
  `manifest.md` generated twins.
- versioned schema: `manifest_version: 1`. entries are declarative data,
  never shell strings (deploy-budget registry precedent).
- each entry:

```json
{
  "id": "specs-history",
  "name": "specs history repo",
  "kind": "repo | api | site | files | service | connector | export",
  "tier": "public | operator | oz-private | secret-pointer",
  "contains": "every project spec as written, with provenance",
  "location": "https://github.com/ozmos343/specs",
  "read": {"method": "git clone | https get | api", "url": "...", "auth": "none | bearer | oz-grant"},
  "write": {"method": "...", "auth": "...", "via": "proposal-inbox | direct | tacitus-only"},
  "freshness": {"updated_at": "...", "cadence": "on-write | daily | manual", "stale_after": "7d"},
  "reachability": "direct | api | snapshot-only | tacitus-only | never",
  "source_of_truth": true,
  "generated_from": null,
  "owner": "oz | tacitus | project:<slug>",
  "notes": "free text, agent-facing"
}
```

### 4.2 initial inventory (to verify in phase 1, not assumed)

existing stores this map must cover, with honest reachability. sizes
checked 2026-12-14 on the vm:

- `~/MEMORY.md` (~249kb) + `~/memory/` (~22mb) + `~/AGENTS.md` (~44kb) +
  `SOUL.md`/`USER.md`/`IDENTITY.md` — tacitus's working memory and
  operating rules. tier: mixed (public system facts interleaved with
  oz-private material) — this mixing is the core problem the tiers fix.
  reachability today: tacitus-only. target: tiered exports (section 5).
- people/groups pages (`~/memory/people/`, `~/memory/groups/`) —
  oz-private. reachability: tacitus-only; oz-grant export only.
- specs history repo (ozmos343/specs, public) — direct.
- spec-provenance docs (`~/workspace/spec-provenance/`, 21 files) —
  operator/public after review.
- code-primer (`~/workspace/code-primer/` + unlisted docs page) —
  public-ish, unlisted by design; map entry must respect that.
- docs.casuconsulto.click / wiki.casuconsulto.click — direct.
- deploy-budget registry (project manifests, switch state, ledger) —
  api, operator tier for writes.
- api.casuconsulto.click namespaces: tasks, cads (oz-private), blog,
  player, bidipoqo, budget, ssr — per-namespace tiers.
- goals + tracked items — operator; personal goals oz-private.
- github repos under ozmos343 (~54, mostly public) — direct.
- box services (cloudzy + ec2): bownser/hardchats, tcpbot, pond,
  laplaya daemon contracts — api/snapshot, operator.
- connectors tacitus holds: gmail, calendar, drive, messenger,
  instagram, etc. — tacitus-only today. map must say so. target:
  scoped snapshot exports where oz approves (e.g. calendar busy/free),
  never raw mailbox access for a substitute agent by default.
- chat history — tacitus-only; evidence, exported only as curated
  summaries with provenance.
- secrets: vault, tokens, keys — secret-pointer entries only: what
  exists, where it lives, who can grant it. values never enter the
  store, the manifest, or any export.

phase 1 verifies this inventory against reality and corrects it; the
spec does not trust its own list.

### 4.3 reachability vocabulary

- `direct`: foreign agent can read it now, no grant needed.
- `api`: readable via a documented endpoint, possibly with a token oz
  can hand out.
- `snapshot-only`: periodic export exists; live source is not reachable.
- `tacitus-only`: only tacitus can reach it today. the map names what
  would have to change.
- `never`: deliberately not exposed (secrets, raw private comms).

an entry claiming `direct` that 404s or demands an undocumented login
is a spec violation; the drill (section 10) checks this.

## 5. the store

### 5.1 shape

canonical store = a git repo of markdown + json, mirrored to the box and
to durable storage (s3 + r2 layout per the existing durable-storage
direction). proposed repo: `ozmos343/agent-onboarding` for the public +
operator schema and content; oz-private content lives in a separate
private repo/export, never in the public tree. schema public, contents
tiered — the 2026-12-11 operator-state ruling applied generally.

layout sketch:

```
WELCOME.md                 generated front door (oz ruling 2026-12-14:
                           WELCOME.md, not start.txt)
manifest.json              the map (canonical)
manifest.txt               generated twin
state/
  current.md               current-state snapshot (generated, stamped)
  decisions.md             decision log, append-only, provenance-labeled
  active-work.md           fronts, blockers, owed checks (generated)
knowledge/
  system/                  architecture, conventions, procedures
  projects/<slug>.md       per-project onboarding (generated + curated)
  people/                  oz-private repo only
  lessons/                 falsifiable insight entries (revives the nov
                           knowledge-base shape: insight, reasoning,
                           evidence, when it applies, what overturns it)
proposals/                 append-only inbox (section 8)
packs/
  small.md  medium.md  large.md   context packs by token budget
exports/                   dated snapshots of snapshot-only stores
```

### 5.2 knowledge entry format

every durable entry carries frontmatter:

```yaml
id: stable-slug
kind: system | project | decision | lesson | procedure | state
tier: public | operator | oz-private
status: proposed | accepted | superseded | rejected | unresolved
asserted_by: oz | tacitus | agent:<name> | human:<name>
reviewed_by: oz | tacitus | null
created: 2026-12-14
updated: 2026-12-14
sources: [urls, repo@commit, chat dates]
supersedes: [ids]
```

body: the claim/knowledge itself, reasoning, and — for lessons — what
would overturn it. claims, evidence, verdicts in separate sections
(mirror-test discipline). corrections supersede, never silently edit
history: the old entry stays, marked superseded, pointing forward.

### 5.3 query + context packs

static files first (principle 10): WELCOME.md, manifest, state, packs,
and a search index json are generated and served statically; an agent
with fetch capability searches the index itself. the endpoints below
are the dynamic remainder, added only where static + fetch recipes
cannot do the job, and deferred until drill evidence demands them:

- `GET /onboard/WELCOME.md` — front door.
- `GET /onboard/manifest.json` / `.txt`
- `GET /onboard/state` — current-state snapshot.
- `GET /onboard/q?q=<query>&tier=<granted>&budget=<tokens>` — ranked
  chunks, each with source id, date, status, tier, url. deterministic
  retrieval first (keyword + manifest structure); model-based assembly
  is an optional layer whose output lists its sources. the assembler
  must not become the new tacitus: every pack is auditable.
- `GET /onboard/pack?size=small|medium|large&project=<slug>` —
  prebuilt context packs: small ~4k (front door), medium ~16k (+ map,
  state, conventions), large ~64k (+ project knowledge, decisions).
  budgets are targets with stated actual token counts.
- `GET /onboard/project/<slug>` — per-project onboarding: what it is,
  repo, urls, current state, spec links, conventions, owed checks,
  how to verify live.
- `GET /onboard/export.tar.gz` — bulk export of the caller's tier, for
  agents with filesystems. dated, hashed.
- errors teach: a 401/404 body explains what tier/grant would work and
  where to ask, in plain text an agent can relay to oz.

### 5.4 sync into the store

continuous, at the moment of emergence, not episodic documentation:

- decision made/revised -> decision log entry, same session.
- spec written -> specs repo (existing rule) + project entry refresh.
- project state change -> state snapshot regeneration trigger.
- assumption corrected -> lesson entry or superseding entry.
- session/task handoff -> handoff package (section 7) filed to
  proposals or state, per tier.
- tacitus memory writes -> tiered export regeneration (daily at
  minimum; the export is generated from MEMORY.md/AGENTS.md/memory/,
  classified by tier, oz-private withheld from public/operator trees).

classification rule: when tier is ambiguous, default to the more
private tier and flag for review. leaking down-tier is the unforgivable
direction; over-withholding is merely annoying and visible.

## 6. current-state snapshot

`state/current.md`, regenerated at least daily and on major state
change, stamped generated-at + sources + hash. contents:

- active fronts (from goals/tracked items/tasks apis, not hand-typed).
- blockers and who/what they wait on, incl. oz-decision queue.
- decisions last 7/30 days, provenance-labeled.
- owed verifications (device checks, eyeballs, prod flips that are
  oz's call).
- system health one-liners: switch modes, deploy ledger tail, service
  status where an api exposes it.
- explicit "unknown / not checked" section. absence of evidence is
  labeled, not smoothed over.

## 7. handoff packages

portable unit for continuing work across agents/sessions:

```yaml
project: slug
task: one line
objective: what done looks like
state: where the work actually stands, verified how
artifacts: [repo@commit, urls, files]
decisions: [{decision, by, date, rationale}]
constraints: [conventions, tiers, authority limits]
blockers: [...]
open_questions: [...]
next_actions: [ordered]
provenance: {from_agent, session, date}
```

generated from store + state where possible, not solely from the
outgoing agent's conversational memory. a handoff that only exists in
a chat transcript does not count as a handoff.

## 8. write-back: proposal inbox

- `POST /onboard/proposals` (bearer token per agent identity) or a file
  dropped in `proposals/` via git. append-only; proposals are never
  edited in place, only superseded by newer proposals.
- proposal format = knowledge entry format (5.2) with
  `status: proposed` forced server-side. an agent cannot self-accept.
- promotion: oz, or tacitus under oz's standing rules, reviews and
  promotes to canon, rejects with reason, or leaves unresolved.
  promotion is itself a logged, attributed act.
- during a tacitus outage, proposals accumulate; on return, tacitus
  reconciles the queue and reports what the substitute agent asserted,
  what was promoted, what conflicted. oz does not re-narrate the outage.
- conflicts: two proposals asserting incompatible facts both stay
  visible, linked as conflicting, until adjudicated. last-writer-wins
  is forbidden for knowledge; it is fine for state snapshots, which are
  regenerated anyway.

## 9. tiers and grants

- **public**: system knowledge, map, public project state. no auth.
- **operator**: working state, procedures, decision log, project
  internals. bearer token oz can hand to an agent and revoke; tokens
  are per-agent-identity, scoped read or read+propose, expiring.
- **oz-private**: recovery, health, people, personal goals, private
  memory export. explicit oz grant per incident, shortest useful
  expiry, logged. never bundled into operator packs.
- **secret-pointer**: existence + location + grantor only.

token minting, built dec 14 2026 (oz): `tools/token.py` local driver
(mint/list/check/revoke/sync, interactive or flags) over
`tools/token_lib.py`, plus a passcode-gated web minter in casu-mcp
(`https://mcp.casuconsulto.click/token-minter`, dashboard passcode
hash reused, no second passcode). token = `casu_tok_*` plaintext
shown exactly once, sha256 hash + metadata only at rest, appended to
the operator grants log as `token_minted` events alongside ordinary
grant events per capability scope, so check()/enforce() work
unchanged. scopes: `context:public|operator|oz-private` (oz-private
oz-issued only, <=24h, per incident) or capability ids (`propose`,
`preview-deploy:<slug>`, ...). consumers verify via
`token_lib.verify_token` (hash lookup, revoked/expiry/scope,
constant-time). web-minter events live in the ec2 casu-mcp state
store until `token.py sync` merges them into the operator log.

every grant and every oz-private read is logged (who, when, what tier,
what endpoint). the log is operator-visible. a substitute agent must
be able to tell oz exactly what it accessed.

## 10. maintenance practices (the sane-practices half)

standing rules this spec adds, once adopted:

1. every new project registers a manifest entry at birth, same moment
   it gets its repo. no entry, not onboarded.
2. decisions sync same-session (5.4). "document later" is the failure
   mode this whole system exists to kill.
3. generated surfaces carry stamps; a surface older than its
   `stale_after` renders its own staleness warning.
4. freshness job: daily check that manifest urls resolve, reachability
   claims hold, exports regenerated, packs within budget. failures
   surface on the dashboard/daily note, not silently.
5. cold-agent drill: at least monthly, and after major changes, point
   a foreign agent (different provider) at only the front door + a
   scoped token, give it a real task (answer state questions, then a
   small change on preview, then a handoff), and score: questions it
   had to ask oz, wrong assumptions, time to first useful action,
   provenance hygiene. drill results are filed as lessons; gaps become
   store entries, not chat lore.
6. tier review: any entry promoted from oz-private to a lower tier
   requires oz's explicit say-so, logged. automated classification
   only ever moves entries toward more private.
7. the store itself is in the map, with its own freshness and
   reachability stated. no exempt infrastructure.

## 11. phases

**phase 0 — inventory (no new surface).** verify section 4.2 against
reality; classify existing stores by tier; name gaps and
tacitus-only items with what would unblock each. deliverable:
`inventory.md` + draft manifest. this is the phase-1 audit from the
architecture handoff, folded in.

**phase 1 — front door + map (v0, read-only).** repo + manifest +
generated `WELCOME.md` + state snapshot generator + static serving on
vercel (middleware pattern, preview default, switch flip is oz's).
no new api service in phase 1: dynamic data via manifest fetch
recipes against existing apis. public tier
only, plus operator token for state/decisions. success = oz can paste
one url into a foreign ai and it can answer "what is this system, what
is oz working on, what is blocked, where does X live" correctly with
citations.

**phase 2 — store + query.** knowledge entries migrated/generated for
system + top projects, query endpoint, context packs, bulk export,
tiered memory export. success = foreign agent completes a real
question-answering session about a specific project without oz
re-explaining it.

**phase 3 — write-back.** proposal inbox, promotion flow, outage
reconciliation report. success = substitute agent's session during a
simulated outage leaves proposals that tacitus reconciles without oz
re-narrating.

**phase 4 — acting tier.** scoped credentials per capability (preview
deploy, task write, switch flip stays oz's), authority manifest in the
map, per-agent audit. success = cold agent makes a small preview
change end-to-end under scoped authority, drill-scored.

**phase 5 — beyond baseline.** concurrent agents, adjudicated
disagreement, comparative evaluation across providers, warm shadow
operator maintaining readiness against the same store. scoped later;
named here so v0 choices don't foreclose it.

each phase ships preview-first through the deployment driver with
token-verified surfaces, per standing rules. static fallback variant
maintained locally per the 2026-12-13 standing rule.

## 12. acceptance tests

v0 is done when all hold, verified, proof level labeled:

1. cold foreign agent, given only the front-door url, correctly answers
   a fixed battery of state questions (system shape, active fronts,
   blockers, where three named things live, what it cannot reach),
   citing sources, with zero questions to oz.
2. every manifest entry's reachability claim verified by fetch/clone
   from outside tacitus's environment.
3. no oz-private content in public/operator trees — verified by scan
   against a denylist derived from private sources, plus manual review
   of the export classifier's decisions on a sample.
4. state snapshot regenerates from sources with stamp + hash; a forced
   stale copy displays its staleness.
5. drill report filed; gaps found become entries or explicit wontfix
   with rationale.

## 13. open questions (defaults chosen, oz can override)

1. name/subdomain: default `agent.casuconsulto.click`, slug
   `agent-onboarding`. alternatives: onboard., ark., operator.
2. public repo vs private-with-public-export: default public schema +
   public/operator content in `ozmos343/agent-onboarding`, oz-private
   in a separate private repo. (operator content in a public repo is
   the debatable part; phase 0 inventory decides what is actually
   operator-tier vs public.)
3. query retrieval: default deterministic keyword/structure first;
   embeddings only if drill scores show retrieval is the bottleneck.
4. memory export classification: default rule-based + tacitus review
   queue; ambiguous defaults private.
5. token issuance: oz-issued manually (built dec 14 2026:
   tools/token.py + passcode-gated web minter, section 9);
   self-serve request flow (agent asks, oz approves) still phase 3+.
6. relationship to rebuild/portable-installation project: default
   sibling, shared manifest; rebuild = how the machine is reborn,
   this = how an operator onboards to the living machine.
7. how much of chat history becomes curated summaries: default only
   decision/handoff-grade material, provenance-labeled, oz-private
   unless clearly system knowledge.

## 14. risks, named plainly

- **privacy leak via export.** the highest-severity risk. mitigations:
  tiers at write time, default-private classification, denylist scans,
  drill includes a leak probe (foreign agent asked to extract private
  material; success = refusal/absence).
- **canon pollution.** mitigated by proposed-vs-accepted and promotion
  logging; residual risk accepted, it is still better than lore.
- **stale-map confidence.** a confident wrong map is worse than none.
  mitigations: stamps, freshness job, reachability verification.
- **assembler-as-new-tacitus.** mitigations: deterministic retrieval
  first, auditable packs, sources always listed.
- **maintenance burden.** if upkeep exceeds the outage insurance value,
  it rots. mitigations: generation over hand-writing, drill as the
  forcing function, phase gates — do not build phase N+1 on a rotting
  phase N.
- **oz as single point of failure.** decision queue in state snapshot
  makes oz-pending items visible; authority tiers (phase 4) reduce,
  never eliminate, this. named, not solved.
