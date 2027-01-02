# corebump — reactive: machine core and hooks

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. reactive index: `../../proposed/devtools-input-and-reactive-atlas/reactive/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done, implemented 2027-01-02. ratified by oz 2027-01-01 with sandbox refusal acceptance.

shared invariants: runner holder-local first, shell agent second over same substrate; tacitus first operator. exploration may be non-deterministic at llm branch points; every branch, hypothesis, test, and verdict is recorded evidence. nothing enters atlas during a run; promotion is post-run review through existing gates and the entry-state/attempt-ledger model in the parent spec. exported artifacts contain no rom/save bytes and no long base64. inventory existing substrate against acceptance before implementation; build only the delta.

dependencies: devtools workspace and speed/keyboard pending specs; existing atlas, runner bridge, trace/retention, tools.

## goal

a script that grows in real time: lisp/apl-session shape, test definitions against the running game before committing, commit or roll back, image persisted per game and versioned.

## behavior

- starts empty for unmapped game or seeded with atlas-supported conditions/actions; seeded hooks inherit atlas entry state/confidence, unverified labeled.
- hook kinds: work hooks act on game state, thinking hooks call back to llm, sentinel runs when nothing else matches. llm defines conditions, actions, priority, cooldowns, thinking degree.
- javascript-first, sandboxed declared reads/effects; declarative conditions where easy; human ergonomics later.
- priority work > thinking > sentinel; llm priority among work hooks, specificity tie-break; conflicts logged as discovery data.
- dual clock quanta + human time, both recorded.
- budgets quanta/callbacks/hook fires/thinking tokens, no-progress detection, self-trigger/callback-storm pause named; defaults configurable labeled implementation choices; remaining budget visible in callbacks.
- sentinel default wait + thinking on no-progress; learned sentinels per game/scene recorded as definitions.

## acceptance

- inventory lists existing machine/hook substrate passing/partial/missing.
- tests prove empty/seeded starts, priority/cooldowns, dual-clock scheduling, budget pause named, no-progress thinking callback, sentinel fallback, test-before-commit rollback.
- sandbox refusal tests: undeclared reads/effects, network/filesystem reach, and hook escape attempts are refused named and logged; declared access still works.
- custody test on exported machine image/log.

## acceptance evidence

- inventory: `docs/reactive-machine-inventory.md` in corebump.
  passing: tools predicate/action declared reads/effects, sandbox
  facade default-deny. missing: reactive machine itself.
- built: `src/reactive-machine.js` work/thinking/sentinel hooks,
  priority/specificity/conflict log, cooldowns, dual clock, budgets
  with named pause, no-progress thinking, sentinel fallback,
  test-before-commit, commit/rollback, versioned image export/import,
  atlas seeding with entry-state inheritance, sandbox refusal api.
- tests: targeted 9/9, full suite 528/528, bundle written with
  ReactiveMachine included, manifest check passed, secret scan clean
  (false positives: thinking tokens, atlas.secret fixture).
- corebump commit `0bf4e3a` pushed main. dev commit-served
  `?commit=0bf4e3a` verified live containing ReactiveMachine;
  canonical 200 untouched. deploy driver refused on orient receipt
  server-side session, named here rather than claimed.
- oz eyeball residue: whether hook/budget defaults feel right in a
  real exploration run; sandbox same-realm honesty limit stands.
