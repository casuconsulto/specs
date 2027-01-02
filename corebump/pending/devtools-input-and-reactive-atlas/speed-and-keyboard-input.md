# corebump — speed and keyboard input

parent project spec: `../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`.
provenance: `../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: pending, ratified by oz 2027-01-01 with session-only speed rate. awaiting work; unblocked.

dependencies: `../../done/devtools-input-and-reactive-atlas/devtools-workspace.md` (done loop pass 1) for focus routing and shortcut reservation; existing cockpit/devtools/repl controls for the inventory. no dependency on analyzer or reactive machine specs.

## goal

familiar emulator controls without duplicating what already exists:
fast-forward, slow down, speed up, rewind, and frame step, plus a
keyboard remapping surface oz can verify with the hardware he has.
gamepad remapping waits until it can be confirmed and experimented
with directly.

## behavior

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
  focus routing from the devtools workspace spec decides whether a key is a game key,
  a devtools shortcut, or text entry.

## state

persisted locally: global keyboard map, per-system overrides, and
audio-at-speed mode. speed rate is session-only and resets to 1 on
load; reopening a game never inherits a prior fast-forward rate. speed and mappings are shell state; they
are not written into core snapshots or replay input frames.

## edge and failure cases

- key conflict: warn before commit; no silent double-binding.
- per-system override removed: action falls back to global mapping.
- fast-forward during netplay without session agreement: refused or
  held to agreed rate, named either way.
- rewind before retention horizon: named refusal with horizon, not
  a silent no-op.
- audio mode unavailable on a platform: named fallback, speed still
  works.

## expectations

- inventory precedes implementation; buried controls are surfaced, not duplicated.
- speed changes wall-clock scheduling only and never changes replay semantics.
- keyboard scope is verifiable with hardware oz has; gamepad waits.

## acceptance

- inventory document lists every existing speed/rewind/step control
  and its surface before implementation begins; new work references
  it instead of duplicating controls.
- scheduler tests prove each rate runs the expected quanta per wall
  interval and replay hashes are rate-independent.
- speed-rate test proves rate resets to 1 on load while audio-at-speed mode persists.
- remap tests cover global, per-system override, inheritance, reset,
  conflict warn/swap/clear, reserved keys, and persistence.
- rewind/step tests cover pause invariant and retention refusal.
- oz eyeball residue: zsnes-like feel, audio mode preference, and
  whether defaults suit his keyboard.
