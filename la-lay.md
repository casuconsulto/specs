# la.lay — generalized overlay layer

provenance: `spec-provenance/la-lay-provenance.md`.

status: spec, 2026-12-25. slice 1 shipped (snapshot
456), slice 2 (pinning + dim layer) shipped
2026-12-26; slice 3 (canvas) not yet built.
la.lay is a casu-deck module that hosts overlay elements
from other casu-deck modules over borderless/windowed
games. first tenant: la.lay:irc.

provenance: [provenance/la-lay.provenance.md](provenance/la-lay.provenance.md)

## shape

- la.lay is the host, not a tenant. it owns the overlay
  window, summon/dismiss, focus handoff, tenant switcher,
  element placement, and per-element geometry/opacity
  persistence. it owns no tenant content.
- a tenant is an existing la.<module> that registers one
  or more overlay elements. la.lay:<mod> names the hosting
  relationship, not a fork and not a new module: the code,
  state, commands, and settings stay in la.<mod>.
- the unit of the contract is the element, not the tenant.
  a tenant may register several elements (a full pane now,
  a badge or strip later), each independently placeable
  and pinnable.
- slice 1 is a single pane with a tenant tab switcher.
  the eventual layout mode is a canvas: multiple elements
  placed freely, some pinned visible while the overlay is
  closed. the element contract is designed for canvas
  from day one; single-pane is a layout mode, not the
  model.
- borderless/windowed only. no graphics injection, no
  hooking into game processes. exclusive fullscreen
  covers the overlay; la.lay hides rather than fights
  when fullscreen is detected, same as la.pet.
- closed means invisible, except elements the user has
  deliberately pinned. no idle peek, no ambient strip
  by default.

non-goals: exclusive-fullscreen support, injection,
interactive pinned elements (see pinning), per-game
profiles, streaming-aware hiding. each may be revisited
as its own slice; none is load-bearing for slice 1.

## element contract

parallel to how modules already register windows with
the shell (`RegisterWindow` + `ModuleWindowDescriptor`
in `wpf/CasuDeck.Contracts/Contracts.cs`):

- a module optionally registers overlay elements with the
  host context during Initialize. registration declares:
  element id (`irc.full`), tenant module id, title,
  surface factory, preferred size and anchor, whether
  the element is pinnable, and where keyboard focus lands
  on summon (a focus callback, not a control reference
  the host reaches into).
- the surface is handed over as an object, same as
  windows today: contracts carries no WPF reference.
  the surface must tolerate being hosted at sizes other
  than its preferred size and being created before it
  is ever shown.
- lifecycle callbacks: summoned, dismissed, pinned,
  unpinned, and drain. a tenant uses these to start/stop
  rendering work; it does not use them to connect or
  disconnect its underlying session, which lives
  independent of any host surface.
- the shell aggregates element registrations the way it
  aggregates the command registry snapshot lent to
  la.palette, and lends that snapshot to la.lay. la.lay
  never references a tenant assembly directly.
- hot-swap: when a tenant generation drains, its
  elements unregister and their surfaces are removed
  from the overlay before the next generation activates.
  la.lay falls back to another tenant or an empty state;
  it never holds a surface from a drained generation.
  the same applies in reverse: la.lay draining leaves
  tenants and their other surfaces untouched.
- tenant commands and settings rows are declared by the
  tenant module exactly as today. la.lay adds no second
  settings surface for tenant content.
- extension test: adding a new tenant (la.lay:playa,
  la.lay:midi, ...) touches zero la.lay files. if it
  touches la.lay, the contract has failed and the fix
  goes in the contract, not in a special case.

## overlay window and states

la.lay registers its window with the shell like every
module window, so topmost policy, the passkey-ceremony
topmost drop, and fullscreen tracking come from the
shell. on top of that:

- hidden from alt-tab and taskbar, always. it is not a
  window the user alt-tabs to; the hotkey is the way in.
- closed: window hidden. pinned elements, if any, render
  in a separate click-through layer (pinning, below).
  nothing takes focus, nothing eats clicks.
- summoned: pane visible and interactive, tenant tabs
  at the top, focus lands in the tenant per its focus
  callback. summon lands on the last tenant used,
  persisted across restarts. a dim layer darkens the
  pane display's monitor bounds underneath the pane
  while overlay mode is on, so overlay-on reads at a
  glance over a game; click-through, never activates,
  `[lay] dim_opacity` (default 0.45, 0 disables).
  pinned windows hide while overlay mode is on and
  return on dismiss. other displays are not dimmed.
- host policy: la.pet and its toy hide while overlay
  mode is on. the shell publishes overlay-mode state
  (summoned/dismissed) like ceremony/fullscreen state
  and la.pet reacts; la.lay never reaches into la.pet.
  seam owned by the casu-deck lane, not built with
  slice 2.
- not modal, and focus loss dismisses: clicks outside
  the pane reach the game — never intercepted, never
  swallowed, no mouse hook — and the resulting focus
  change exits overlay mode. alt-tab away dismisses
  the same way. tenant-owned focus is not outside:
  tenant popups, tenant child windows, tenant dialogs,
  and a passkey ceremony on the tenant's behalf keep
  the pane up. dismiss ends overlay mode only; pinned
  elements stay visible through it.
- dismiss: the overlay hotkey toggles from anywhere.
  esc dismisses only while the overlay has focus, and
  tenant-local esc layers win first (popup, then search,
  then dismiss — the la.irc layering is the model).
  no global esc swallow: the game's own esc is never
  stolen. esc/hotkey dismiss returns focus to the
  window that had it before summon, when that window
  still exists; focus-loss dismiss never yanks focus
  back, it is already where the user clicked.
- notifications follow the existing deck rule: they
  queue rather than paint over a fullscreen game.
  pinned elements are the user's deliberate exception
  for their own content, nothing else's.

