# corebump — reactive spectator + human feedback

status: done 2027-01-02. seq ratified piece by piece, ratified to
pending, implemented with acceptance evidence below.

watching a reactive machine run is first-class, built on the
spectator substrate. a spectator is a fork point, not only an
audience. human feedback can be elicited and provided during a
session when a human is in the loop.

## live watch surface

- spectator substrate framebuffer deltas, game screen plus machine
  state side by side: hooks firing, hypotheses proposed/tested,
  thinking notions, atlas candidate state changes, budget and dual
  clock.
- join mid-run: state sync plus bounded log tail, then stream.
  late joiner shape follows netplay spectate.
- consumers: oz and other llms, same surface.
- retention bounded with honest horizon, same discipline as trace
  retention.

## branch from spectator

- server baseline run: machine runs a rom from the server library,
  authoritative branch. spectators watch framebuffer plus machine
  state.
- any permitted spectator, human or llm, branches from current
  state: snapshot plus machine image plus hypothesis charter.
  branch is a new session, own machine image seeded from parent,
  own budget, parent pointer and branch point hash recorded.
- branch-off-llm: spawn an llm operator on the branch with the
  hypothesis as charter — test this claim, explore that route.
  results return as attempt-ledger entries and field-guide notes to
  the parent. state never merges; evidence merges.
- framebuffer-only spectator branches when given state access:
  snapshot is state, framebuffer is view. branch needs snapshot
  plus rom identity hash; rom resolves from server library by hash,
  never transferred to the spectator.
- custody: server roms are the operator's deposited library, branch
  sessions run server-side holder-local, exports are map/evidence
  only.
- branch tree is the exploration graph: parent run, hypothesis
  branches, verdicts, dead ends recorded.
- branch llm operators default to cheap liberal-limit inference
  (NIM class, oz 2027-01-02: effectively unlimited inference shrinks
  quota concerns heavily, does not eliminate them). parent run and
  promotion review may use stronger models. remaining constraints
  are state-side: branch snapshot storage/eviction, falsifiable
  charter shape, evidence merge quality under repetition (attempt
  weighting: different-method over repetition).

## human feedback layer

- elicited feedback: machine asks — hypothesis plausible, scene
  label right, stuck/hint — human answers in place. answer enters
  the machine as labeled human input, provenance distinct from llm
  and analyzer claims.
- unsolicited steer: queued as suggestion/thinking input. machine
  decides; not direct control. human advises, machine acts, unless
  human explicitly takes input.
- approval gates: promote provisional claim, commit definition,
  spend budget — human action recorded as reviewer in attempt
  ledger / promotion record.
- pause/inject: human pauses machine, injects raw input sequence,
  resumes. branch-local evidence, labeled, log append-only.
- async default. blocking only when machine declares it cannot
  proceed usefully.
- feedback weight by kind: human observation strong, human guess is
  a prior only.
- no human in the loop = no elicitation (oz, 2027-01-02). machine
  does not queue asks into the void or block waiting; feedback layer
  is absent, approval gates fall back to post-run reviewer.
  presence is detected, not assumed.

## permissions, auth, surface

- watch permission, feedback permission, branch permission, and
  spawn-llm permission are separate grants.
- integrate with the casuconsulto auth scheme (oz, 2027-01-02) so
  oz's sessions are identified as oz. feedback/approval provenance
  carries authenticated identity, not a claimed name.
- oz full access first; spectators read-only by default; branch and
  spawn granted explicitly.
- shell spectator view first; phone follows on the same stream.

## dependencies

machine-core, callbacks, thinking-watching, netplay spectator
substrate, casuconsulto auth. analyzer reports enrich machine
state view but are not a hard dependency of watching.

## acceptance sketch

- join mid-run spectator sees game plus machine state, stream
  continues, horizon labeled.
- branch from spectator state runs independently; parent
  unaffected; evidence returns, state does not merge.
- branch-off-llm with hypothesis charter returns verdict evidence.
- elicited ask answered by authenticated human enters machine with
  human provenance; no-human session elicits nothing and never
  blocks on feedback.
- permission matrix: watch-only spectator cannot feedback, branch,
  or spawn; refusals named.
- custody: no rom bytes to spectator, exports evidence only.

## tabled

miniature model for atlas-building in general, this mechanism as
realtime RLHF: human feedback plus branch verdicts as training
signal. future date, not scope here (oz, 2027-01-02).

## attempt 2027-01-02 — partial, stays pending

inventory `docs/spectator-feedback-inventory.md` in corebump.
built `src/spectator-feedback.js`: live hub join sync (machine
state + bounded log tail + horizon) over frame-delta substrate,
branch with charter/evidence-only return/state-merge refusal,
branch-off-llm via injected operator (nim-cheap default, named
refusal unconfigured), human feedback elicited/steer/approval/
pause-inject with presence detection (no human = no elicitation),
separate watch/feedback/branch/spawn scope grants with named
refusals, authenticated-principal validation against casuconsulto
issuer/scope shape (claimed name, wrong issuer, expiry refused;
admin `*:*` all), custody export. targeted 7/7, full 586/586,
bundle/manifest pass, corebump `8ab2522`, dev commit-serving
verified, canonical untouched.

blocker for done: live casuconsulto auth integration. corebump has
no registered oidc client (client_id, exact redirect uris,
allowed scopes per environment), no redirect/callback, no host
session minting; client registration and scope grants mutate only
from oz web tap. identity acceptance above uses synthetic
verified-claims principals, not a live login, so done criteria
(auth identity) not met. next: register corebump dev/prod clients
with scopes `corebump:spectate:watch|feedback|branch|spawn`,
wire callback + host session, prove oz session identified as oz,
then shell spectator view.

## done evidence 2027-01-02

- live identity proof: oz signed in through corebump dev client,
  `/auth/session` returned authenticated true, display oz, kind
  human, scopes `*:*`, issuer auth.casuconsulto.click. clients
  code-seeded corebump-dev/preview/corebump public pkce.
- shell spectator view: spectate devtools tab, pure view model
  `src/spectator-view.js`, auth session identity/scopes rendered
  shape+text (protanomaly), hub state/log bounded, feedback only
  human+scope, branch/spawn scope-gated disabled named reason.
- tests targeted spectator-view/feedback/console/auth 29/29, full
  suite 597/597, bundle+manifest check pass, secret scan clean.
- corebump `8754cfb` pushed, dev deploy verified_live, commit
  serving marker live, canonical 200 untouched.
- eyeball residue: watch/feedback feel in real run, spawn operator
  unconfigured named refusal until nim operator wired.
