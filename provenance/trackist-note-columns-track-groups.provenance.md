# trackist note columns, track groups, selection, inspector — provenance

spec: [../trackist-note-columns-track-groups.md](../trackist-note-columns-track-groups.md)

## ratifications

oz, 2026-12-23 night cst, jobs 2+3 batch:

- (a) steal from renoise: extra note columns per track so all drums
  sit on one track, or sub-tracks under a main track. tracks are
  currently monophonic. important for post-effects (eq/compression)
  later — hence the group channel as insertion point, chain itself
  explicitly later.
- (b) renoise-style multi-lane selection: ctrl+a / shift+click /
  shift+arrows, operations batch across the selection.
- (c) instrument inspector pane docked right on desktop, bottom
  sheet on phone.

batch constraints from the same instruction: spec first, committed
and pushed before building; preview-first, canonical flip is oz's
call; backend/mcp validator deploys ride the flip; removing a
column with notes is a named confirm/refuse, never silent data
loss; selection visible not color-alone; ctrl chords scoped to the
editor grid (dec 21 rule: ctrl+f etc pass through, not text fields,
not player); mobile-first 390px; protanomaly-safe; no mockup
wording or over-explaining copy in finished ui; lowercase except
proper nouns.

proof fixture named in the instruction: phonk loop
p-96cba6c913405c4bd55e shape rewritten drums/hats/cowbell → one
drums track, 3 note columns, headless converter proof.

## tacitus framing / inference (unratified unless oz says otherwise)

- flat track list + `parentGroup` pointer instead of nested track
  objects: matches xrns on-disk shape (flat list +
  GroupNestingLevel, verified in demo.xrns 2026-12-23) and keeps
  every existing index-based surface (pattern tracks, audio nodes,
  cursor, player) working unchanged.
- one nesting level only (renoise allows deeper; not asked for).
- column removal refuses outright when notes exist, rather than
  confirm-and-delete: the instruction allowed either; refuse is the
  one that cannot lose data by a stray tap. revisit if oz wants the
  confirm path.
- paste clips at edges and names the clipped count; never wraps,
  never auto-widens columns.
- ctrl+a escalation column → track → pattern (renoise-like), fourth
  press stays.
- undo scope: pattern edits + column/group structure; instrument
  edits excluded (versioned by save-back instead).
- save-back is explicit (button/ctrl+s) with dirty indicator, not
  autosave-to-server: versions are deliberate. base_version check
  mirrors the proposal stale-base guard.
- serializer refuses save-back naming sample instruments with no
  asset reference and no authored params, instead of dropping audio
  silently; user sample upload remains its own slice.
- group lane holds effects, not notes; note entry disabled there.
- user presets persist locally + as authored params in song json;
  no server preset store in this batch.
- touch selection: long-press anchor + drag, plus a select-mode
  toggle in the fields sheet as the discoverable path.

## ground truth checks (2026-12-23, before writing)

- repo `trackist-themes-build/renoise-tracker`, branch
  trackist-themes, head 121ae064 (inst-4 preview-live); canonical
  93e8ef37 (inst-3).
- `visibleNoteColumns`/`noteColumns` in model, reader, grid render,
  fields, player; `moveCursorCol` walks field types only, never
  columns; audio cuts all track voices per note
  (`cutTrackVoices`), meta hits cut once per hit.
- no undo, no selection, no group handling anywhere in js/.
- demo.xrns: flat tracks, `GroupNestingLevel`, `Collapsed`,
  `NumberOfVisibleNoteColumns` 7 vs 12 `NoteColumnState` entries —
  reader counts states, over-reads visible columns.
- project-song.js is read-only conversion; no song→json serializer.
- backend routes: create/list/get/proposals/accept/reject/bake;
  no direct save endpoint. accept/reject oz-session only.
- phonk fixture fetched live from canonical api: tracks
  drums/hats/sub bass/cowbell/bell lead, kit defaultInstrument 5 on
  the three drum tracks, 1 pattern, 29 lines with notes.

- dec 24 2026 ~00:19 cst: oz authorized the canonical flip
  ("flip it canonical" on the batch options widget). flip
  executed same night; verification detail in spec build notes.
