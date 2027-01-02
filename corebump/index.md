# corebump — main spec

parent platform spec: `../corebump.md`.
provenance: `../spec-provenance/corebump-provenance.md`.

status: living overarching spec/index, 2027-01-01.

corebump is a libre, clean-room emulator platform: a web
shell/manager in the RetroArch shape, with clean-room javascript
cores as adapters. classic machines run deterministically in the
browser; anyone can build cores, tools, and control surfaces on top;
nothing is enclosed. cores are client-side and offline-capable, the
backend is optional, inspection/atlas data is layered and
provenance-tiered, and llm exploration is a first-class mechanism
rather than an afterthought.

this main spec summarizes the project and indexes its discrete specs
across three states. platform-wide rules remain in the parent
platform spec until split into discrete specs; feature detail lives
in the discrete specs, not duplicated here.

lifecycle: `proposed/` is being built up and is not build
authorization. ratified specs move to `pending/` awaiting work.
implemented specs move to `done/` after acceptance evidence passes.
feature sets are semantic-slug directories; each feature index
carries its dependency graph. after every major build, oz tests and
surfaces issues; the next build opens a new proposed feature
directory and works it in dependency order before implementation.

## proposed

feature index:
`proposed/devtools-input-and-reactive-atlas/index.md` — operator
workspace and llm exploration prosthesis, dependency graph included.

1. `proposed/devtools-input-and-reactive-atlas/analyzer/index.md`
   — analyzer feature-set index; all five discrete specs pending.
2. `proposed/devtools-input-and-reactive-atlas/reactive/index.md`
   — reactive feature-set index; all six discrete specs pending.
   verification, post-run atlas promotion, watchable thinking.
3. `proposed/devtools-input-and-reactive-atlas/plain-language-accuracy.md`
   — parked except a human-readable accuracy variant.

## pending

1. `pending/devtools-input-and-reactive-atlas/devtools-workspace.md`
   — ratified 2027-01-01 with inventory-first amendment; unblocked.
   session truth, chrome-behavior tabs, panels, minimum sizes,
   density, phone sheet, undock, shortcuts.

2. `pending/devtools-input-and-reactive-atlas/speed-and-keyboard-input.md`
   — ratified 2027-01-01, session-only speed rate; blocked on
   devtools workspace.

3. `pending/devtools-input-and-reactive-atlas/analyzer/text-decode.md`
   — ratified 2027-01-01, mapping discovery owned by strings;
   unblocked.

4. `pending/devtools-input-and-reactive-atlas/analyzer/entities.md`
   — ratified 2027-01-01 snapshot-only, stable-within-scene
   aspiration; unblocked.

5. `pending/devtools-input-and-reactive-atlas/analyzer/changed-regions.md`
   — ratified 2027-01-01 with starter taxonomy; unblocked.

6. `pending/devtools-input-and-reactive-atlas/analyzer/scene-classification.md`
   — ratified 2027-01-01 extensible taxonomy; blocked on text
   decode, entities, changed regions.

7. `pending/devtools-input-and-reactive-atlas/analyzer/strings.md`
   — ratified 2027-01-01, decoded text holder-local only; blocked
   on text decode.

8. `pending/devtools-input-and-reactive-atlas/reactive/machine-core.md`
   — ratified 2027-01-01 sandbox refusal tests; blocked on
   devtools and speed/keyboard.

9. `pending/devtools-input-and-reactive-atlas/reactive/callbacks.md`
   — ratified 2027-01-01 payload bounds; blocked on machine core
   and analyzer.

10. `pending/devtools-input-and-reactive-atlas/reactive/input-procedures-events.md`
    — ratified 2027-01-01 failure-kind distinction, events
    atlas-encoded; blocked.

11. `pending/devtools-input-and-reactive-atlas/reactive/field-guide.md`
    — with relevance fixture. awaiting work; blocked on machine core and callbacks.

12. `pending/devtools-input-and-reactive-atlas/reactive/thinking-watching.md`
    — ratified 2027-01-01 degree recording; blocked.

13. `pending/devtools-input-and-reactive-atlas/reactive/hypothesis-promotion.md`
    — ratified 2027-01-01 reviewer recording; blocked.

14. `pending/devtools-input-and-reactive-atlas/plain-language-accuracy.md`
    — ratified 2027-01-01 small variant only; unblocked.

see `pending/index.md`.

## done

1. `done/devtools-input-and-reactive-atlas/devtools-workspace.md`
   — loop pass 1 done 2027-01-01, commit `e749aa3`, dev pill
   `corebump-am76zr`.


none under this discipline yet. earlier slices are recorded in the
parent platform spec and roadmap; they move here only if backfilled
deliberately. see `done/index.md`.
