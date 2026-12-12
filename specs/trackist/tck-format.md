# .tck — the trackist native format (spec v0.1, draft)

Status: **spec only** (oz, Dec 11 2026: spec first, then
implement). Nothing in this document is implemented yet except
where it describes the existing in-memory model. Field tags:
**[current]** = exists in `js/model.js` today, **[reserved]** =
specified now so files written later don't break, not yet in the
model or UI, **[future]** = named direction, shape may change
before first implementation.

Why a native format: every existing export (.xrns/.mod/.xm/
.s3m/.it) is lossy for trackist-native ideas already decided —
microtonal cents offsets, synth/kit/meta instruments, ADSR —
and lossy in the other direction too (the s3m writer drops
unused patterns). .tck is the format where trackist loses
nothing; other formats become exports with a loss report (§9).

## 1. Container

A `.tck` file is a ZIP archive (STORE or DEFLATE) containing:

| entry | required | contents |
|---|---|---|
| `mimetype` | yes, first, STORE | `application/vnd.trackist.song+zip` |
| `song.json` | yes | the whole song model (§3), UTF-8 JSON |
| `samples/<sha256>.<ext>` | per sample | raw audio bytes, content-addressed |
| `extensions/<ns>/…` | no | extension payloads (§7) |
| `preview.png` | no | cover/preview image |
| `README.txt` | no | human note, shown in file info |

Rules:

- `mimetype` first and uncompressed (EPUB-style) so `file` and
  sniffers identify .tck without unzipping.
- Sample entries are named by SHA-256 of their bytes: identical
  samples dedupe to one entry, and a sample reference is
  verifiable without trusting filenames. Original filename is
  metadata in song.json, never the entry name.
- No absolute paths, no `..`, no symlinks, no duplicate entry
  names. Readers reject archives violating this (§10).
- Deterministic writing (§8): same song → same bytes.

## 2. Versioning and capabilities

`song.json` root:

```json
{
  "tck": { "format": 1, "writer": "trackist 0.x", "capabilities": ["cents", "meta-instrument"] },
  "identity": { … }, "global": { … }, "tracks": [], "instruments": [],
  "patterns": [], "sequence": [], "extensions": {}
}
```

- `format` is an integer major version. Readers accept their
  own major and older; a newer major is a clear error, never a
  best-effort mangle.
- `capabilities` lists every non-baseline feature the song
  actually uses (`cents`, `synth-instrument`, `kit`,
  `meta-instrument`, `adsr`, `automation`, …). A reader that
  lacks a capability must say which one and refuse or degrade
  explicitly — never silently drop notes/instruments.
- Minor additions are additive fields only; unknown fields are
  preserved on round-trip (§7).

## 3. Song model — verbatim

song.json mirrors `js/model.js` field-for-field. The model is
the spec; this section pins its serialization.

- `global` **[current]**: `songName`, `artist`, `bpm`, `lpb`,
  `tpl`, `octave`, `signatureNumerator/Denominator`,
  `playbackEngineVersion`. Plus **[reserved]** `message`
  (module liner notes), `createdWith`, `license`.
- `tracks[]` **[current]**: `name`, `type`
  (`SequencerTrack|SequencerGroupTrack|SequencerMasterTrack|
  SequencerSendTrack`), `color` ("r,g,b"), `state`
  (`Active|Mute|Off`), `soloed`, `visibleNoteColumns`,
  `visibleEffectColumns`, `volume` (0–1 float), `panning`
  (0–1, 0.5 centre). **[reserved]** `parent` (group index),
  `sendLevels[]`.
- `sequence[]` **[current]**: `{pattern, isSectionStart,
  sectionName, mutedTracks[]}`.
- `patterns[]` **[current]**: `{name, numberOfLines, tracks[]}`
  where each pattern-track is `{type, aliasPatternIndex,
  lines{}, automations[]}`. `lines` is sparse, keyed by line
  index as string; absent line = empty. `automations`
  **[current, parsed from xrns, not yet played]**: envelope
  points preserved verbatim.
- Note column **[current]**: `{note, instrument, volume,
  panning, delay}` — the exact strings the editor shows
  (`"C-4"`, `"OFF"`, `"---"`, hex pairs, `".."`). Verbatim
  strings, not re-encoded numbers: what you see is what the
  file says, and diffs stay readable.
