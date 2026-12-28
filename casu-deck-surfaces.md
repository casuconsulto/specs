# casu-deck — module surfaces and embedding

provenance: `spec-provenance/casu-deck-surfaces-provenance.md`.

status: spec, 2026-12-27; slices 1–2 built (contract
v20–v23, snapshots 520/534). tray customization
amended 2026-12-28, allocator slice built same day.
audit at casu-deck main `5e40d38`, contract v18.

provenance: [provenance/casu-deck-surfaces.provenance.md](provenance/casu-deck-surfaces.provenance.md)

related: [casu-deck-core-extraction.md](casu-deck-core-extraction.md)
(la.broker, move order; la.playa extraction is its
step 9), [la-lay.md](la-lay.md) (overlay hosting),
[casu-deck-supervisor.md](casu-deck-supervisor.md).

## law

- a module presents itself only through declared
  surfaces. every place a module appears — appbar,
  its own window, overlay, tray, palette, settings —
  is a surface it declares up front; the host
  allocates the place and renders the chrome around
  it, the module owns the content inside it.
- no module gets a bespoke seam into shell chrome.
  a shell partial, a hardcoded chip, a tray callback,
  or a context-menu entry that exists for one module
  is a defect with a named owner, same as domain code
  in core.
- la.playa is a module like any other. its primary
  surface is an appbar segment; it also presents its
  own window. nothing about the bar is player-shaped
  once this lands: the bar is a host that happens to
  have a player segment in it.
- absence is a rendering state, not an error state.
  a module that is down, draining, or never loaded
  leaves no dead chrome behind: its surfaces
  collapse, and the surfaces that remain reflow.
- the shell is also a surface provider. shell-owned
  segments (grip, download progress, daemon status)
  declare through the same allocator as module
  segments, under the `shell.` prefix, so ordering,
  collapse, and theming have one mechanism, not two.
- the tray menu is customizable exactly like the
  appbar. every tray item a module, the shell, or
  the supervisor exposes can be reordered, hidden,
  and pinned by the user; declared priority is only
  the default order. one menu, one persisted pref
  set, however many renderers draw it.

## what exists today

the declaration habit is half-built. commands and
settings rows are declared data read before
activation; windows and overlay elements register at
runtime; everything in the bar and the tray is
hardcoded shell chrome with per-module wiring.

declared, host-allocated already:

- palette commands: `ModuleCommandDescriptor`
  (`wpf/CasuDeck.Contracts/Contracts.cs:391`),
  declared on `ICasuModule.Commands`, folded into the
  one registry at cutover
  (`ModuleHost.PublishCommandSetsLocked`). declared
  commands of a dead module stay listed and dispatch
  names the dead module
  (`CommandRegistry.DeclaredModuleCommands`).
- settings rows: `ModuleSettingsRowDescriptor`
  (`Contracts.cs:407`) on `ICasuModule.SettingsRows`,
  validated by the host, rendered by la.options as a
  left rail of group pages with search across groups
  (`modules/la.options/OptionsWindow.SettingsPages.cs`).
  most modules still derive their rows from the
  core `OptionsRegistry` (1,742 lines) instead of
  declaring their own; core-extraction step 8 moves
  that.
- module windows: `RegisterWindow` +
  `ModuleWindowDescriptor` (`Contracts.cs:432`:
  key, title, default-pinned, hide-on-fullscreen,
  click-through), 24 registration sites across the
  17 in-repo modules. the shell owns topmost policy,
  the passkey-ceremony topmost drop, fullscreen
  tracking, pin chrome, and geometry persistence
  (`ModuleWindowRegistry`, `wpf/Hub/WindowPin.cs`);
  the module owns the window. only la.pet's main
  window sets hide-on-fullscreen today
  (`modules/la.pet/PetWindow.cs:402`); its particle
  and toy windows do not, and no surface can hide
  when the la.lay overlay is summoned — that seam
  does not exist.
