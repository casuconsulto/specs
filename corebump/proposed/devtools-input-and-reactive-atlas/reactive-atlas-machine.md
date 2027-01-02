# corebump — reactive atlas machine

parent project spec: `../../../corebump.md`.
feature index: `index.md`.
provenance: `../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: draft for oz review, 2027-01-01. not build authorization;
ratification of this discrete spec is.

dependencies: `devtools-workspace.md`, `speed-and-keyboard-input.md`, and `live-analyzer.md`; existing atlas, runner bridge, trace/retention, and tools substrates.

## goal

an llm exploration prosthesis for rapidly prototyping and exploring a
video game world, building atlas knowledge from verified observation.
the analyzer is the perception layer, the reactive machine is the
hands and habits, the field guide is working memory across instances,
and the atlas is the verified map. screen images verify analysis;
they are not the source of truth.

## reactive machine

- the machine is a script that grows in real time: a lisp/apl-session
  shape with a live runtime the llm can prod, test definitions
  against the running game before committing them, and commit or
  roll back definitions. definitions are hooks, procedures,
  hypotheses, and sentinel behavior. the machine image persists per
  game and is versioned.
- the machine starts empty for an unmapped game, or seeded with the
  few conditions and actions the atlas already supports. seeded
  hooks inherit atlas confidence; unverified hooks are labeled.
- hook kinds: work hooks react to game state with actions; thinking
  hooks call back to the llm to observe and record notions; sentinel
  behavior runs when nothing else matches. the llm defines hook
  conditions, actions, priority, cooldowns, and thinking degree.
- hook language is javascript-first. this layer is an llm prosthesis,
  not a human authoring surface; hooks need not be translatable to a
  declarative form. declarative conditions are used where easy.
  human readability and ergonomics may be revisited later. js hooks
  run sandboxed with declared reads/effects and the same permission
  discipline as other tool code.
- priority: work hooks outrank thinking hooks; sentinel is lowest.
  among work hooks, llm-set priority decides, with specificity as
  the documented tie-break. conflicts are logged as discovery data.
- dual clock: game logic schedules in quanta; llm thinking, budgets,
  and long intros also schedule in human time. both clocks are
  recorded, because speed multipliers make them diverge.
- budgets and runaway protection: caps on quanta, callbacks per
  human-time interval, hook fires, and thinking tokens; no-progress
  detection when relevant values do not change; self-triggering
  hooks and callback storms pause the machine with a named reason.
  budget defaults are configurable and labeled as implementation
  choices until oz rules on values. remaining budget is visible to
  the llm in callback payloads.
- sentinel defaults: wait plus a thinking hook on no-progress.
  learned sentinels may walk, grind, or repeat a task per game and
  scene. sentinel behavior is exploration policy, recorded like any
  other definition.

## reverse callbacks and payload

- a script or machine hook may call back to the llm: the tool calls
  the llm, not only the llm calling the tool. yield points include
  events, checkpoints, assertions, budgets, surprise, and explicit
  ask. scenario mode may breakpoint into observation mode and resume.
  stall cost is accepted: the llm is the only waiter.
- callback payload is tiered working memory: since-last-contact diff,
  live analyzer report, atlas values with confidence, machine hooks
  and hypotheses, recent inputs, budget remaining, and screen image
  only for verification or when analysis is sparse. summary and
  changed-only data arrive by default; drill-down is available
  through harness tools inside the callback.
- harness tools include field-guide read/write/search, atlas
  propose/verify, analyzer drill-down, machine definition
  test/commit/rollback, input/procedure execution, checkpoint and
  rewind, and screen verification.

## input, procedures, and events

- raw key sequences use a compact syntax in the shape of
  `up up leftx3 a`. press timing is hybrid: per-game timing profiles
  provide default hold and gap quanta; wait-until-event overrides
  when an event is known. discovery starts with profile timing and
  graduates to events as the atlas learns them. timing profiles are
  atlas-adjacent data, verified by play.
- events are transition predicates over atlas and analyzer values,
  defined in the same hook substrate. procedures compose ensure,
  press, and wait steps in the shape of: ensure no animation, ensure
  in overworld, press direction, wait walk-finish. that shape is a
  vibe to formalize in implementation, not a literal required syntax.
- procedure failure stops with a named reason and the state that
  caused it. silent continuation after a failed ensure or timed-out
  wait is a defect.

## field guide

- a field guide notebook exists per game, plus one overarching guide
  for cross-game process knowledge. guides are shared across llm
  instances. context rotates out of callbacks into the guide;
  embeddings support search for related prior exploration instead of
  stuffing context.
- the guide is working knowledge: hypotheses, dead ends, procedures,
  encoding notes, scene tells, memory sections, offsets, and
  locations. it never needs raw bytes and does not store them.
- learnings sync back from a game guide to the overarching guide in
  the decomp-skill shape: each explored game makes the next
  exploration a little easier. sync is labeled by provenance and
  confidence; a process lesson is not an atlas fact.

## thinking and watching

- work hooks and thinking hooks are distinct. thinking degree —
  glance, reflect, deep — conditions the prompt and token allowance.
  thinking output is compressed working memory in caveman-ultra
  shape, stored cheaply and expanded later only when presentation
  copy or narration is wanted.
- the run is watchable: game, machine definitions changing, hooks
  firing, hypotheses proposed and tested, thinking notions, and
  occasional screen verification. thinking accumulated between work
  callbacks informs later hook updates. expanded narration for video
  is a derived artifact timestamped from run events, never the
  stored thinking itself.
- retention is bounded like trace retention, with honest horizons.
  thinking entries are recorded on callbacks, hook changes, and
  hypotheses, not as an unbounded raw stream.

## hypothesis and atlas promotion

- the llm may propose anything inside the machine. nothing enters
  the atlas directly from a proposal.
- verification is by actual observation. one confirming test makes a
  claim provisionally verified. confidence accretes across different
  tests, not repetition of the same test: transition correlation is
  provisional, poke consequence is strong, and a consequence that
  cannot happen unless the claim is true is decisive.
- atlas updates happen after the run, by reading through the run
  history and verifying claims against the recorded evidence. the
  run log is the evidence artifact; promotion is a review step.
  existing atlas gates still apply: bundled entries require observe
  and poke, observe-only is labeled read-verified, and unverified
  registry entries stay labeled.
- rewind and branch do not rewrite machine memory. the machine log
  is append-only; rewind is an event in it, and hypotheses tested in
  an abandoned branch are labeled branch-local evidence.

## rollout

- runner first: the llm plays holder-local through the runner bridge,
  exporting map, guide, and evidence only. shell agent second, over
  the same machine substrate. tacitus is the first llm operator for
  experimentation.

## expectations

- a fresh implementer can build this spec from its named dependencies
  without loading unrelated project specs.
- exploration may be non-deterministic at llm branch points; every
  branch, hypothesis, test, and verdict is recorded as evidence.
- nothing enters the atlas during a run; promotion is post-run review
  through the existing atlas gates.

## acceptance

- custody test: exported run log, field guide, and atlas proposal
  contain no rom or save bytes and no long base64 payloads.
- machine tests prove seeded and empty starts, hook priority and
  cooldowns, dual-clock scheduling, budget pause with named reason,
  no-progress thinking callback, sentinel fallback, and
  test-before-commit definition rollback.
- callback test: a hook yields to a stub llm with tiered payload;
  the stub branches, edits hooks, and resumes; branch decisions and
  payload scope are present in the run log.
- procedure tests prove hybrid timing, wait-until override, and
  named failure with state on ensure/timeout failure.
- field-guide tests prove per-game and overarching guides, embedding
  search over rotated context, and provenance-labeled sync-back.
- promotion test: a hypothesis confirmed once is provisional in the
  run log and absent from the atlas until post-run review; observe
  and poke evidence promotes through the existing atlas gate.
- watch output test: a recorded run renders game events, hook
  changes, hypotheses, verdicts, and compressed thinking in order,
  within retention bounds.
- oz eyeball residue: whether watching the machine learn is
  compelling, and whether tacitus can actually explore a real game
  through the prosthesis without puppetry.