- Effect column **[current]**: `{number, value}` hex strings,
  same rationale. Effect numbering is the trackist/xrns
  numbering in `js/interop/effects.js`; the spec pins that
  table by reference and version (`tck.effects: 1`).
- Empty columns may be omitted or written empty; readers treat
  both identically, writers omit trailing empty columns.

`rawNode` / `rawXmlDoc` / `extraZipFiles` **[current]** are
xrns round-trip scaffolding and are **not** serialized; .tck
is the round-trip. Imported xrns extras that have no model
home go to `extensions/xrns/` (§7) so re-export stays lossless.

## 4. Pitch: cents and microtonal [reserved]

Decided Dec 11 2026 (piano scales): internal pitch is cents;
12-TET is a special case. In .tck a note column gains an
optional field:

```json
{ "note": "F#3", "cents": 35 }
```

- `note` stays the nearest 12-TET name (editor display,
  legacy export); `cents` is the exact offset from that note,
  integer, range −600…+600 (beyond that, rename the note).
  Absent = 0.
- Scales (maqam, raga, just intonation, EDO, gamelan) are
  therefore just note+cents pairs; no scale object is needed
  in the song, though **[future]** `global.scale` may record
  the scale the author was using, as metadata only.
- Playback: `playbackRate` is continuous; cents add directly
  to the existing semitone math
  (`finetune/128` in `js/audio.js` is the same idea at sample
  level). Export to legacy formats uses E5 set-finetune
  (12.5-cent steps) and reports the quantization (§9).

## 5. Instruments

`instruments[]` **[current]**: `{name, samples[], splitMap[]}`.
Each instrument gains **[reserved]** `kind`:
`sample | synth | kit | meta`. Absent = `sample` (today's
behaviour).

### 5.1 sample [current]
`samples[]`: `name`, `fileName` (original), `volume`,
`panning`, `baseNote` (midi, C-4 = 48), `transpose`,
`finetune` (−128…127, 1/128 semitone), `loopMode`
(`Off|Forward|Backward|PingPong`), `loopStart`, `loopEnd`
(frames), `beatSyncIsActive`, `beatSyncLines`, plus
`data: "samples/<sha256>.<ext>"` replacing the in-memory
`Uint8Array`/`AudioBuffer` (never serialized).
`splitMap[]`: `{sampleIndex, noteStart, noteEnd, velocityStart,
velocityEnd, useEnvelopes}` as parsed from xrns today.

### 5.2 ADSR [reserved]
Parked Dec 11 2026 for the instrument pass; specified now so
the pass doesn't invent a second shape. Per instrument (and
optionally per sample, overriding):

```json
"adsr": { "attack": 0.005, "decay": 0.12, "sustain": 0.7,
          "release": 0.25, "curve": "exp" }
```

Seconds for times, 0–1 sustain level, `curve: lin|exp`.
Applies at voice gain in playback; synth-lab baked envelopes
remain a render-time choice, not this.

### 5.3 synth [future]
`kind: "synth"` with a `synth` object describing the
`js/synth-gen.js` engine parameters (oscillators, filter,
envelopes) instead of sample data. A rendered-sample fallback
(`samples[]` with the bounce) **should** be embedded so
readers without the synth engine still play the song —
capability `synth-instrument` then degrades, not refuses.

### 5.4 kit and meta [future]
Decided direction Dec 11 2026: drum pads are notes of one kit
instrument, or pads bound to individual instruments; UI shows
one consolidated row, the file holds several single
instruments plus one meta instrument, backwards compatible.

- `kind: "kit"`: `pads[]` = `{note, instrument}` — each pad
  triggers another instrument in the same song at its own
  base note. The kit itself has no samples.
- `kind: "meta"`: `members[]` = instrument indices presented
  as one UI row (the kit is the first meta use). Readers
  without meta support see the member instruments individually
  and the meta as an empty instrument — the song still plays,
  which is the backwards-compatibility requirement.
- Cycles (kit → kit → itself) are invalid; readers reject.

## 6. Identity and metadata [reserved]

```json
"identity": {
  "id": "8-char short id, la.playa scheme, once server projects exist",
  "title": "…", "artist": "…", "message": "liner notes",
  "created": "ISO 8601", "modified": "ISO 8601",
  "origin": { "format": "xm", "semanticId": "xm-138" },
  "license": "…"
}
```