- overlay elements: contract v17
  `RegisterOverlayElement` + `OverlayElementDescriptor`
  (`Contracts.cs:484`), the closest thing to this
  spec already shipped. id is `<tenant>.<element>`,
  the shell stamps tenant identity and generation,
  aggregates active generations into the snapshot
  la.lay hosts, and force-unregisters at drain so a
  dead generation cannot pin itself. one tenant so
  far: la.irc (`irc.full`).
- toasts: contract v14. any module raises through
  `ShowToast(title, body, route, kind)`; la.toasts
  owns the stack; click dispatch is by route string
  shell-side, so a toast survives both the raising
  module's swap and the toasts swap. routes are
  stringly convention (`approval:<id>:queue|card`,
  `irc:<conversation>`, `screenshot:<url>`,
  `copy:<text>`), declared nowhere.
- bar action buttons: the one user-ordered surface.
  `[bar] buttons` csv of registry command ids renders
  the action cluster (`wpf/MainWindow.Bar.cs`),
  ctrl+drag reorders and persists, labels and
  tooltips come from the registry, click dispatches
  the command. approvals is always visible with its
  pending count overlaid on the label.

hardcoded, per-module, to be subsumed:

- the bar itself is the player. `MainWindow.xaml`
  lays out grip, transport, now-playing info
  (status dot, title, subtitle, seek progress,
  download bars), station toggle, volume, cast
  panel, action panel as fixed grid columns;
  `ApplyLayout` (`wpf/MainWindow.xaml.cs:1396`)
  re-lays the same seven panels as rows for the
  vertical strip and restyles each one by hand
  (title max-width and wrapping, slider orientation,
  margins). panel order is a hardcoded array with a
  comment recording the ruling behind it. there is
  no segment concept to allocate.
- status chips: `SetStatusChip` on the host context
  (`Contracts.cs:1693`) looks general and is not —
  the shell implementation drops every id except
  `pet-keyboard` (`wpf/MainWindow.Modules.cs:184`),
  which drives one hardcoded `KeyboardChip` button.
  the cast chip beside it is a second hardcoded
  button whose label and tooltip the shell rewrites
  from the status poll (`MainWindow.xaml.cs:652`,
  `wpf/MainWindow.Cast.cs`); la.cast owns the window
  but not its bar presence.
- download bars render inside the player's info
  panel (`DownloadBarsPanel`, `RenderDownloadBars`)
  although the state is the shell update service's
  (`DownloadBarsState`, `wpf/Laplaya.Core/Hub/Update.cs:482`).
  shell chrome is squatting in player layout because
  there is nowhere else declared to put it.
- the approvals badge is a bespoke seam:
  `SetApprovalsBadge` on the host context drives the
  bar button overlay and the tray icon badge
  (`wpf/Services/Hub/TrayService.cs:247`). one
  module, one method, two chrome sites.
- the tray menu is a hardcoded callback table
  (`TrayService.Callbacks`, ~25 actions: search,
  queue, library, pond, eq, irc, pet, screenshots,
  approvals, daemon start/stop, kill player) built
  once in the shell. module items (pet checked
  state, screenshots pause, approvals count) are
  special-cased with opening handlers. a module
  cannot contribute, order, or withdraw an item.
- the bar context menu is likewise hardcoded xaml
  (`MainWindow.xaml:14`): search, queue, playlists,
  library, pond, eq, keybinds, options, logs, audit,
  anchor, appbar, daemon, hide, quit, kill player —
  mostly player and shell entries, none declared.
- the toast-absence fallback flashes the appbar
  subtitle (`FlashSubtitle`,
  `wpf/MainWindow.Toasts.cs:225`) — shell status
  borrowing the player's subtitle line. when the
  player is a module and absent, that line is gone;
  the fallback needs a shell-owned home.
- settings pages are rows only. a module needing a
  custom page (an editor, a preview) has no
  declaration: pet settings live as a tab in the
  themes window with a pointer page in la.options,
  and `PetActionWeightsEditor` is link-compiled into
  both la.options and la.themes. custom settings
  content currently means living in someone else's
  window.
