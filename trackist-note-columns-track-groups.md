# trackist note columns, track groups, selection, instrument inspector

provenance: `spec-provenance/trackist-note-columns-track-groups-provenance.md`.

status: ratified 2026-12-23 night cst, build authorized (jobs 2+3).
preview-first; canonical flip is oz's call. backend/mcp changes ride
the flip (no preview channel for either) and are named in the flip
steps.

provenance: [provenance/trackist-note-columns-track-groups.provenance.md](provenance/trackist-note-columns-track-groups.provenance.md)

extends: [trackist-project-instruments.md](trackist-project-instruments.md)
(song json, instruments, pool), [trackist-project-backend.md](trackist-project-backend.md)
(p-<id> projects, proposals, oz-only accept).

## shape

four pieces, one batch:

1. note columns — a track carries 1..12 visible note columns; each
   column is an independent monophonic lane inside the track, so a
   kick, a hat, and a cowbell can sit on the same line of one drums
   track and sound together.
2. track groups — a group track owns child tracks (sub-tracks);
   children sum into the group's mixer channel. the group channel is
   the insertion point for post-effects (eq/compression) later; no
   post-effect chain in this batch.
3. multi-lane selection — a rectangular selection over tracks × note
   columns × lines (effect columns included when the rectangle covers
   them), with batch operations.
4. instrument inspector — one editing surface for the selected
   instrument (including pool sub-instruments), docked right on
   desktop, bottom sheet on phone, plus editor save-back so edits to
   a p- project persist as a new version under oz's session.

## verified ground truth (2026-12-23, head 121ae064)

- model: `Track.visibleNoteColumns`, `PatternLine.noteColumns[]`
  arrays; xrns import fills them; the grid renders every visible
  column; the cursor carries `colIndex`.
- missing: add/remove column ui; horizontal cursor movement across
  note columns (`moveCursorCol` walks field types inside one column
  only); column addressing in song json (notes land in columns by
  arrival order); track groups entirely (the type string exists,
  nothing else); selection; undo.
- audio is monophonic per track even when columns exist: a new note
  cuts every voice on the track, so same-line columns choke each
  other in schedule order. polyphony is per-column voice ownership.
- xrns on disk: tracks are a flat list; a group is a
  `SequencerGroupTrack` followed by its children carrying
  `GroupNestingLevel` 1; visible columns are
  `NumberOfVisibleNoteColumns` (the reader currently counts
  `NoteColumnState` entries instead, which over-reads: demo.xrns
  declares 7 visible of 12 states). pattern tracks mirror the flat
  list (`PatternGroupTrack` for a group).
- song json has a reader (`js/project-song.js`) and no writer; editor
  save-back needs a serializer.
- backend (`trackist-projects`) has proposals + oz-only accept and
  no direct save; mcp validation lives in
  `casu-mcp/casu_mcp/modules/trackist_validation.py`.

## note columns

### model + audio

- `visibleNoteColumns` 1..12 per sequencer/group-child track.
  master/send/group tracks show no note columns in the editor (fx
  only); their pattern lines keep whatever imported data they carry.
- voices are owned by (track, note column): a new note or OFF in a
  column cuts/releases only that column's voices. meta hits cut
  their own column once, children layer. choke groups still cut
  across columns and tracks. tone portamento glides the same
  column's voice. effect-column commands with no new note act on
  the track's most recent voice (unchanged).
- entry surfaces are column-aware through the cursor: typing,
  piano/pads sheet, fields sheet, nano. horizontal cursor movement
  walks field types, then the next note column, then fx columns,
  then the next track (and reverse). tapping a cell sets track,
  line, column, field.

### add/remove ui

- track header carries column −/+ steppers with the count labelled
  (`cols 3`), reachable at 390px without widening the page: the grid
  scrolls horizontally inside its own pane, headers scroll with it.
- removing a column that holds notes in any pattern refuses with a
  named message (track, column, note count) — never silent data
  loss, no confirm-and-delete path in this batch. removing an empty
  column just narrows. minimum 1, maximum 12, both named at the cap.
- cursor clamps into the remaining columns after removal.

### song json

- a note gains `column` (integer, default 0). notes without it load
  exactly as before (arrival order within the line/track, the legacy
  fan-out). a note with `column` lands in that column of its track;
  two notes addressed to the same (track, column, line) — last one
  wins, named in load warnings.
