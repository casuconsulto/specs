# corebump proposed-spec provenance — devtools, input, and reactive atlas

spec: `../corebump/proposed/devtools-input-and-reactive-atlas/index.md`
and its discrete section specs. overarching index:
`../corebump/index.md`.
parent spec: `../corebump.md`; parent provenance:
`corebump-provenance.md`.

discussion: corebump side chat
(`2aa4a6b3-173f-4bbd-b2e8-67d3a330ba0e`), 2027-01-01 evening cst.
this twin carries who ruled what; the discrete spec bodies carry the
current draft rule only.

## oz rulings

- batch/discussion mode: suggestions are not immediate build orders.
  oz, 2027-01-01 21:21–21:24 cst, corrected the build reflex and
  said he would pay the tax of telling tacitus to build the thing.
  building already-addressed things creates technical debt.
- complex feature sets get a subspec, worked in seq one item at a
  time, answering everything that comes up. discourse over orders;
  token-goblin compression dialed back for discussion.
- batch analysis before subspec: extract meaning, refine ideas,
  identify the unstated and assumed, then build the spec from that.
  a subspec written from vibes is underspecified; better
  specification is what made earlier slices autonomous and fast.
- plain accuracy: accuracy statements are meaningless without
  context. layered audiences, all of the above. later parked by oz:
  nobody else is looking yet, give it the human-readable variant,
  keep notes for a later date, focus on functionality not text.
- speed/keybinds: inventory then spec; keyboard only first because
  that is what oz has to confirm and experiment with. remap surface
  in the settings panel. zsnes fast-forward memory: everything gets
  super speedy; music does not simply speed up cleanly.
- devtools: chrome behavior, defect exempt. tab hypothesis accepted
  with horizontal scroll on the mobile interface. panel inventory,
  minimum widths, and density hypotheses accepted as reasonable.
  atlas was the first panel oz reached for, partly because tacitus
  pointed him there; he does not yet have enough devtools experience
  to know his settled reach order.
- atlas llm play: both runner and shell agent, runner first. hybrid
  timing. the llm must actually play to discover memory locations
  and patterns and verify entries. raw sequence shape and procedure
  shape were oz vibes, explicitly not necessarily literal structure.
- reverse tool call: oz proposed giving the llm a script that feeds
  screen and data back so the llm can branch; the tool calls the
  llm instead of the llm calling the tool. stall is acceptable
  because the llm is the only waiter. determinism is not required
  for exploration; this is a prosthesis for exploring and discovering
  the atlas, not a tool-assisted-speedrun mechanism. scenario mode
  may breakpoint into observation mode and return.
- analyzer: put more work into building it out. present analysis of
  memory at a point, not raw memory by default; raw bytes available
  if needed. screen pictures occasionally verify; screen is the
  verification engine, not the source of truth. changed regions are
  especially important for building a notion of events. cheat-engine
  shape: real-time diff, manipulate state, see diff change, reason.
- reactive machine: script defines hook points that call back to the
  llm; steadily scripting a machine that reacts to events rather
  than only running a scenario. starts with no or very few
  conditions/actions, possibly seeded from the atlas. observations,
  hypotheses, added actions, sentinel/rote task when nothing else
  applies, and a hook that feeds data back since last llm contact so
  the llm updates the state machine.
- watchable thinking: watch it play itself and build up over time;
  llm thinking output readable; periodic observation thinking
  informs later work callbacks; history helps design the atlas and
  the system. work hook and thinking hook are distinct; the llm
  defines when to think and the degree of thinking, conditioning the
  prompt. thinking in caveman ultra; expansion into narration copy
  happens after the fact for video.
- scheduling in quanta and human time both, especially for slow
  starts such as pokemon.
- field guide: shared notebook across llm instances, context rotated
  out, embeddings for related search, per game plus overarching.
  borrowed from the decomp community skill that records process
  learnings and syncs them back globally so each later decomp is
  easier. guide may carry memory sections and offsets/locations,
  never raw bytes.
- harness contains tools for interacting with the field guide and
  related surfaces. first llm operator is tacitus; oz has tokens to
  experiment with.