- the queue slideout is a panel inside the bar
  window (`wpf/MainWindow.Queue.cs`), expanding
  inward with the appbar reservation held at strip
  size. it is player surface attached to the bar —
  a real embedding shape with no name in any
  contract.

## the model

one descriptor type, declared on the module beside
`Commands` and `SettingsRows`, read at stage time
before anything is visible:

```
ICasuModule.Surfaces : IReadOnlyList<SurfaceDescriptor>

SurfaceDescriptor
  Id            "<module-short>.<surface>"  playa.transport
  Kind          appbar-segment | window |
                overlay-element | tray-item |
                palette-commands | settings-page |
                status-chip | toast-route
  Title         human label, lowercase
  Zone          appbar only: leading | primary |
                trailing | actions
  Priority      ordering weight within the zone
  MinSize       smallest size the content accepts
  PreferredSize size it wants when space allows
  Collapse      steps it can shrink through:
                full -> compact -> icon -> hidden
  Visibility    always | when-active | on-demand
  HidePolicy    never | on-fullscreen |
                on-overlay | on-fullscreen-or-overlay
  CreateSurface () -> content, as object; called on
                the ui thread, per host instance
  OnShown / OnHidden / OnOrientationChanged /
  OnDrain       lifecycle callbacks, ui thread,
                must not block
```

rules of the declaration:

- ids are prefixed by the declaring module's short
  name; the host refuses ids outside the prefix by
  name, as overlay registration already does. two
  modules can never collide or squat, and a surface
  id is stable across generations — it is the key
  for persisted order, geometry, pin, and visibility.
- the static part of the declaration (id, kind,
  title, zone) is mirrored in `module.json`, and the
  host refuses a generation whose code and manifest
  disagree, by name, before cutover — the
  dependencies precedent (contract v16). the mirror
  is what lets the host name a module's surfaces in
  diagnostics, palette, and tray before any module
  code runs, and after a load failure. factories and
  callbacks exist only in code.
- declaring a surface kind the host does not know,
  or a surface on a contract version too old to host
  it, refuses the generation by name at the manifest
  gate. a module never loads and silently never
  surfaces. contract version bumps once for this
  spec's first slice; later kinds ride the same
  gate.
- content crosses as `object`, contracts keeps no
  wpf reference, and a control instance belongs to
  one host: a module with the same content in its
  window and in the overlay creates two instances,
  never reparents one. (overlay elements already
  rule this; it becomes universal.)
- the host owns chrome: allocation, ordering,
  collapse, pin/topmost/ceremony policy, geometry
  and order persistence, focus handoff, tray menu
  construction, options rail entry, palette
  listing. the module owns content, meaning, and
  what a click does. a surface callback that throws
  is named in the log and the surface collapses;
  it never takes the host down with it.

what each kind means:

- **appbar-segment**: a cell in the bar. the host
  places it in its zone, in priority order modified
  by user order (below), horizontal or vertical
  with the strip. the module supplies content for
  both orientations or declares the segment
  horizontal-only / vertical-only, in which case it
  collapses in the other orientation rather than
  rendering wrong. a segment may declare an attached
  expanding panel (the queue slideout shape): the
  host grows the bar window inward, holds the
  appbar reservation at strip size, and restores the
  strip exactly on close.
- **window**: the module's own window, today's
  `RegisterWindow` with the descriptor folded into
  the surface declaration. default-pinned,
  click-through, and hide policy carry over;
  geometry and pin persist by surface id in
  `[windows]`, as now. a window surface is created
  lazily on first show unless declared eager (pet,
  toasts). declaring a window does not open it.
- **overlay-element**: contract v17 unchanged in
  behavior; the descriptor becomes a surface kind so
  one declaration site lists everything a module
  presents. la.lay remains the host, never a tenant.
