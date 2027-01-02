# corebump subspec — devtools, input, and reactive atlas

parent spec: `../corebump.md`.
provenance: `../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: draft for oz review, 2027-01-01. this draft does not authorize
implementation. it becomes buildable only when oz ratifies it, at which
point the parent spec's spec-means-build practice applies.

## practice

- corebump work proceeds in major builds followed by oz testing.
  issues and next capabilities found in testing open a new subspec
  before the next major build starts.
- each subspec has a semantic slug naming what it is about, not a
  date, batch number, or slice number alone.
- the parent spec carries a subspec index: one brief summary and a
  pointer per subspec, appended as the project goes on. the parent
  spec remains canonical for platform-wide rules; a subspec is
  canonical for its feature set once ratified.
- subspec items are worked in dependency order. an item may contain
  sub-items. questions that arise while exhausting an item are queued
  as labeled additions after that item, unless they block it. the
  spec may grow during discussion; growth is recorded, not treated
  as scope failure.
- a suggestion, observation, or issue report is not by itself a build
  order. discussion extracts goal, behavior, state, edge and failure
  cases, output shape, and acceptance/proof before implementation.
  verified defects may be exempted explicitly and fixed while the
  surrounding feature set is still being specified.
- acceptance criteria are objective and checkable wherever the thing
  allows it. done means criteria pass with evidence, not approval.
  oz eyeball is named only for subjective or device-bound residue.

## scope and order

this subspec covers the operator workspace and the exploration
prosthesis that sits on it, in dependency order:

1. devtools workspace: session truth, tab behavior, panel inventory,
   minimum sizes, density, phone sheet, undock, shortcuts.
2. speed and keyboard input: inventory of existing controls, speed
   rates and audio behavior, rewind/step surfacing, keyboard remapping.
3. live analyzer and reactive atlas machine: live-state analysis,
   changed regions, events, procedures, reverse llm callbacks,
   field guides, hypothesis verification, watchable thinking.
4. plain-language accuracy: parked except for a human-readable
   variant of existing accuracy statements. layered-audience design
   notes are preserved for a later subspec; functionality comes first.

out of scope: gamepad remapping, customizable devtools panel sets,
public accuracy presentation redesign, prod/canonical promotion,
commercial rom acquisition or custody, and any claim that exploration
runs are deterministic merely because the underlying core is.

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
  justification recorded in the implementing feature set.

## 1. devtools workspace

### goal

devtools is a workspace a person can live in while a game runs:
understand the machine in game terms where an atlas pack exists,
inspect raw machine state where it does not, act through the console,
and never fight the chrome. chrome devtools is the behavioral
reference for tab overflow, reorder, density, and resize behavior,
not a visual skin to copy.

### behavior

- session truth: when a runtime is loaded, devtools derives status
  and panel contents from that runtime. a missing or stale tool
  session attaches or reattaches on render; only a missing runtime
  may read as no rom loaded. a panel-row failure appends a named
  error to a truthful status instead of leaving a stale no-rom claim.
  attach failure does not abort load/resume after the runtime swap;
  the game plays, the failure is named, and the next panel render or
  repl use retries attach.
- tabs: one row, never wrapping or collapsing into the panel body.
  overflow goes to a menu on desktop. tabs are drag-reorderable and
  the order persists. the active tab remains visible. counts/badges
  stay where they carry information. on the mobile interface the tab
  row scrolls horizontally instead of using an overflow menu.
- panel inventory and order: atlas, console, watch, machine,
  registry, trace, analyzer. atlas is first because live play asks
  what the machine is doing in game terms. watch is curated values,
  distinct from the full atlas. machine is the state-tree panel:
  registers, memory regions, atlas pointers, input, and session
  sections, with poke/watch/break row actions. input and session are
  sections inside machine until they earn separate tabs.
- default tab: atlas when a pack is present for the loaded game;
  machine or console when no pack exists. no-pack and unverified
  candidate states are named, not hidden.
- status line: sticky, truthful, and useful during play. it carries
  run state, quantum, system, media hash, and atlas headline values
  when a pack provides them.
- minimum sizes: side anchor minimum width 30rem; bottom drawer
  minimum height 15rem; phone sheet minimum height 14rem. when a
  floor cannot fit beside the stage, devtools overlays the game
  rather than crunching either surface into unreadability.
- density follows panel and pointer type. atlas/watch rows are
  readable live values; console/registry/trace may be tighter.
  coarse-pointer surfaces keep generous touch targets. quick actions
  live in a toolbar; chips remain only where tap-to-insert is the
  point, such as registry entries.
- phone: bottom sheet with peek/half/full states, registry-first
  default for low-typing use, horizontal tab scroll, autocorrect off
  for code entry, completion/insertion aids where they reduce typing.
- undock: popup or standalone window attaches to the same session,
  remembers tab, anchor, and size, and names a blocked-popup fallback
  instead of failing silently.
- shortcuts: backquote toggles devtools globally. console focus,
  anchor cycling, resume, and step shortcuts are available; devtools
  shortcuts win only while devtools is focused, except the global
  toggle. game keys go to the game only while the stage is focused,
  with focus state visible.

### state

persisted locally: tab order, active tab, anchor, panel sizes,
undock size, phone sheet state where meaningful. session state is
derived from the runtime and is never persisted as a stale claim.

### edge and failure cases

- loaded runtime plus missing/stale tool session: self-sync, never
  no-rom.
- panel render throws: status remains truthful, error named, other
  panels remain usable.
- narrow viewport: overlay, do not squeeze below floors.
- popup blocked: named fallback, session remains in-page.
- keyboard focus ambiguous: visible focus badge/state decides key
  routing; no silent double-routing to game and devtools.

### acceptance

- regression test: loaded runtime with missing session and with stale
  previous-rom session renders running status and panels; missing
  runtime alone renders no-rom.
- tab bar at side minimum width does not wrap; overflow menu reaches
  every hidden tab; reorder persists across reload; mobile tab row
  scrolls horizontally.
- side/bottom/phone floors hold in layout tests; narrow viewport
  overlays instead of crunching.
- default tab is atlas with a pack and machine/console without one;
  no-pack and unverified states are labeled.
- undock remembers tab/anchor/size; blocked popup produces the named
  fallback.
- oz eyeball residue: whether the workspace feels livable during
  real play on desktop and phone.

## 2. speed and keyboard input

### goal

familiar emulator controls without duplicating what already exists:
fast-forward, slow down, speed up, rewind, and frame step, plus a
keyboard remapping surface oz can verify with the hardware he has.
gamepad remapping waits until it can be confirmed and experimented
with directly.

### behavior

- inventory first: existing rewind, checkpoint, step, pause/resume,
  and speed-adjacent controls are inventoried across cockpit,
  devtools, repl, and shell before new controls are specified into
  existence. buried capability is surfaced; duplicate capability is
  not rebuilt.
- speed is a shell scheduler concern. cores do not know the rate.
  rates: 0.25, 0.5, 1, 2, 4, and 8. hold-to-fast-forward and toggle
  fast-forward both exist. speed changes wall-clock scheduling and
  rendering cadence only; quantum semantics, replay, and determinism
  are unchanged. netplay speed behavior follows session agreement,
  never unilateral local rate changes.
- audio at speed is selectable: pitch, drop, or mute. the default is
  documented in the implementing feature set and labeled as a
  reversible implementation choice until oz rules otherwise.
  slow-motion audio behavior is named in the same control, not left
  as an accidental artifact.
- rewind and step are surfaced where play happens, not only in
  devtools/repl. rewind preserves the pre-click run state and the
  pause invariant: one action resumes tool, scheduler, and audio
  together. retention horizons and named refusals from the existing
  trace retention work remain visible.
- keyboard remapping lives in the settings panel. mappings are
  global with per-system overrides; an override inherits unset
  actions from the global map. physical key positions are the unit,
  not produced characters. reset to defaults exists per scope.
- conflicts: assigning a key already bound warns and offers swap as
  the default resolution; clearing the other binding is explicit.
  devtools reserved keys remain reserved unless devtools is disabled.
  focus routing from section 1 decides whether a key is a game key,
  a devtools shortcut, or text entry.

### state

persisted locally: global keyboard map, per-system overrides, speed
rate, audio-at-speed mode. speed and mappings are shell state; they
are not written into core snapshots or replay input frames.

### edge and failure cases

- key conflict: warn before commit; no silent double-binding.
- per-system override removed: action falls back to global mapping.
- fast-forward during netplay without session agreement: refused or
  held to agreed rate, named either way.
- rewind before retention horizon: named refusal with horizon, not
  a silent no-op.
- audio mode unavailable on a platform: named fallback, speed still
  works.

### acceptance

- inventory document lists every existing speed/rewind/step control
  and its surface before implementation begins; new work references
  it instead of duplicating controls.
- scheduler tests prove each rate runs the expected quanta per wall
  interval and replay hashes are rate-independent.
- remap tests cover global, per-system override, inheritance, reset,
  conflict warn/swap/clear, reserved keys, and persistence.
- rewind/step tests cover pause invariant and retention refusal.
- oz eyeball residue: zsnes-like feel, audio mode preference, and
  whether defaults suit his keyboard.

## 3. live analyzer and reactive atlas machine

### goal

an llm exploration prosthesis for rapidly prototyping and exploring a
video game world, building atlas knowledge from verified observation.
the analyzer is the perception layer, the reactive machine is the
hands and habits, the field guide is working memory across instances,
and the atlas is the verified map. screen images verify analysis;
they are not the source of truth.

### live analyzer

- the analyzer grows from static rom analysis to live-state analysis.
  structure order: text decode, entities, changed regions, scene,
  strings. audio cues come later.
- text decode reads displayed text from tilemaps through a font or
  encoding mapping. rom strings teach the analyzer encodings and
  future dialogue; tilemap decode reads what is actually displayed,
  including dynamically built menus. both paths are labeled by
  source, and agreement or mismatch between them is itself a signal:
  compression, custom encoding, or dynamic text.
- entities come from sprite/oam-like state: who is on screen, where,
  with tile/identity labels only at the confidence the evidence earns.
- changed regions diff state over an action window and classify what
  moved, in the cheat-engine shape: watch the diff, manipulate the
  game, watch the diff change, reason. diffs aggregate over
  press-to-settle windows and quantum checkpoints, not an unbounded
  per-quantum stream.
- scene classification names battle, overworld, menu, dialogue, and
  unknown states with evidence and confidence. unknown is a valid,
  labeled result.
- strings analysis records locations, encodings, and decoded text
  where rights and custody allow holder-local use. field-guide and
  atlas artifacts store locations and encodings, never raw rom bytes.
- every analyzer claim carries source, scope, freshness, and
  confidence. raw-byte drill-down is capped, logged, and available
  when analysis is insufficient. occasional screen pictures verify
  analysis; mismatch among screen, analysis, and atlas is a discovery
  signal, not an error to paper over.

### reactive machine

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

### reverse callbacks and payload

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

### input, procedures, and events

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

### field guide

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

### thinking and watching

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

### hypothesis and atlas promotion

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

### rollout

- runner first: the llm plays holder-local through the runner bridge,
  exporting map, guide, and evidence only. shell agent second, over
  the same machine substrate. tacitus is the first llm operator for
  experimentation.

### acceptance

- analyzer tests on synthetic fixtures prove text decode from
  tilemap/font mapping, entity extraction, changed-region diffs over
  an action window, scene labels including unknown, and string
  location/encoding reporting without raw bytes in exported artifacts.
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

## 4. plain-language accuracy, parked

- existing accuracy statements gain a human-readable variant: area,
  tier, what the tier means in plain language, what a player might
  notice, known failure, and evidence.
- layered audiences — core chooser, bug reporter, work queue — and
  the full consequence-line data design are preserved as notes for a
  later subspec. no major presentation redesign in this feature set;
  functionality comes first while the audience is still mostly oz.

### acceptance

- every rendered accuracy area can show its human-readable variant
  from the same source data as the technical declaration; no second
  hand-maintained copy.
- known failures cap the plain statement exactly as they cap the
  tier; plain language never upgrades a claim.

## additions queue

new questions found while implementing or discussing an item are
appended here as labeled additions after that item's sub-items are
exhausted, with the item they attach to. additions do not silently
enter scope; ratification of an addition is recorded in provenance.