- a track gains `noteColumns` (visible count, 1..12). the visible
  count is max(authored, highest addressed column + 1).
- converter, mcp validator, and the schema tool all learn both
  fields; proposal patches (`tracks`, `patterns`) carry them
  unchanged. validator rejects named: non-integer/negative column,
  column > 11, `noteColumns` outside 1..12. a column beyond the
  authored visible count warns and widens (converter behavior),
  never rejects.

## track groups

### model

- flat track list stays flat (pattern tracks, audio nodes, cursor,
  and player all index it 1:1). a group is a track of type
  `SequencerGroupTrack`; its children are the contiguous following
  tracks whose `parentGroup` points at it. one nesting level: a
  group cannot contain a group. children keep their own note
  columns, defaultInstrument, volume/panning/mute/solo.
- group state: name, volume, panning, mute, solo, collapsed.
  collapsing hides child headers/cells in the grid and child strips
  in the mixer; playback is unaffected. the group header shows the
  child count and a collapse toggle labelled in words/glyph, never
  color alone.
- creating a group: header control groups the cursor track with the
  following track, or wraps the selected tracks when a selection
  spans whole tracks; ungroup dissolves back to plain tracks.
  children can be added/removed from the group header menu. every
  structural change keeps pattern data attached to its track.
- selection semantics: entering a child selects the child's
  defaultInstrument; entering the group header selects nothing new
  (the group has no defaultInstrument; note entry is disabled on
  the group lane, fx entry works). track-switch default selection
  is otherwise unchanged.

### mixer graph

- channel graph per track: voices → track input (panner) → track
  gain → [post-effect chain slot] → destination. a child's
  destination is its group channel input; a group/top-level track's
  destination is master. the chain slot is a named insertion point
  in the graph (an empty chain node today) so eq/compression slots
  in later without rework. group volume/panning/mute/solo act on
  the summed children.
- audibility: a track sounds when neither it nor its group is
  muted (song state or session mute), and either nothing is soloed
  or it, its group, or (for the group channel itself) any of its
  children is soloed. soloing a child does not silence its
  siblings' path through the group channel; soloing the group
  silences everything outside it.
- mixer pane shows group strips with children indented under them,
  collapse honored, volume + panning + mute/solo per strip.

### song json

- a track entry gains `group: true` (it is a group) and children
  carry `parent: <group track name>` or `parentIndex: <index>`;
  `collapsed: true` optional. flat order in `tracks[]` is display
  order; children must follow their group contiguously — the
  converter reorders/normalizes with a named warning rather than
  dropping. validator rejects named: parent that is not a group,
  nested groups, parent reference to a missing track.
- pattern addressing is unchanged: notes address the flat track
  index (children included); a note addressed to a group track
  warns and is kept on the group lane's fx side only if it carries
  effects, else dropped with the warning naming it. (group lanes
  hold effects, not notes.)
- proposal patches carry group structure in the `tracks` section.

### export/import

- xrns: groups and columns round-trip natively — flat track list,
  `SequencerGroupTrack` + `GroupNestingLevel`, `Collapsed`,
  `NumberOfVisibleNoteColumns/EffectColumns`, pattern tracks typed
  to match. import preserves both; the reader takes visible counts
  from `NumberOfVisible*`, falling back to state counts.
- mod/xm/s3m: columns and groups flatten to channels — each note
  column of each child/top-level track becomes one channel (group
  volume/panning/mute fold into children; a muted group mutes its
  children). the save dialog names the flattening and the resulting
  channel count as an export loss; channel-limit validation counts
  flattened channels. notes beyond the format's channel cap are a
  named refusal, not a silent drop.

## selection

### geometry + gestures

- a selection is a rectangle: track range × note-column range ×
  line range within the current pattern, plus effect columns when
  the rectangle's right edge reaches them. the anchor is the cursor
  cell; the cursor is the moving corner.
- ctrl/cmd+a escalates: first press selects the cursor's note
  column (all lines), second the whole track (all its columns),
  third the whole pattern. a fourth press stays at pattern.
  moving the cursor without shift collapses the selection.
- shift+arrows extend by line/field; shift+click extends to the
  clicked cell; mouse drag on cells selects; touch: long-press a
  cell anchors, drag extends (select-mode toggle in the fields
  sheet as the discoverable path). esc clears the selection first,
  then keeps its existing jobs.