- **tray-item**: one menu item (or one submenu) in
  the tray menu, with label, optional checked-state
  probe, and a command action to dispatch. the host
  builds the menu from declarations each time it
  opens, so checked state and counts are read live,
  not special-cased. a tray badge (count drawn on
  the icon, count in the tooltip) is a tray-item
  field, not a bespoke seam: exactly one surface
  may claim the badge at a time, by priority, and
  the claim is visible in diagnostics.
- **palette-commands**: today's `Commands`,
  unchanged in shape, listed as a surface so the
  declaration is complete. dispatch, keybinds, and
  the dead-module naming rule stay as they are.
- **settings-page**: a page in the la.options left
  rail. the common case is rows: the module's
  `SettingsRows` render on its page, grouped and
  searchable as now. a module may instead (or also)
  declare custom page content — an editor or preview
  hosted in the rail pane — which is how pet
  settings stop living in the themes window. the
  host owns the rail, search, and row persistence;
  custom content owns itself and saves through the
  ini seam.
- **status-chip**: a small labeled button in the
  bar's chip row, set and cleared at runtime
  (`SetStatusChip` generalized: any declared chip
  id, host renders it, click dispatches the declared
  action or opens the declared settings page). a
  chip is an appbar segment with visibility
  when-active; it is its own kind because its
  content is a label the host renders, not a control
  the module supplies.
- **toast-route**: a declared route prefix the
  module answers for. raising stays `ShowToast`;
  declaring the route makes click dispatch a
  registry lookup instead of string convention, and
  an undeclared route is refused at raise time by
  name rather than dying silently at click time.

## ordering, sizing, collapse

the bar is finite and every module will want it.
allocation is explicit:

- zones, left to right in a horizontal bar (top to
  bottom in a vertical strip): `leading` (grip and
  shell identity), `primary` (the flexible middle;
  exactly the segments that declare themselves
  flexible share the slack), `trailing` (station,
  volume, chips), `actions` (user-ordered command
  buttons). within a zone, declared priority orders;
  ties break by module id, then surface id — never
  by load order, which changes across swaps.
- user order beats declared priority. ctrl+drag on
  the bar reorders segments and action buttons in
  one gesture, persisted by surface id in `[bar]`
  (the buttons csv generalizes to a segment order
  list). a surface the user has never moved keeps
  its declared place relative to moved neighbors.
  user order survives module absence: a returning
  segment re-enters where the user left it.
- nothing is clipped. when the bar cannot fit every
  visible segment at minimum size, segments collapse
  through their declared steps, lowest priority
  first (user-pinned segments collapse last), and a
  segment with no steps left hides into an overflow
  affordance that names what is hidden and can open
  it. text truncates with ellipsis only where the
  segment declares itself truncatable; controls
  never half-render. the vertical strip is the same
  allocator rotated: width is the scarce axis, the
  collapse steps are the segment's vertical forms.
- windows refuse to shrink below content minimum.
  the declared minimum size is enforced by the host
  as the window's floor and respected by geometry
  restore clamping, so a restored or resized window
  never opens with its content cut off. a module
  that needs a smaller window declares smaller
  content, not a smaller floor.
- appbar strip reservation is the host's: segments
  never change the reserved size. an expanding
  panel overlays inward and closing restores the
  strip exactly — the queue slideout's current
  behavior, generalized.

## tray customization

the tray menu is an allocator host like the bar,
with three user controls over every declared
tray-item, whoever declared it:

- **order.** `[tray] item_order`, csv of surface
  ids. user order beats declared priority; an item
  the user never moved keeps its declared place
  relative to moved neighbors — the bar rule, one
  zone. absent ids keep their slots, so a returning
  module's item re-enters where the user left it.
- **hide.** `[tray] hidden_items`, csv of surface
  ids, withdrawn from the menu. hiding is
  rendering only: the surface, its command, its
  keybind, and its badge claim are untouched, and
  the item returns when unhidden or when the prefs
  clear. three classes ignore the hidden list,
  because the menu must always offer a way out and
  approval visibility never depends on a pref:
  quit items (`shell.quit`, `shell.kill`),
  supervisor lifecycle items (`supervisor.*`), and
  the item holding the badge claim. the unhideable
  set is a dispatch table in the allocator, joined
  by declaration, never a switch.