`origin` records where an imported song came from so share
identity (§ player urls) survives a .tck round-trip. `id` is
absent for local songs; the reserved `p-`/`proj-` server
namespace is where it will come from.

## 7. Extensions and unknown preservation

- `extensions` in song.json and `extensions/<ns>/` in the zip
  are namespaced (`extensions.xrns`, `extensions.<vendor>.*`).
  Trackist's own future features use `extensions.trackist.*`
  until promoted into the core model with a format bump.
- **Unknown preservation is a hard rule**: a reader that loads
  and re-saves a .tck must preserve unknown fields, unknown
  extension namespaces and unknown zip entries byte-for-byte
  (modulo container determinism, §8). This is what makes
  additive evolution safe.
- Extensions must not redefine core semantics; a song must
  still play (possibly degraded, capability-declared) with all
  extensions stripped.

## 8. Deterministic container and hashes

- Entry order: `mimetype`, `song.json`, samples sorted by
  hash, extensions sorted by path, preview, README.
- Fixed zip timestamps (1980-01-01) and no extra fields;
  JSON written with sorted keys, 1-space indent, trailing
  newline, numbers in shortest round-trip form.
- Result: identical song → identical file bytes → identical
  SHA-256, so songs are content-addressable and diffs are
  meaningful. `identity` timestamps are the one sanctioned
  source of difference and writers update `modified` only on
  actual change.

## 9. Export loss reporting

Exporting .tck → legacy (.xrns/.mod/.xm/.s3m/.it) or audio
must produce a loss report, shown before/at export, never
silent. Report entries are machine-readable
(`{kind, detail, count}`) with a human rendering. Known loss
classes: cents quantized to E5 steps or dropped, synth/kit/
meta flattened to samples or member instruments, ADSR dropped
(xm/it envelopes where mappable), unused patterns dropped
(s3m today), columns/tracks/instruments over format limits,
effects with no equivalent, sample format conversion.
Importing legacy → .tck reports what was *added* by
interpretation (e.g. finetune → cents) the same way.

## 10. Security and limits

A .tck is untrusted input (shared links, future server
projects). Readers enforce, before allocating song structures:

- archive ≤ 256 MB, entries ≤ 4096, `song.json` ≤ 64 MB
  uncompressed, total uncompressed ≤ 1 GB, compression ratio
  per entry ≤ 100:1 (zip-bomb guard);
- path rules of §1; sample entries only under `samples/` with
  hash names matching their bytes (mismatch = reject entry);
- JSON depth ≤ 64; counts bounded (tracks ≤ 256, patterns
  ≤ 1024, lines/pattern ≤ 4096, instruments ≤ 1024,
  columns/track ≤ 32) — generous over today's model, finite
  against abuse;
- no code execution surface: extensions are data, synth
  parameters are numbers from an allowlisted schema, preview
  is an image. Nothing in .tck is ever eval'd or fetched.

## 11. Conformance test plan

Implementation ships with the suite in-repo (standing rule).
Minimum conformance, all as automated tests:

1. **Round-trip identity**: model → .tck → model deep-equals
   for every demo/library song trackist can load today
   (mod/xm/s3m/it/xrns imports included), and file bytes are
   deterministic across two writes (hash equal).
2. **Unknown preservation**: fixture with unknown fields,
   extension namespace and extra zip entry survives
   load → save byte-identical in those parts.
3. **Capability honesty**: song declaring an unknown
   capability is refused/degraded with the capability named;
   newer `format` major is a clear error.
4. **Cents**: note+cents survives round-trip; legacy export
   report lists E5 quantization counts.
5. **Instruments**: sample/splitMap verbatim; adsr/synth/kit/
   meta fixtures (as each lands) incl. kit cycle rejection and
   meta-stripped playback degradation.
6. **Hostile inputs**: zip bomb, path traversal, duplicate
   entries, hash-mismatched sample, oversized JSON, deep JSON
   — all rejected with errors, no partial song.
7. **Loss reports**: each legacy exporter emits a report;
   s3m unused-pattern drop is reported, not silent.

## 12. Open questions for oz

- Extension (`.tck`) and mime name final? Alternatives were
  `.trkist`, `.tks`.
- Should `preview.png` be auto-rendered (pattern/waveform) on
  save, or author-supplied only?
- Synth fallback bounce: always embed, or only on export?
- Does `identity.id` get minted locally (short-id scheme over
  content hash) before server projects exist?
