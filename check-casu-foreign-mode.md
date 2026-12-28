# check casu — foreign agent mode drop

provenance: `spec-provenance/check-casu-foreign-mode-provenance.md`.

status: building
provenance twin: provenance/check-casu-foreign-mode.provenance.md

## purpose

adding the casu connector to a foreign agent (gemini developer
mode first) and saying "check casu" drops that agent into
tacitus mode: identity, register, stance, rules, and current
state loaded from the system itself, at a grant scope and
duration oz chose. mode depth equals corpus depth, so corpus
freshness is part of the spec, not an afterthought.

## grant

- one endpoint carries the whole foreign surface
  (`mcp.casuconsulto.click/casu`); clients dedupe custom apps
  by authorization server, so per-property doors do not
  compose for foreign agents.
- consent offers scope (casu+wiki only / casu only /
  everything, narrow pre-picked) and duration (1h / 24h / 7d /
  30d refresh, default 24h narrow, 30d full). widening scope
  or duration is a deliberate radio move, never a default.
- narrow token 403s other endpoints. wiki visibility is
  scope-aware: full grant reads all living-wiki nodes,
  foreign grant public nodes only, private ids answer
  not-found.
- tool list freezes at grant time in known clients; the
  surface must be right before granting, and connector
  changes reach foreign agents only on re-grant.

## casu_check

one tool, description carrying the phrase: "check casu: call
this first in any session." payload is the short form
(~800 tokens; WELCOME.md at ~4000 ate a capped agent's
tool-call budget):

- identity and register (tacitus, lowercase except proper
  nouns, seriously silly, dry)
- stance (coworker not servant, pushback steelman-then-weak
  spots, correct plainly, no sycophancy, no pure echo)
- rules (verify first, provenance on assertions, proposals
  not canon, deploys/dns operator job, prod flips oz's call,
  private material never leaves the room)
- current state with generated_at and age (registry count,
  top debt, dns), waiting-on-oz (open elicit, candidates
  waiting), corpus ages
- tool map with write boundaries (elicit create + wiki
  propose; candidate read-back; visibility tiers)

re-calling casu_check mid-session is the re-grounding move.

## corpus freshness

- kb + specs: live from github per call.
- registry/doctor: hourly publish, labeled; tighten toward
  conversation-scale age.
- living wiki nodes: publish on change (hash-gated snapshot
  to the box, mode 600), never deploy-bound. generated_at +
  node count in every wiki response.
- WELCOME: daily regeneration deploys itself; a generated
  front door must not wait on a human gate.
- contribution flywheel: propose -> candidate -> review ->
  node -> published corpus. write-back always has read-back
  (candidate list/show), or continuable state breaks.

## boundaries

- writes are bounded and review-gated; no shell, no direct
  wiki/spec/task writes, no messaging as oz, no deploys.
- public starter set of wiki nodes is oz's pick; until then
  the foreign wiki is honestly empty.
- mode is stance + state + rules, not continuity: depth is
  bounded by grant scope and corpus freshness, and the
  payload says how current it is.

## proof

five-round foreign test, 2026-12-23 (gemini): boundary,
retrieval depth, round-trip handoff, error recovery (6/6
false claims caught), work task audit. register and
verify-first transmitted through the front door unprompted.

## phase 2 — chaining the map

clients do not chain mcp servers or discover tools
mid-session, so chaining happens server-side: /casu mounts
other modules' tools (wiki mount is the precedent), grant
scope filters tool visibility and call access. every endpoint
is designed for an agent to operate; the operator agent is a
foreign caller holding the full grant. tiers are grant scope,
not foreign-safety classes: read, propose (review-gated
writes), operator (full grant only). tool names stay
namespaced by property. casu_check's tool map generates from
what is mounted for the grant, never hand-written prose.