- **pin.** `[tray] pinned_items`, csv of surface
  ids, rendered as a block at the top of the menu
  with a separator below it. order inside the block
  and inside the rest follows the same
  user-over-declared rule. pinning a hidden item
  does not unhide it; hide wins.

separators resolve after arrangement, never before:
no separator leads the menu, the pinned/rest
boundary always carries one, declared
`SeparatorBefore` survives elsewhere. hiding or
pinning an item never leaves a doubled or orphaned
separator behind.

one menu, two renderers. the shell tray and the
supervisor tray draw the same arranged model from
the same declared items and the same `[tray]`
prefs; customizing the menu customizes both, and
neither renderer keeps a private item list. the
supervisor's lifecycle entries are tray-items under
the `supervisor.` prefix in the same arrangement —
present while the supervisor owns the tray, absent
(with prefs retained) when it does not. module
items reach the supervisor renderer through the
shell's published tray model; when the shell is
down the supervisor renders lifecycle plus the
last published model with module items named dead
on dispatch, matching palette behavior, rather
than silently dropping to a lifecycle-only menu.
the tray icon, menu styling, and badge rendering
are the same in both renderers: a renderer swap is
invisible except for who owns the process.

the editing surface is la.options, beside bar
buttons: one list of every declared tray item —
label, surface id, owning module — drag to
reorder, toggle to hide, toggle to pin, writing
the three csvs live. csv rows in options search
are the floor, not the editor. items whose module
is absent stay listed from the manifest mirror,
marked absent, prefs editable; a pref for an id
nothing declares is kept and named in diagnostics,
never silently pruned.

## lifecycle

surfaces follow the generation lifecycle that
already exists (stage, initialize, restore snapshot,
atomic cutover, drain old, activate new); this spec
adds surface rules to each step:

- declaration is read at stage, with commands and
  settings rows. an invalid declaration fails the
  health check and the running generation keeps
  serving, untouched.
- surface content is created at activate (or first
  show, for lazy windows), never during initialize:
  two generations never paint at once. at cutover
  the host withdraws the old generation's segments,
  chips, tray items, and overlay elements, then the
  new generation's surfaces enter at their declared
  and user-ordered places. the brief absence during
  a swap is correct; no placeholder chrome holds the
  space.
- state splits by owner. host state — segment
  order, window geometry and pin, overlay placement,
  which surfaces were open — persists by surface id
  in ini and survives swap, absence, and restart.
  module state rides the existing snapshot json
  (`CaptureSnapshot` / `RestoreSnapshot`); a surface
  that was open reopens from host state, and what it
  shows comes from the module's restored snapshot.
  an incompatible snapshot still means fresh start,
  never a crash loop.
- drain withdraws everything: segments collapse,
  chips clear, tray items and badge claim release,
  overlay elements leave the snapshot, windows
  close, callbacks drop. the host force-withdraws a
  whole generation, so a module that forgets cannot
  pin itself through chrome or leave a surface from
  a drained generation on screen. pending toasts
  are the standing exception: route-routed, they
  survive by design.
- rollback is symmetric: if activate fails, the
  stashed previous generation reloads and its
  surfaces re-enter from the same declarations and
  host state. a failed swap leaves the bar as it
  was, not half-converted.

## absence and degrade

per kind, when the owning module is down, failed,
or never loaded:

| kind | absent behavior |
|---|---|
| appbar-segment | collapses; bar reflows; no gap, no dead cell |
| status-chip | hidden; label state discarded |
| window | closed; geometry and pin retained for return |
| overlay-element | leaves the la.lay snapshot; pinned element hides, pin retained |
| tray-item | item withdrawn; badge claim releases, count clears |
| palette-commands | stay listed; dispatch names the dead module |
| settings-page | page withdrawn; ini values persist untouched |
| toast-route | toasts already raised survive; click names the absent owner |