- machine as session: a machine is a script that grows in real
  time, like an apl or lisp session with a runtime that can be
  prodded, added to, and tested while running before committing
  definitions to the runtime.
- hypothesis discipline: the llm may propose anything in the
  machine; nothing enters the atlas unless verified through actual
  observation. one confirming test is provisionally verified; more
  holds under different tests make it more verified. oz's pokemon
  y-coordinate poke and crash under zero was his example of decisive
  verification. atlas updates after the machine/game run finishes,
  by reading through and verifying the run history.
- open-question process: draft the subspec when the open questions
  are answered; new questions queue as labeled additions after the
  current item's sub-items are exhausted; the spec may grow; if
  discussion gets lost in weeds, oz pulls it back.
- subspec practice, 2027-01-01 22:29 cst: "<batch> should be a
  semantic slug. yes. and this will be the practice going forward. i
  think after every major build that you do, i will do some testing
  to address what issues i see, but the next step for builds should
  be to start up a new subspec for tackling what needs to be done
  next and working through all the things in that"
- parent index, 2027-01-01 22:30 cst: "main specs will be appended
  with subspec index and brief sumaries as well as pointers to each
  subspec as the project goes on" [sic].
- modular specs, 2027-01-01 22:32 cst: "instead of having one
  monolithic spec for everything, we can divide specs up into smaller
  specifications, and have each major section be its own
  specification with its own acceptance criteria, expectations, etc,
  as well as dependency graphs for if one spec depends on another.
  so the idea is in the specs repo, each project going forward should
  jsut get its own directory and let's follow this pattern because i
  feel like this may also be a better approach for autonomy.
  basically, the ralph wiggum loop with well defined discrete
  subtasks that all approach one larger spec" [sic].
- lifecycle directories, 2027-01-01 22:33 cst: "instead of having
  subspecs we can just have a discipline where it will be
  project/proposed project/pending and project/done proposed is for
  specs while we are build ing up the overarching project, pending
  for ones that are awaiting work, and done for ones that have been
  implemented." [sic]
- overarching index, 2027-01-01 22:33 cst: "and then there can be one
  overarching spec that summarizes all of it then acts as an index
  across these three states"

## tacitus proposals carried into the draft

accepted as reasonable, unopposed, or explicitly hypothesized by
tacitus during seq; ratification of each discrete spec is what settles it:

- dependency order: devtools, speed/keybinds, atlas/analyzer,
  accuracy last; accuracy then parked by oz except human-readable
  variant.
- devtools details: overflow menu, drag reorder persisted, active
  tab visible, panel order atlas/console/watch/machine/registry/
  trace/analyzer, machine panel sections, default tab by atlas-pack
  presence, status headline values, 30rem/15rem/14rem floors,
  overlay on narrow viewport, per-panel density, phone sheet states,
  undock memory, shortcut set and focus rule.
- speed details: rates 0.25/0.5/1/2/4/8, hold and toggle
  fast-forward, audio pitch/drop/mute choice, global keyboard map
  with per-system overrides, physical positions, conflict
  warn/swap/clear, reserved devtools keys.
- analyzer structure order beyond oz's scene/strings ruling:
  text, entities, changed regions, scene, strings, audio later.
  strings teach encoding, tilemap decode applies it live.
- reactive machine details: hook priority, cooldowns, budgets,
  no-progress detection, sentinel default, tiered callback payload,
  thinking degree names glance/reflect/deep, bounded thinking
  retention, append-only machine log across rewind/branch.
- semantic slug for this feature set:
  `devtools-input-and-reactive-atlas`, tacitus's naming choice under
  oz's semantic-slug rule.

## status

- reactive machine core done 2027-01-02, corebump `0bf4e3a`, 528/528; callbacks/input-procedures now unblocked on machine core.

- analyzer strings done 2027-01-02, loop lane tx-04ca522439e1,
  corebump 65c54dc, 526/526, dev pill corebump-fzkud5 a83f184.
  all five analyzer specs done.