- selection renders as a bordered, hatched/labelled region with a
  status readout (`sel 3 tracks × 2 cols × 16 lines`) — never color
  alone. 390px: selection works inside the horizontally scrolling
  grid pane; the page itself never scrolls sideways.
- ctrl/cmd chords are scoped to the editor grid: ctrl+a/c/x/v/z,
  ctrl+shift+z handled only when focus is not in a text field and
  not in player mode; everything else (ctrl+f, ctrl+r, …) passes
  through untouched.

### operations

batch semantics are single-cell semantics applied to every cell in
the rectangle; one undo step per batch.

- copy / cut / paste: clipboard is the rectangle's cells (note
  columns and effect columns as separate lanes). paste anchors at
  the cursor cell, overwrites, and clips at pattern/track/column
  edges — clipped cells are counted and named in the status line,
  never wrapped. paste widens nothing: columns past a track's
  visible count clip (named), they do not auto-add columns.
- delete/clear: note cells clear to empty; effect cells clear to
  `00`.
- transpose ±1 / ±12 semitones: pitched notes only, OFF/empty
  untouched, clamped at the note range ends (named count when
  clamped).
- instrument set: every note cell in the rectangle takes the
  selected instrument (pool sub selection resolves to its owning
  meta, as entry does).
- volume/pan/delay set or scale: set writes the cursor cell's value
  (or a prompted hex value) into every note cell; scale multiplies
  existing values by a factor, empty stays empty.
- effect set/clear: set writes the cursor effect cell into every
  effect cell in the rectangle; clear zeroes them.
- operations are reachable from keyboard and from a selection
  action bar (touch), labelled in words.

### undo

- undo/redo exists for pattern edits: every edit batch (single cell
  entry included) is one step; ctrl+z / ctrl+shift+z / ctrl+y.
  history is per-song-session, capped, and covers cell data,
  column add/remove, and group structure changes. instrument edits
  are not in undo scope in this batch (autosave + save-back version
  them).

## instrument inspector

### placement + following

- one surface, two placements: docked right pane on desktop
  (its own unit with a tab bar: params / mapping / sample as
  applicable), bottom sheet on phone. no expand-in-list, no
  floating window. open/close from the instrument list, context
  menu, and a header toggle; closed state persists per session.
- follows instrument selection, including pool sub-instruments
  selected from a meta's expanded rows or the pool view. selecting
  another instrument re-renders the pane in place.
- context menu (right-click / long-press on an instrument row):
  edit (opens inspector), duplicate, bake, promote/demote
  (pool), delete. verbs that cannot apply are absent, not greyed
  mysteries; refusals name the reason (existing pool rules).

### panels (schema-generated)

- controls generate from instrument-schema descriptors; no
  hand-written param tables. param sliders grouped (voice /
  instrument scope), settings enums as segmented controls, preset
  picker + save-as-preset (user presets persist locally and in
  song json as authored params; a saved preset is params+settings
  under a name).
- all six engines + meta. live engines (subtractive, drum): edits
  hit ringing voices where the voice supports it (existing
  applyParam path) and the next note always. baked engines
  (additive, fm, basic, sfxr): edits re-bake the fallback sample
  and audition the result; the instrument keeps its authored
  params so save-back stores params, not just audio.
- meta panel is the mapping editor:
  - kit: pad rows — note remap with steppers (duplicate refused
    naming the owner, existing logic), choke group, velocity,
    transpose, add/remove pad, pool picker to swap a pad's
    sub-instrument, audition per row.
  - layer: layer rows (child picker, transpose, detune, velocity),
    add/remove.
  - split: zone rows (from/to steppers, child picker, transpose,
    velocity), add/remove; overlapping zones refused named.
  - velocityCurve / layerMix sliders (meta params).
  - mapping type switch converts rows where the shapes allow and
    names what does not carry.
- sample panel: baseNote, transpose, finetune, volume, panning,
  loop mode/start/end for the selected sample; audition.
- every panel has an audition control; pad/layer/zone rows audition
  their own child.

### persistence + save-back

- edits are live immediately, autosave (xrns in indexeddb) as
  today, and xrns export carries them (extension + baked
  fallbacks).
- editor save-back for p- projects: under oz's session the editor
  writes the whole song as a direct new version
  (`POST /api/projects/<id>/save`, oz-session only, base_version
  checked — a stale base refuses named instead of overwriting).
  the agent path stays proposals; no mcp save tool.