two standing exceptions, both deliberate. user-pinned
action buttons keep today's behavior — the button
stays and click names the dead module — because the
user put it there. and shell surfaces never withdraw:
grip, download progress, and the shell status line
(the subtitle-flash fallback, rehoused as a
shell-owned segment that appears on demand) are
present whether or not any module is. approval
visibility never depends on a module surface: the
queue, badge count source, and card paths stay
daemon- and shell-backed exactly as contract v14
left them; la.approvals declaring the badge changes
who renders it, not who counts it.

## fullscreen, overlay, ceremony

hide policy is per surface, declared, host-enforced:

- `on-fullscreen`: hide while a fullscreen app owns
  the screen, return after. today's
  hide-on-fullscreen bool, generalized from windows
  to every kind. approvals and toasts declare
  `never`: approval visibility wins over fullscreen,
  as now.
- `on-overlay`: hide while the la.lay overlay is
  summoned, return on dismiss. this closes the known
  gap: la.pet's main, particle, and toy windows
  declare it and step aside for the overlay instead
  of painting over it. la.lay reports summon state
  to the host through the contract; the host
  broadcasts it like fullscreen state, so no module
  references la.lay to learn it.
- the passkey ceremony drop overrides everything:
  pinned and topmost surfaces drop for the ceremony
  and restore after, whatever they declared. shell
  policy, not a declaration.
- appbar segments inherit the bar's own visibility;
  a segment that must also react (pause rendering
  while hidden) takes the shown/hidden callbacks.
  pinned overlay elements keep la.lay's existing
  rules: visible while the overlay is closed, hidden
  for exclusive fullscreen.

## theme and tokens

- surface content styles itself from the shell
  resource dictionary only: dynamic-resource brushes
  and the shared control styles (`ChipButton`,
  `ToggleChip`, `TransportButton`, text styles),
  theme radius and border tokens, font chains.
  hardcoded colors in surface content are a defect;
  a theme or palette change re-resolves every
  embedded surface with no module involvement,
  because segments live in the bar's visual tree and
  windows share the application dictionary.
- la.themes owns catalogue interpretation and apply;
  the shell lends dictionary mutation, as contract
  v13 split it. this spec changes neither side — it
  makes embedded surfaces ordinary citizens of that
  dictionary instead of bar xaml the shell restyles
  by hand per orientation.
- the tray is the named exception: winforms, no
  resource dictionary. the host renders tray items
  from the current theme's ink and background values
  at menu-open time instead of the hardcoded pair it
  uses today; exact token parity is not required,
  stale hardcoded colors are not acceptable.
- state is never color alone on any surface: a chip,
  badge, or status dot carries text or shape beside
  its color. (the status dot in now-playing gains a
  text-bearing tooltip state it already half-has,
  and a label in its compact form.)

## la.playa, worked example

la.playa declares, and the shell deletes its player
chrome:

- `playa.transport` — appbar segment, leading zone:
  prev/play/next, shuffle/repeat, cast-current.
  cast-current dispatches through the la.cast
  capability (broker), not a shell partial.
- `playa.now-playing` — appbar segment, primary
  zone, flexible and truncatable: status, title,
  subtitle, seek progress. its subtitle is the
  player's again; shell flashes move to the shell
  status segment.
- `playa.station` and `playa.volume` — appbar
  segments, trailing zone.
- `playa.queue` — expanding panel attached to the
  now-playing segment (or its own segment; see open
  questions): the slideout, same geometry rules,
  owned by the module.
- `playa.window` — its own window: queue and
  now-playing detail at full size, the surface the
  bar segments are the compact form of. eq, pond,
  and visualizer become window surfaces of the same
  module (`playa.eq`, `playa.pond`, `playa.viz`)
  instead of shell-constructed windows.
