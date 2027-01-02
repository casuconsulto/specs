# corebump feature index — devtools, input, and reactive atlas

parent project spec: `../../../corebump.md`.
provenance: `../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: proposed, draft for oz review, 2027-01-01. this index and
its discrete specs do not authorize implementation. ratification may
happen per discrete spec; ratified specs move to `../../pending/`
awaiting work, and implemented specs move to `../../done/` after
acceptance evidence passes.

## modular spec practice

- each project in the specs repo gets its own directory with
  `proposed/`, `pending/`, and `done/` lifecycle directories. one
  overarching project spec summarizes the whole project and acts as
  the index across those three states.
- a feature set is a directory of discrete specs, not one monolithic
  document. each major section is its own specification with goal,
  behavior, state, edge and failure cases, output shape, expectations,
  dependencies, and acceptance criteria.
- dependency graphs are explicit. an autonomous loop picks the next
  ratified, unblocked discrete spec, implements it, proves its
  acceptance criteria with evidence, updates its status and this
  index, then picks the next one. discrete subtasks approach the
  larger feature spec; no subtask silently expands into the whole.
- after every major build, oz tests and surfaces issues. the next
  build opens a new semantic-slug feature directory and works it in
  dependency order before implementation.
- suggestions and issue reports are not build orders. discussion
  extracts the specification first. verified defects may be exempted
  explicitly and fixed while surrounding work is still being
  specified.
- acceptance is objective and checkable wherever possible. done means
  criteria pass with evidence, not approval. oz eyeball is named only
  for subjective or device-bound residue.
- new questions found while discussing or implementing a discrete
  spec queue as labeled additions after that spec's sub-items are
  exhausted, unless they block it. additions enter scope only when
  ratification is recorded in provenance.

## discrete specs

- `../../pending/devtools-input-and-reactive-atlas/devtools-workspace.md`
  — pending, ratified 2027-01-01 inventory-first. session truth, chrome-behavior tabs,
  panel inventory/order, minimum sizes, density, phone sheet, undock,
  shortcuts and focus routing.
- `../../pending/devtools-input-and-reactive-atlas/speed-and-keyboard-input.md`
  — pending, ratified 2027-01-01 session-only rate. inventory of existing controls,
  scheduler speed rates and audio behavior, rewind/step surfacing,
  settings-panel keyboard remapping. gamepad waits.
- `analyzer/index.md` — live-state perception feature-set: text
  decode, entities, changed regions, scene classification, and
  strings as discrete specs; analysis as source of truth, screen as
  verification.
- `reactive/index.md` — reactive feature-set: lisp-session-shaped reactive machine,
  work/thinking/sentinel hooks, reverse llm callbacks, field guides,
  hypothesis verification, post-run atlas promotion, watchable
  thinking.
- `../../pending/devtools-input-and-reactive-atlas/plain-language-accuracy.md` — parked except a human-readable
  variant of existing accuracy statements; layered-audience design
  preserved for later.

## dependency graph

```text
parent platform spec
  -> devtools-workspace
       -> speed-and-keyboard-input
  -> analyzer (text/entities/changed -> scene; text -> strings)
  -> plain-language-accuracy (parked, independent)

devtools-workspace + speed-and-keyboard-input + analyzer
  -> reactive-atlas-machine
```

dependency order for implementation: devtools workspace first;
speed/keyboard and live analyzer may proceed in parallel after their
named dependencies; reactive atlas machine after all three; plain
accuracy whenever its small parked scope is ratified.

## shared invariants

- custody: roms and saves stay holder-local. atlas entries, field
  guides, run logs, and exports may carry hashes, locations, offsets,
  encodings, labels, observations, and evidence. they do not carry
  rom bytes or save bytes. raw-byte drill-down, where allowed, is
  capped, logged, holder-local, and never the default payload.
- determinism lanes are labeled. core execution, replay, scenario
  verification, and netplay keep their deterministic contracts.
  reactive exploration is a prosthesis for discovering and testing
  hypotheses; llm branch decisions need not be deterministic, but
  they are recorded so the run can be reviewed as evidence.
- output exposes source, scope, freshness, confidence, and whether a
  result is empty, unavailable, partial, stale, or failed. a panel or
  payload must not present absence of data as a positive claim.
- language: javascript. new python requires an explicit ecosystem
  justification recorded in the implementing discrete spec.

## out of scope

gamepad remapping, customizable devtools panel sets, public accuracy
presentation redesign, prod/canonical promotion, commercial rom
acquisition or custody, and any claim that exploration runs are
deterministic merely because the underlying core is.

## additions queue

new questions attach to the discrete spec they concern and are labeled
additions here until ratified into that spec.
