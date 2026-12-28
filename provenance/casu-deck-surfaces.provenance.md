# casu-deck surfaces — provenance

- origin: queue item from the la.logia gaps ->
  surfaces -> supervisor sequence. oz 2026-12-27
  ~14:06 cst, la.pet chat: "la.playa should be it's
  own module. the surfaces thing I was talking to
  you about needs to be figured out. and so does the
  supervisor thing whole we're at it" (recorded in
  casu-deck-core-extraction.provenance.md). this spec
  is that surfaces item, written 2026-12-27, spec
  only, no build.
- oz ruling relayed with the task, 2026-12-26/27:
  la.playa is a module too, one that embeds itself
  primarily into the app bar, and should also present
  its own window; no special treatment. no verbatim
  quote in hand for this one; the law section's
  la.playa clause is that ruling restated, and the
  worked example is tacitus's elaboration of it.
- module boundary ruling, 2026-12-19, relayed with
  the task: a surface with its own window/interface
  is its own module; headless services are modules
  too. background for the declaration model; not
  quoted verbatim here because the original wording
  was not in hand.
- HideOnOverlay gap (pet/toy windows painting over
  the summoned la.lay overlay) relayed with the task
  as a known open item. audit confirms the seam does
  not exist: no overlay-summon state reaches modules
  in contract v18; la.pet's particle and toy windows
  register hide-on-fullscreen false
  (modules/la.pet/PetWindow.cs:2623, 4267), and a
  code comment anticipates the seam ("window-hidden
  covers overlay-summon hide when that seam lands",
  PetWindow.cs:3649).
- audit (read-only, fresh worktree off origin/main
  5e40d38, contract v18): inventory in the spec body.
  verified against code, not memory: 17 in-repo
  modules under modules/ plus external la.logos
  (deploy/external-modules.json); 24 RegisterWindow
  sites; overlay registration v17 with one tenant
  (la.irc); SetStatusChip shell side drops every id
  except pet-keyboard (wpf/MainWindow.Modules.cs:184);
  download bars are shell update state rendered in
  the player info panel; tray menu is a hardcoded
  callback table (wpf/Services/Hub/TrayService.cs);
  Core/Player is 2,881 lines, matching the
  core-extraction audit.
- design choices that are tacitus's structuring,
  unratified beyond the rulings above: the single
  SurfaceDescriptor with eight kinds, zones and
  priority/user-order allocation, collapse steps and
  overflow, manifest mirror of the static declaration
  (dependencies precedent), shell as surface provider
  under shell. prefix (download bars and subtitle
  flash rehoused there), settings-page custom content
  as the pet-settings exit from the themes window,
  toast-route declaration, tray badge as a declared
  claim, hide-policy enum including on-overlay, slice
  order and acceptance criteria. each is labeled
  assumed in open questions where a real alternative
  exists.
- sequencing claims rest on
  casu-deck-core-extraction.md (broker skeleton step
  1, options registry step 8, la.playa step 9) and
  casu-deck-supervisor.md (not built, sequencing
  oz's call). surfaces slices 1-2 needing no broker
  is tacitus's assessment, not a ruling.
- build lanes belong to casu-deck chat; la.playa
  extraction touches la.library/la.search seams and
  the broker program. relay follows this spec.

## tray customization amendment, 2026-12-28

- oz, casu-deck chat 2026-12-28 ~07:52 cst, after
  the supervisor cutover tray showed only lifecycle
  items in a different-looking menu: "i thik the
  trray menu should be customizable too. just like
  every item on the app bar can be customized based
  off of wat the different modules expose, so too
  should the tray be customizable."
- order/hide/pin shape, unhideable classes,
  separator resolution, one-model-two-renderers,
  and the la.options editor are tacitus structuring
  under that ruling, unratified in detail. hide
  winning over pin and badge-claim unhideability
  are tacitus calls, named here.