- palette commands, settings page, tray items
  (queue, eq), and toast routes declared like every
  other module's. the tray's player entries and the
  bar context menu's player entries stop being
  hardcoded and arrive by declaration.
- download progress is not la.playa's: it becomes
  `shell.downloads`, a shell segment in the primary
  zone below or beside now-playing, visible only
  while a download runs. the cast chip becomes
  la.cast's status chip; the keyboard chip becomes
  la.pet's, through the generalized chip seam; the
  approvals badge becomes la.approvals' tray badge
  claim plus its action-button count.

when la.playa is down, the bar is grip, shell
segments, chips, and action buttons — narrower,
honest, still the deck. playback itself is the
daemon's; the module is a surface over it, and its
absence stops control, not music. la.library and
la.search keep their own windows and consume library
and playlist data as brokered capabilities provided
by la.playa (core-extraction step 9); neither
references the player module, and both degrade by
their declared wants when it is absent.

## what is subsumed, what is kept

subsumed and deleted: the hardcoded bar layout and
per-panel orientation restyling, `KeyboardChip` and
`CastChip` as shell buttons, the `pet-keyboard`
special case in the chip seam, `SetApprovalsBadge`,
the tray callback table's module entries, the bar
context menu's module entries, `RegisterWindow` as
a separate registration act (it becomes window
surface activation), stringly toast routes.

kept as they are: overlay element behavior (v17),
command dispatch and dead-module naming, settings
row rendering and search, window pin/geometry/
ceremony/fullscreen machinery, toast stack and
route-survival, bar button user ordering (generalized,
not replaced), la.lay hosting, la.themes apply
split. this spec is a declaration layer over working
mechanisms, not a rewrite of them.

## sequencing

relative to core extraction: the declaration layer
is shell↔module contract work and needs no broker.
slices 1–2 can land before or beside broker
skeleton (core-extraction step 1); slice 3 rides
options-registry extraction (its step 8); slice 5
is la.playa extraction (its step 9) and depends on
the broker for library/search capabilities and
cast dispatch. no slice waits on the supervisor
spec; surface lifecycle is generation lifecycle,
whoever supervises the processes.

1. **contract + chips + tray.** surface descriptor,
   manifest mirror, host registry; status-chip and
   tray-item kinds live. la.pet's keyboard chip and
   la.cast's chip convert; approvals badge converts;
   tray module entries convert. deletes the chip
   special case, both hardcoded chip buttons, and
   `SetApprovalsBadge`.
2. **appbar allocator.** zones, priority, user
   order, collapse, overflow, orientation; shell
   segments declared (`shell.grip`,
   `shell.downloads`, `shell.status`); bar action
   buttons fold into the allocator. the player
   panels become shell-hosted segments temporarily —
   same content, allocated instead of hardcoded — so
   the allocator is proven before the player moves.
2b. **tray customization.** allocator (order /
   hide / pin over declared tray-items, unhideable
   table, separator resolution), `[tray]` prefs,
   shell renderer wired; then supervisor renderer
   consuming the same model with `supervisor.*`
   lifecycle items; then the la.options editor
   beside bar buttons. allocator + prefs + shell
   wiring built 2026-12-28; supervisor consumption
   rides the tray-restore lane; editor owed.
3. **settings pages.** settings-page kind, custom
   page content; pet settings page moves out of the
   themes window; rides core-extraction step 8 so
   rows are module-declared by then.
4. **windows + hide policy.** window kind folds in
   `RegisterWindow`; `on-overlay` policy and the
   la.lay summon broadcast land; pet, particle, and
   toy windows declare it. overlay-element and
   toast-route kinds fold into the one declaration.
5. **la.playa module.** player domain and surfaces
   move per core-extraction step 9; shell player
   chrome and partials delete; library/search
   capabilities brokered. first module that is
   appbar-primary with its own window, and the proof
   the model holds for the surface that shaped the
   bar.