## commands and keys

- la.lay declares commands in the one registry:
  `lay.toggle`, `lay.next-tenant`, `lay.prev-tenant`,
  `lay.pin-toggle`, `lay.unpin-all`, and one
  `lay.<tenant>` per registered tenant,
  generated from the element snapshot, so a new tenant
  gets its command without la.lay code changes.
- chords are not la.lay's to handle. la.keys owns
  RegisterHotKey and lifecycle; the shell owns bind
  resolution, defaults, ini overrides, and palette
  rebind rows. modules declare actions, never chords.
- default chord for `lay.toggle`: ctrl+alt+win+t, added
  as a row in the central defaults table
  (`wpf/Laplaya.Core/Keybinds.cs`). ctrl+alt+win+l is
  library. rebindable in the palette like every command.
- tenant-local keys (la.irc panel navigation and the
  rest) stay local to the focused surface, in the
  overlay exactly as in the slide-out. they are never
  global binds.

## customization

- per-element geometry (anchor, offset, size) and
  opacity persist in ini under `[lay.<tenant>.<element>]`,
  written by la.lay, read at summon. drag and resize
  while summoned update the same keys.
- theme follows the deck theme; the overlay does not
  carry its own palette. opacity is the one overlay-
  specific visual knob, per element.
- la.lay settings rows cover overlay behavior only
  (default opacity, dim opacity, summon behavior).
  tenant settings stay in the tenant's existing rows.

## la.lay:irc and the surface extraction

la.irc today is a `Window` subclass with the bouncer
client, state, and rendering fused into it
(`modules/la.irc/IrcWindow*.cs`). a window cannot be
embedded in another window, so slice 1 includes the
extraction:

- `IrcSurface`: the renderable control, hostable in the
  slide-out window and in la.lay. the slide-out becomes
  a thin host around it; behavior there does not change.
- shared session and state live outside any surface:
  one bouncer client, one conversation state, regardless
  of how many surfaces exist. draft, caret, scroll, and
  selection are shared state, so moving between slide-out
  and overlay does not lose the user's place.
- separate surface instances per host, bound to the
  shared state. a control is never reparented between
  hosts and never has two parents.
- anything needing a window handle (passkey login)
  takes it from the hosting window through the host
  context, not from a surface-owned window.
- hot-swap snapshot continuity (open state, scroll,
  draft, selection, geometry) covers the overlay
  surface the same way it covers the slide-out today.

## slices

1. host + contract + la.lay:irc, single pane.
   la.lay module (window, states, switcher, commands,
   ini persistence), element registration in the host
   contract and shell aggregation, la.irc surface
   extraction, `lay.toggle` default chord. pinning and
   canvas are contract-shaped but not shipped.
2. pinning + dim layer (shipped 2026-12-26). pinned
   elements render click-through while the overlay is
   closed: pure display, never focus, never eat a
   click, separate surface instance over tenant shared
   state at the element's persisted geometry (full
   surface; no compact mode). pin toggle is obvious
   in the pane header (words + weight + underline,
   never color alone), tab label carries `(pinned)`,
   `lay.pin-toggle`/`lay.unpin-all` in the palette.
   pinned state persists per element and restores at
   activate; tenant drain removes the pinned surface,
   pin survives in ini for the next generation.
   a pinned element is visible on stream if the game
   is streamed; pinning is a deliberate per-element
   choice and the ui says so where the choice is made.
   dim layer per overlay-states above.
3. canvas. free placement of multiple elements while
   summoned, z-order, per-element geometry already
   persisted from slice 1. tab switcher remains for
   tenants not placed on the canvas.

later tenants are their own slices in their own lanes,
against the extension test above.

## acceptance

- contract tests: element registration/unregistration,
  drain of a tenant generation removes its surfaces,
  drain of la.lay leaves tenants running, generated
  `lay.<tenant>` commands track the snapshot.
- a fake second tenant in tests registers, appears in
  the switcher, summons, and drains with zero la.lay
  changes. this is the extension test, kept as a test.
- la.irc slide-out behavior unchanged after extraction:
  existing tests green, snapshot continuity intact.
- device checks owed on the lenovo, named as owed until
  done: summon over a borderless game, focus lands in
  composer, type and send, esc dismiss returns focus to
  the game, hotkey toggle from in-game, click outside
  pane reaches the game and overlay hides, alt-tab
  away hides, tenant popup/dialog does not dismiss,
  alt-tab does not list the overlay,
  exclusive fullscreen hides it, passkey ceremony is
  not covered by it, last-tenant persistence across a
  deck restart, pin irc and dismiss with the pin
  staying click-through over the game, unpin from
  pane and palette, dim visible under the pane with
  outside clicks still landing and dismissing.

## lanes

- la.lay chat owns this spec and the la.lay module.
- la.irc lane owns the surface extraction; it is a
  refactor of la.irc with la.lay as a consumer, not
  la.lay reaching into la.irc internals.
- casu-deck lane owns host-contract registration and
  shell aggregation, and the defaults-table chord row.
- la.keys needs no change for slice 1: a press-only
  toggle bind is sufficient.

## open edges

- multi-monitor: which display the pane anchors to when
  the game is on another, and per-display geometry.
  slice 1 anchors to the focused window's display.
- dpi scaling differences between game and desktop.
- interactive pins, per-game profiles, streaming-aware
  hiding: deferred, named in non-goals.
- compact pinned rendering: decided against in
  slice 2 with irc.full in hand -- full surface at
  pinned geometry. revisit only if a tenant declares
  a compact mode.
- dim layer vs windows automatic-dnd heuristics: a
  monitor-covering topmost window can trip them
  (la.pet particle lesson). dim exists only while
  overlay mode is on; device check owed.
