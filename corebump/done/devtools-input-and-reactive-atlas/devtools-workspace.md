# corebump — devtools workspace

parent project spec: `../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`.
provenance: `../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done, implemented 2027-01-01 loop pass 1. ratified by oz 2027-01-01 with inventory-first amendment.

dependencies: parent platform spec; existing tools/console and atlas surfaces. no dependency on speed, analyzer, or reactive machine specs.

## goal

devtools is a workspace a person can live in while a game runs:
understand the machine in game terms where an atlas pack exists,
inspect raw machine state where it does not, act through the console,
and never fight the chrome. chrome devtools is the behavioral
reference for tab overflow, reorder, density, and resize behavior,
not a visual skin to copy.

## behavior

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

## state

persisted locally: tab order, active tab, anchor, panel sizes,
undock size, phone sheet state where meaningful. session state is
derived from the runtime and is never persisted as a stale claim.

## edge and failure cases

- loaded runtime plus missing/stale tool session: self-sync, never
  no-rom.
- panel render throws: status remains truthful, error named, other
  panels remain usable.
- narrow viewport: overlay, do not squeeze below floors.
- popup blocked: named fallback, session remains in-page.
- keyboard focus ambiguous: visible focus badge/state decides key
  routing; no silent double-routing to game and devtools.

## expectations

- inventory first: existing devtools behavior is inventoried against every criterion below before implementation; only the delta is built, working chrome is not rebuilt.

- a fresh implementer can build this spec without loading the speed, analyzer, or reactive-machine specs.
- panel state never claims no rom while a runtime is loaded.
- subjective livability is oz eyeball residue, named separately from objective criteria.

## acceptance

- inventory document lists each criterion as already-passing, partial, or missing, with evidence pointers; implementation scope is the partial/missing delta only.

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

## acceptance evidence (loop pass 1, 2027-01-01)

- inventory: `docs/devtools-workspace-inventory.md` in corebump repo,
  each criterion passing/partial/missing against `ba98a4d`; only the
  partial/missing delta built. session-sync passing verified, not redone.
- built: tab order atlas/console/watch/machine/registry/trace/analyzer,
  machine panel sections, one-row tabs with desktop overflow menu and
  mobile horizontal scroll, drag reorder persisted, default tab atlas
  with pack / machine without (phone registry-first), sticky status with
  media hash + atlas headline, side floor 30rem overlay, undock size
  persisted, watch curated distinct from atlas.
- tests: targeted console/keyboard/mobile 23/23; full suite 490/490;
  bundle written, manifest check passed.
- corebump commit `e749aa3` pushed main. dev deployed, pill verified
  `◆ dev · corebump-am76zr e749aa3` at corebump.dev.casuconsulto.click;
  canonical placeholder untouched. deploy driver token check 404 is the
  known placeholder defect; pill commit is the live evidence.
- oz eyeball residue: whether the workspace feels livable during real
  play on desktop and phone; tab overflow/reorder feel, machine panel
  usefulness, default-tab behavior on pack/no-pack games.