6. **context menu + cleanup.** bar context menu
   built from declarations; remaining hardcoded
   entries (anchor, appbar, daemon, quit) become
   shell declarations. doctor checks land: surface
   without declaration, hardcoded color in surface
   content, segment with no collapse steps in a
   crowded zone.

## acceptance, per slice

every slice: behavior frozen for surfaces not being
converted; characterization tests before the move
where coverage is thin; a follow-up no-op tweak in a
converted module selects module-channel publish, not
snapshot, in select_components output. a slice that
still snapshots for a module-only change is not done.

- slice 1: a chip declared by any module renders;
  an undeclared chip id is refused by name; killing
  la.cast removes its chip and tray items with no
  shell edit; approvals badge count and tooltip
  unchanged; tray menu identical in content and
  order to before, built from declarations.
- slice 2: bar renders identically horizontal and
  vertical at default order; ctrl+drag reorder of a
  segment persists across restart and module swap;
  narrowing the bar collapses lowest-priority
  segments through their steps into overflow, nothing
  clipped, at every width; download bars appear and
  collapse without disturbing now-playing layout.
- slice 2b: reordering, hiding, and pinning tray
  items by surface id changes the next menu open,
  persists across restart and module swap, and
  survives module absence; quit, supervisor
  lifecycle, and the badge item refuse hiding;
  no orphaned separators at any pref combination;
  supervisor-owned tray shows the same arranged
  menu with the same icon and styling as the shell
  tray, lifecycle items included in the
  arrangement.
- slice 3: pet settings reachable from la.options
  rail as a real page; search finds pet rows;
  themes window no longer hosts pet settings; no
  link-compiled editor remains.
- slice 4: summoning la.lay hides pet, particle,
  and toy windows and dismissing restores them;
  fullscreen hide and ceremony drop unchanged for
  every existing window; overlay tenant swap while
  summoned still rebuilds the surface.
- slice 5: la.playa loads, swaps, and drains as a
  module generation; bar segments and player window
  survive a swap with queue and playback state;
  la.playa absent leaves a working bar and named
  failures in palette; library and search degrade
  by declared wants, not errors; no player code
  remains in shell partials or core.
- slice 6: context menu content identical, sourced
  from declarations; doctor names a planted
  undeclared surface and a hardcoded brush.

## open questions

- manifest mirror: exact static mirror with refusal
  on disagreement (dependencies precedent, assumed
  above), or code-only declaration like commands?
  the mirror buys pre-load naming; it costs a second
  declaration site that can drift.
- user order scope: one order list for segments and
  action buttons together (assumed), or separate
  lists per zone? and does user order persist per
  orientation, or is vertical order derived from
  horizontal?
- overflow form: an overflow chip opening a menu of
  hidden segments (assumed), a second bar row, or
  hard priority cutoff with diagnostics only?
- tray absence: withdrawn items (assumed) or
  present-but-named-dead, matching palette and
  pinned bar buttons? the tray is where a user looks
  for a missing module; either answer is defensible.
- settings absence: page withdrawn (assumed) or page
  present showing last-known rows read-only, since
  ini values persist and may need editing while the
  module is down?
- la.playa window contents: queue and now-playing
  detail only, library staying la.library (assumed),
  or library folded into the player window as a pane?
  and is the queue an expanding panel, a window, or
  both from one declaration?
- chip click: dispatch a declared command (assumed),
  open a declared settings page, or both by field?
  today's keyboard chip opens pet settings; cast
  chip opens the cast window.
- segment priority defaults: who sets the initial
  appbar pecking order when several modules declare
  primary-zone segments — declared priority alone,
  or a shell-curated default order modules can be
  reordered from?
- external modules: la.logos is the one external
  tenant today and declares no surfaces in this
  audit's reach. does it want an appbar segment
  (dictation state) under this model, and does the
  manifest mirror hold for externally published
  artifacts?
- contract version: one bump covering all kinds
  (assumed), or per-kind bumps as slices land, given
  external modules gate on it?