- analyzer scene classification done 2027-01-02, corebump `a83f184`,
  530/530, evidence in done spec. tx tx-8af4f7ae0e13.

- plain-language accuracy done 2027-01-01 parallel lane, corebump `372594e`, 491/491, dev pill `corebump-unpbsp 372594e`.

- speed/keyboard done 2027-01-01 parallel lane, corebump `2acf34f`, 500/500, dev pill `corebump-dvuj57 2acf34f`; reactive machine core unblocked.

- analyzer text decode done 2027-01-01 parallel lane, corebump `40ad909`, 497/497; scene and strings unblocked.

- analyzer changed regions done 2027-01-01 parallel loop lane tx-03d79d54fb2f, corebump c086a6d, evidence in done spec.
- analyzer entities done 2027-01-01 parallel lane tx tx-6215eeecdc51, corebump `9756f05`, evidence in done spec.

- devtools workspace done 2027-01-01 loop pass 1 (first full
  proposed→pending→done cycle): corebump `e749aa3`, 490/490 tests,
  dev pill `corebump-am76zr e749aa3`, spec moved pending → done with
  acceptance evidence.

- plain-language accuracy ratified by oz 2027-01-01 22:59 cst, small variant only; feature seq complete, all discrete specs pending.

- reactive hypothesis/promotion ratified by oz 2027-01-01 22:58 cst with reviewer/gate recording; all six reactive specs now pending.

- reactive thinking/watching ratified by oz 2027-01-01 22:58 cst with degree/allowance recording amendment.

- reactive field guide ratified by oz 2027-01-01 22:58 cst with relevance-fixture amendment.

- reactive input/procedures/events ratified by oz 2027-01-01 22:57
  cst with failure-kind distinction; oz noted events are also
  atlas-encoded and exploration starts with no notion of any.

- reactive callbacks ratified by oz 2027-01-01 22:56 cst with payload bounds/truncation-label amendment.

- reactive machine core ratified by oz 2027-01-01 22:55 cst with
  sandbox refusal acceptance amendment.

- reactive atlas machine split 2027-01-01 into six discrete specs
  under `reactive/`, feature-set inside the feature-set, following
  the analyzer split pattern; oz ruled split then seq.

- analyzer ↔ atlas loop and entry-state/attempt-ledger model ruled
  by oz 2027-01-01 22:53 cst as amendment for now: unverified /
  provisional / verified / refuted-stale, attempts success and
  failure as provenance, per-consumer trust weighting. written into
  parent spec, analyzer index, and pending analyzer specs.

- analyzer strings ratified by oz 2027-01-01 22:50 cst, decoded
  text holder-local only; all five analyzer specs now pending.
  oz noted analyzer outputs can also be atlas content: build base
  notion, fill atlas, use filled atlas to fill atlas more
  effectively. loop amendment proposed, not yet ruled.

- analyzer scene classification ratified by oz 2027-01-01 22:49 cst
  with extensible taxonomy; blocked on its three analyzer
  dependencies.

- analyzer changed regions ratified by oz 2027-01-01 22:48 cst with
  starter taxonomy amendment; labels extensible, unknown preferred
  over forced classification.

- analyzer entities ratified by oz 2027-01-01 22:47 cst as
  snapshot-only with aspirations for stable-within-scene handles;
  aspiration recorded, not acceptance.

- analyzer text decode ratified by oz 2027-01-01 22:46 cst after
  c&c, moved proposed → pending; mapping discovery explicitly owned
  by strings spec, text decode applies/verifies.

- live analyzer split by oz ruling 2027-01-01 22:43 cst into five
  discrete specs under `analyzer/`, a feature-set inside the
  feature-set: text decode, entities, changed regions, scene
  classification, strings.

- speed and keyboard input ratified by oz 2027-01-01 22:41 cst,
  moved proposed → pending with session-only speed rate amendment;
  audio mode and keyboard maps persist, rate resets to 1 on load.

- devtools workspace ratified by oz 2027-01-01 22:40 cst, moved
  proposed → pending with tacitus inventory-first amendment accepted
  in the same ruling.