- the serializer (`songToProjectSong`) writes the canonical form:
  tracks (groups, columns, defaults), instruments + instrumentPool,
  patterns with column-addressed notes, sequence. sample
  instruments that came from assets keep their `sha256:` reference;
  a sample with no asset and no authored params cannot serialize —
  save-back refuses naming those instruments rather than silently
  dropping their audio. (user sample upload is still its own
  slice.)
- save is explicit (button + ctrl+s in the editor grid scope) with
  a dirty indicator; inspector edits mark dirty. after the flip,
  inspector edits on a p- project survive reload because they were
  saved as a version, not because of local state.

## proof

- fixture: the phonk loop shape (drums/hats/cowbell tracks) rewritten
  as one drums track with 3 note columns; headless converter proof
  that same-line kick+hat+cowbell land in columns 0/1/2 and the
  serializer round-trips them.
- tests: columns (entry, audio polyphony per column, json,
  export flatten + losses), groups (mixer math, mute/solo matrix,
  collapse, json, xrns round-trip), selection (geometry,
  escalation, ops, paste overflow, undo batch, 390px layout),
  inspector (per-engine panel, meta edit, selection-follow,
  context verbs, save-back round-trip).
- existing suites stay green; known pre-existing baselines are named
  in the build report, not hidden.

## flip steps (oz's call, not this batch)

1. frontend bundle canonical flip (preview token first).
2. backend deploy (`trackist-projects`): column/group validation +
   `POST /api/projects/<id>/save`.
3. casu-mcp deploy: validator + schema tool learn columns/groups.
4. verify on canonical: phonk fixture opens, inspector edit saves
   back as a new version, reload keeps it.

## build + flip notes (dec 24 2026)

- built preview-first: hats noise-only + kit typing pad-per-key +
  pad remap (`121ae064` inst-4), columns/groups/selection core
  (`43871be0`), editor ui + inspector + save-back (`7386195a`
  cache sid-inst-2, atop sid merge `23132963` retained).
  backend `e50ae60`, casu-mcp `e9c6f81`.
- canonical flip landed dec 24 2026 ~00:19 cst on oz
  authorization: service-channel deploy token observed live
  canonical (commit `7386195a`), ingest bundle
  `75f247b6569d612f` @ `7386195a` token_verified, previous
  bundle `1e2c4cfbd552237a` @ `93e8ef37` inst-3 is the rollback.
  switch prod before and after.
- backend deployed (driver dev channel, canonical caddy proxies
  the unit): healthz ok, unauthenticated save refused 403 named
  ("save-back is oz-session only; agents propose"). oz-session
  save round-trip + stale-base 409 live check owed oz (no forged
  session); headless/backend tests cover both paths.
- casu-mcp deployed `e9c6f81` (service restarted; deploy.sh
  caddy-reload log-permission error pre-existing): unauth 401,
  12 tools, schema tool carries `trackStructure`, columns/groups
  create round-trip warning-free (throwaway
  `p-8d844191571e3a9289ae`), column 12 rejected named.
- recipient surface canonical: phonk loop
  `p-96cba6c913405c4bd55e`, acid/phonk templates,
  `/api/templates`, smoke project, chiptunes.json, demo.xrns all
  200; sid-inst-2 cache + inspector/selection markers served.
- owed oz: eyeball/ear (hats, kit typing, columns polyphony,
  group mixer, selection gestures, inspector), inspector
  save-back live round-trip, template proposals #3/#4 and bake
  proposal #2 accepts.
- lag fix + duplicate validator canonical flip landed dec 24
  2026 ~00:55 cst on oz authorization: frontend `947ff575`
  cache lag-1 (adaptive schedule-ahead, meter/viz layout
  reads out), service sync + ingest bundle `f5a08476356d`
  token_verified canonical, switch prod; rollback bundle
  `75f247b6569d612f` @ `7386195a` sid-inst-2. backend
  `16d88cc` driver-deployed, healthz ok; duplicate-cell
  rejection live in deployed code. casu-mcp validator
  `f894c64` already live (06:47 utc deploy with relay/passkey
  on top): unauth 401, 12 tools, duplicate create rejected
  named via helper, schema `trackStructure` documents the
  reject. recipient surface: orchestra/loop/templates/smoke
  200 lag-1, library unregressed. proposals #6/#7 duplicate
  fixes, template #3/#4, bake #2 pending oz accept.