draft for oz review. not ratified, not build authorization. the
devtools no-rom session defect was separately exempted by oz and
fixed/deployed on dev at `a823acd` before this draft was written;
the devtools spec carries the invariant and regression acceptance, not a
request to rebuild it.

- console repl design input (oz, 2027-01-01 23:42 cst, for later
  design pass, not build authorization): follow previous dsl
  environment pattern in repl; input not plain text field, no run
  button, enter submits, repl line takes entire width, output and
  input same container like devtools/any repl, bounded height;
  export/log-file/clear outside repl element; borders/buttons themed
  or styled, buttons ruin immersion. design pass with mockups not
  yet done; this is input for that pass. devtools attach defect
  createIndexedDbTraceArchive is immediate concern, defect lane
  tx-74a515fb9ac5.
- clarification (oz, 2027-01-01 23:47 cst): dsl environment pattern
  means autocomplete, suggestions, highlighting, etc. in the repl.
- script editor tab input (oz, 2027-01-01 23:48 cst, design pass):
  devtools tab with textarea like dsl editors (autocomplete,
  suggestions, highlighting) for building multistep scripts and
  saving them.
- mobile repl run affordance (oz, 2027-01-01 23:50 cst, design
  pass): small run icon embedded in same row/area as input, like
  hardchats send — nonexistent/grayed when nothing can be sent,
  appears once input present; tap registry item to insert, tap send
  to run. later maybe visual programming environment for logic
  flows, precedents puredata/unity visual programming, scratch,
  gamemaker gml (oz knows neither puredata nor unity well).
- visual programming environment is a plugin, not built-in feature
  (oz, 2027-01-01 23:51 cst).
- spectator-feedback seq (oz, 2027-01-02): watch reactive machine
  first-class on spectator substrate; server baseline roms,
  spectators branch hypotheses, branch-off-llm option, framebuffer
  plus state access branches; NIM liberal limits shrink quota
  concerns; human feedback elicited/provided in session, none of it
  applies with no human in loop; integrate casuconsulto auth so oz
  sessions identified as oz. tabled: miniature atlas model, this
  mechanism as realtime RLHF. proposed spec written after seq.
- callbacks lane done 2027-01-02 corebump f8b2697 552/552, tx tx-ecc1eb311692; field-guide unblocked.
- input/procedures/events done 2027-01-02: corebump `0047883`,
  557/557, dev pill `corebump-uuykxl 0047883`. events start none,
  atlas-encoded claims; timing failures on profile not claim ledger.
- field guide done 2027-01-02: corebump `874132c`, 568/568, relevance fixture, sync-back process lesson not atlas fact. thinking-watching + hypothesis-promotion unblocked (machine core/callbacks/field guide done).
- hypothesis promotion done 2027-01-02 corebump `351694b`, tx tx-76c448a0e8ba, reviewer recording evidence in done spec.
- thinking-watching done 2027-01-02: degree allowance/spent
  recording, caveman-ultra compressed ledger, derived narration,
  watchable recorded run with honest horizon; corebump `7973980`,
  574/574, dev pill `corebump-mehiyi`. eyeball: watching machine
  learn compelling or not.
- spectator-feedback attempt 2027-01-02: hub/branch/spawn/feedback/
  scope matrix built corebump 8ab2522 586/586; spec stays pending,
  live casuconsulto oidc client registration + host session is oz
  web-tap blocker, synthetic claims not claimed as live login.
- diagnostic plain language (oz, 2027-01-02 01:35 cst, design
  pass): dense diagnostic line q/pc/ie/if/lcdc/ly/dot/mode/vbk/
  svbk/hdma/bgpal/frame counts is meaningless gibberish as primary
  display. information may exist/display, but debug output format
  belongs in debug menu's debug menu, not debug menu itself.
  plain-language first, raw registers drill-down.
- spectator-feedback done 2027-01-02: live identity display oz human scopes *:*; shell spectate tab gated controls; corebump 8754cfb 597/597.
- reactive operator routing (oz, 2027-01-02 01:55 cst): use 343
  harness for routing; whole point is all inference goes through it.
