# trackist project instruments

provenance: `spec-provenance/trackist-project-instruments-provenance.md`.

status: ratified 2026-12-23 ~22:46 cst, oz: build phase 1 through 1d. phase 2 (sample uploads) spec'd, builds when oz calls it. preview-first, canonical flips are oz's call. open-call proposed defaults stand as ratified defaults; second seed template and editor save-back remain oz picks/slices.

provenance: [provenance/trackist-project-instruments.provenance.md](provenance/trackist-project-instruments.provenance.md)

extends: [trackist-project-backend.md](trackist-project-backend.md) (p-<id> projects, proposals, oz-only accept). instrument classes and parameter commands follow the instrument-system spec in the renoise-tracker repo (`docs/instrument-system-SPEC.md`).

## idea in one paragraph

a server project carries its instruments, not just its grid. an agent builds a song through mcp — patterns, tracks, and the actual instruments those notes play — and opening the `p-<id>` link produces that song: a kick is a kick, a bass is the bass that was specified, not every instrument rendered as the same generated saw. synthesis is the priority: phase 1 associates parametric synth instruments (live subtractive first, live drum synth with it, more live engines after), template songs formalize preformed instruments/structure with no notes, and sample audio (phase 2, content-addressed asset store) comes eventually — people upload their own samples when they want them, it is not the foundation.

## current state (verified 2026-12-23)

- backend stores song json opaquely (512kb cap), unknown fields round-trip, no content validation.
- frontend converter (`js/project-song.js`) reads title/bpm/lpb, track names, patterns, sequence, instrument names — then assigns every instrument an identical generated subtractive saw and a load warning. all other instrument/track fields are discarded.
- the app already has the instruments to associate: six bake-from-params engines in `js/synth-gen.js` (drum, subtractive, additive, fm, basic, sfxr) and the live subtractive synth in `js/synth.js` (12 typed params, stable ids, stored `paramOrder`, P/Q pattern commands, baked fallback sample).
- mcp surface is seven tools on `mcp.casuconsulto.click/trackist`; descriptions for `trackist_projects`, `trackist_project_get`, and `trackist_project_create` are stale (claim no backend / frontend load is a gap; both shipped, canonical flip landed 2026-12-23).

## song json schema (both phases)

- new writes carry `"schema": "trackist-project-song/1"`. absence means the current loose v0 shape; the converter keeps accepting v0 indefinitely.
- `instruments[]` entries, one per instrument index notes reference:
  - synth: `{name, kind:"synth", engine, params:{...}, settings:{...}, preset?}` — `engine` is one of the six synth-gen engines; `params` keyed by that engine's stable param ids; `settings` carries non-automatable structural choices (osc types, filter type, drum model, wave type) where the engine has them. `preset` names a published preset id whose params/settings the entry inherits and may override.
  - sample (phase 2): `{name, kind:"sample", asset:"sha256:<hex>", baseNote, transpose, finetune, volume, panning, loop:{mode,start,end}}` — fields mirror the frontend `Sample` model.
  - meta (phase 1c): `{name, kind:"meta", children:[instrument indices], mapping:{type:"kit"|"layer"|"split", pads|layers|zones:[...]}, params:{...}}` (mapping object shape settled at build; spec originally said mapping:[...]) — children are ordinary entries in the same `instruments[]` list; mapping shapes below.
  - common: `name`, optional `volume`/`panning` defaults.
- `tracks[]` entries stop being name-only: `{name, volume, panning, mute, solo, color?, defaultInstrument}`. a note without an explicit instrument resolves to its track's `defaultInstrument`, then instrument 0.
- patterns, sequence, bpm, lpb, note/effect columns keep their current loose shapes, including P/Q parameter commands against live synth instruments.
- one schema source of truth: engine param descriptors (id, label, min, max, curve, default, scope, unit — the `js/synth.js` shape, extended to all six engines) live in the frontend repo and are published as a static `instrument-schema.json` on the trackist host. the converter, the mcp validator, and the schema tool all read that artifact; no hand-copied param tables in python. a contract test asserts the published json matches the descriptors.

## phase 1 — parametric synth instruments

no backend storage change; song json already round-trips the new fields.

- converter (`js/project-song.js`):
  - subtractive entries become live synth instruments (`kind:"synth"`, synth data via the existing `makeSynthData` path, baked fallback sample retained for export/other trackers). params remain editable in the ui after opening; P/Q commands in patterns drive them.
  - other engines bake through `generateSampleFromEngine(engine, params)`; resulting `baseNote`/loop fields land on the sample. drum notes transpose from base note 48 like any tracker sample.
  - track volume/panning/mute/solo/defaultInstrument apply to the `Track` model.
  - the "no sample audio — generated synth saw" warning fires only when an instrument actually fell back (missing/unknown engine, v0 name-only entry), naming which instruments fell back and why. a fully specified song loads with no warning.
- validation, shared by mcp create/propose and mirrored as converter clamping:
  - structural errors reject with a named reason: note references an instrument index that does not exist, unknown engine, `defaultInstrument` out of range, malformed pattern/sequence references.
  - param values out of range clamp and return as warnings naming instrument, param, given value, clamped value.
  - unknown fields anywhere in the song return as warnings, never silently dropped. unknown is not an error — forward compatibility for later schema versions.
  - create/propose responses carry `warnings: [...]` (empty when clean).
- proposals learn patch kinds and a base-version guard:
  - payload may be `{patch:{instruments|tracks|patterns|sequence|meta}}` (replace that section wholesale), the existing `{pattern_index, pattern}` patch, or a full song.
  - proposal records `base_version` (the project version it was written against). accepting a proposal whose base version is no longer current requires explicit oz confirmation in the ui naming both versions; the api rejects an unconfirmed stale accept with 409. this closes the current silent-overwrite path for full-song payloads.
- mcp:
  - new `trackist_instrument_schema` (read-only): engines, param descriptors, settings enums, preset ids — served from the published schema json, cached like the library index. an agent composing a song reads this instead of guessing param names.
  - new `trackist_project_list` (read-only): the backend's authed project list, which mcp does not currently expose. (`trackist_projects` remains the chiptune library search; its description says so plainly.)
  - `trackist_project_create` / propose validate per above and return warnings.
  - stale tool descriptions corrected in the same change.
- tests: converter unit tests per engine (specified params produce the specified instrument, fallback warning only on fallback), validation tests (reject/warn/clamp cases), proposal patch + stale-base tests on the backend, schema contract test, headless browser proof that a created project opens with distinct instruments and no warning.

## phase 1b — live drum synth instrument

the second live engine, built on the subtractive prototype's architecture rather than beside it.

- `js/synth.js` generalizes from subtractive-only to per-engine live voices: typed param schema with stable ids, stored `paramOrder`, P/Q pattern commands, schema-generated sliders, baked fallback sample re-baked on save. subtractive behavior does not change.
- drum voice: one-shot webaudio voice per hit — tone oscillator with pitch envelope, filtered noise with its own envelope, click transient, drive — parameterized from the existing drum/advanced-drum param vocabulary in `js/synth-gen.js` (model, start/base pitch, pitch decay, tone/noise mix and decays, noise cutoff/resonance, click level, snap, drive), narrowed to a typed schema with ranges. models: kick, snare, hihat-closed, hihat-open, clap, tom, rimshot, crash.
- one instrument = one drum voice. a kit is several drum instruments tied together by a meta instrument (phase 1c) — the child instruments stay ordinary, visible, editable, playable directly; the meta row consolidates them. tracks may still point `defaultInstrument` at a single child where a lane is one drum.
- note pitch transposes the voice from its base pitch, tracker-style; velocity/volume column scales the hit. P/Q commands drive drum params from the pattern (decay shortening across a fill, cutoff opening on hats) with the same per-voice vs per-instrument scope split as subtractive.
- synth lab commits drum presets as live drum instruments, same as subtractive today; drum presets publish in `instrument-schema.json`.
- further live engines queue behind drum in this order unless oz reorders: fm (2-operator, small param set), then basic/additive/sfxr only if a song or template actually wants them live — bake-from-params covers them until then. new engine types are additive to the schema, never a schema break.
- tests: drum voice param/command tests mirroring test-synth, fallback bake round-trip, headless proof a template-instantiated project plays distinct live drums with pattern-driven decay.

## phase 1c — meta instrument

per oz, in scope with the drum work, following the meta design in the instrument-system spec (section 5): a meta instrument triggers other instruments in a predefined way. classes are roles, not types — meta has parameters, automation can target it later, children can themselves be meta within limits.

- representation: `{name, kind:"meta", children:[...], mapping:[...], params:{...}}` in song json and the frontend model. children are ordinary instruments in the song's list (live drum, live subtractive, baked synth, sample when phase 2 lands); the meta instrument owns no audio of its own.
- mapping shapes, in build order, one mapping table:
  1. **kit/pads**: note -> child, with per-pad transpose, velocity scale, choke group (closed hat chokes open hat). this is the drum kit: one track, one instrument index, notes are pads. touch pads ui is a view over this mapping — pads audition and, with record armed, write notes like the piano does.
  2. **layer**: note -> several children at once, per-layer detune/velocity offsets (stacked kick, detuned saws as one instrument).
  3. **split**: note range -> child, generalizing sample splitMap to instruments (bass below C3, lead above, one lane).
  4. **generator** (chord/strum/arp: note in, timed notes out, scheduler-native on the tick grid) is designed in the instrument-system spec but builds only after kit/layer/split prove out; it is the one meta shape that changes note timing, so it does not ride along silently.
- meta parameters (pad velocity curve, layer mix, choke behavior) are schema parameters like any other: typed, stable ids, P/Q-addressable from patterns, published in `instrument-schema.json`.
- ui: one consolidated instrument row with expand-to-children, per the dec 11 shape. children remain directly selectable; collapsing is presentation, not hiding. pads view on mobile is a first-class surface, not a desktop afterthought.
- validation: child indices resolve, no mapping to self, cycle check on load and edit, recursion depth cap 4. a note hitting an unmapped pad is silent and warned at create/propose time when statically knowable.
- file/export fallback: xrns export writes child instruments plus the meta extension json, and bakes a per-pad fallback — one sample per mapped pad in a split-mapped instrument, the classic tracker drumkit shape — so other trackers play the kit instead of silence. real-renoise tolerance of the extension remains unverified and is named as such wherever export is described.
- templates carry a meta kit as a single instrument entry; seed templates use it (acid template: meta drum kit + live subtractive bass).
- tests: mapping resolution per shape, choke behavior, cycle/depth rejection, pads write/audition, export fallback shape, headless proof a one-track kit pattern plays distinct children.

## phase 1d — bake an instrument into a project

the api can run a prebaked/synth instrument server-side and materialize the result into a project as a sample instrument. live synth stays the editable default; baking is the deliberate freeze.

- why bake when live exists: timbre frozen against future engine changes, portable to xrns/other trackers without extension tolerance questions, zero synth cpu on playback, sample manipulation (loop points, transpose, slicing later) applies, and meta pad fallback stops being an export-time special case.
- render path: the server runs the same `js/synth-gen.js` engines the browser runs (pure js, one wav-helper import; node on the box, no port, no drift between what synth lab bakes and what the api bakes). live subtractive/drum instruments bake through their engine's bake function with their current params/settings.
- api: `POST /api/projects/<p-id>/bake-instrument` (oz session or agent bearer) with one of:
  - `{instrument_index}` — bake an instrument already in the project, at its specified params;
  - `{preset}` or `{engine, params, settings}` — bake a prebaked/preset instrument into the project as a new instrument entry (append, or replace `instrument_index` when given);
  - optional `note`/`duration` for pitched engines (defaults: base note, engine default duration).
- result: rendered wav stored content-addressed by sha256 — this is the phase 2 asset store arriving early in its narrowest form (server-rendered assets only; user uploads generalize it later, same table, same addressing). the instrument entry becomes `{kind:"sample", asset:"sha256:...", baseNote, loop, baked_from:{engine, params, settings, preset}}` — provenance rides in the entry, so a bake is reversible (re-specify the synth entry) and re-bakeable (same params, same hash, dedupe).
- writes follow the existing rule: an agent bake lands as a proposal pending oz accept, never a direct overwrite of the accepted song. oz-session bake may apply directly as a new version. create-time shorthand: an instrument entry with `"bake": true` in a create/propose payload is rendered server-side before storing, with a warning naming any instrument whose render failed and was kept as a synth entry instead.
- mcp: `trackist_project_bake_instrument` wrapping the above; response carries the asset hash, proposal id (agent path), and the resulting instrument entry. render-by-hash read is public-by-hash like phase 2 assets, so a baked instrument is auditionable by link before accept.
- caps: render duration and sample rate bounded (proposed <= 10s, 44.1khz), render rate limit shared with project writes, identical params hit the existing asset instead of re-rendering (render-spec cache keyed with the vendored-engine hash, since noise engines are not byte-deterministic).
- tests: bake preset into project end-to-end, bake existing live instrument, dedupe on identical params, proposal-vs-direct write paths, create-time `bake:true`, failed render keeps synth entry with warning, baked project opens warning-free and plays the sample.

## template songs

a template is a project with the notes left out: preformed instruments, tracks, and structure, ready to build on. formalizing it is mostly naming what a project already can carry, plus instantiation.

- representation: an ordinary `p-<id>` project whose song carries `"template": true` plus optional `templateNotes` (what it is for, key/scale if it implies one, how the sections are meant to be used). patterns exist with names and lengths and no notes; sequence carries the section structure (intro/verse/chorus or whatever the template means); tracks carry names, mixer defaults, and `defaultInstrument`; instruments are fully specified synth entries. no new storage, no second format.
- the tracker difficulty is real but narrow: pattern length and section structure are conventions a template must state explicitly, because the grid will not imply them. that is what named patterns + sequence + templateNotes are for. everything else (instruments, tracks, bpm/lpb) transfers as-is.
- instantiation: `POST /api/projects` accepts `{from_template: "<p-id>", title}` — copies the template song into a new project, records `derived_from`, clears the template flag. the template itself is never edited by instantiation. mcp: `trackist_template_list` (read-only, templates with their instrument/track/section summary) and `trackist_project_create` gains `from_template`.
- validation: a template with notes is allowed but warned (it is then a demo song, which is a fine thing to be, named honestly); a non-template project with zero notes warns too, pointing at the template flag.
- seed templates ship with phase 1b, authored as projects through the same api agents use (dogfood): at minimum an acid template (live subtractive bass + live drums + section skeleton) and one contrasting skeleton (oz picks the second). templates are starting points agents and oz both instantiate, then propose/build on.
- tests: instantiate copies without mutating the template, derived_from recorded, template list summaries match stored songs, seed templates open warning-free.

## sub-instruments: the pool (ratified 2026-12-23 late, builds after input-modality slice, same preview batch)

meta children are not top-level numbered instruments competing with the kit. they are sub-instruments in a shared pool, membership not ownership:

- song json: `instrumentPool[]` of full instrument definitions (same shapes as `instruments[]`: synth/sample/meta for nesting, depth cap 4) each with a stable string `id`. meta mapping pads/layers/zones reference pool ids (`child: "<pool-id>"`). two metas can reference the same sub-instrument; editing it affects both. authored canonical form is pool; legacy `children`/index references (current templates/projects) are accepted by converter + validator and normalized into the pool. dangling pool references are rejected named.
- pool instruments have no instrument number, do not appear in the main instrument list, and cannot be written into pattern columns directly (pattern referencing a pool id is rejected by the validator, normalized with a named warning by the converter). they appear under expanded meta rows (membership label when shared: "in acid kit, phonk kit") and in a pool management view (all pool instruments including orphans; promote pool -> top-level, demote top-level -> pool; deleting an in-use pool instrument is refused naming the kits, never silent). a sub is selectable for synth-lab editing/audition from expand/pool view; pattern entry, bottom sheet, and typing audition address the meta.
- bake api: baking a pool sub-instrument and baking a meta per-pad work; agent = proposal, oz session = direct, unchanged.
- export (xrns/mod/xm/...): pool subs write out as actual instruments, deduplicated (a shared snare exports once), split-mapped where the format supports it, else flattened with pattern note/instrument rewrite. semantics that do not survive (choke, layer) are named in export-loss reporting where that exists. import: an xrns split-map instrument folds into a meta kit + pool subs.
- templates acid/phonk re-authored pool-form via the api (new versions, ids kept).

## phase 2 — sample assets (eventually, not the foundation)

the actual api expansion, deliberately after synthesis and templates. the primary path is people uploading their own samples to use in their projects; agent upload is secondary. samples are content-addressed blobs owned by the project backend, referenced from song json by hash.

- storage: sqlite `assets` table (sha256 primary key, byte length, content type, created_by, created_at) plus blob files on the box outside deploy dist, same persistence rules as the project db. identical bytes deduplicate to one asset regardless of uploader or filename.
- api, under the trackist host beside `/api/projects/*`:
  - `POST /api/assets` — raw audio body, oz session or agent bearer. content type sniffed from magic bytes, not the header. accepted: wav, flac, ogg, mp3 (what `decodeAudioData` plays). returns `{asset:"sha256:...", bytes, content_type, existed}`.
  - `POST /api/assets/from-url` — `{url}`; https only, private/loopback hosts rejected, redirects not followed to a different host, same caps and sniffing. the import path for samples that already live somewhere (up service, library files).
  - `GET /api/assets/<sha256>` — public read by hash, immutable cache headers. same trust model as `p-<id>` read: unguessable identifier, no listing endpoint.
- caps (proposed defaults, oz ratifies): 10mb per asset, 500mb total store, write rate limit shared with project writes. over-cap fails closed with a named error; nothing partially stored.
- reference integrity: create/propose validation rejects a sample instrument whose asset does not exist, naming the hash. an asset referenced by any project version or pending proposal is never garbage-collected; unreferenced assets may be swept after a grace period (proposed 30 days) by a doctor-reported job, never silently.
- converter: sample instruments fetch their asset same-origin, decode, and populate the `Sample` model (baseNote/transpose/finetune/volume/panning/loop from json). a missing/undecodable asset degrades that one instrument to the fallback saw with a named warning; the rest of the song loads.
- frontend upload is a first-class surface, not an afterthought: drag-and-drop onto the instrument/sample area (plus file picker), upload progress, the uploaded sample associates to the selected instrument in the open project. ios empty file.type handled by extension with server-side content sniffing as the authority.
- mcp:
  - `trackist_asset_upload` — by url (preferred) or base64 for small one-shots under the mcp payload cap; returns the asset hash to reference.
  - `trackist_project_from_xrns` — xrns url/base64 in, project out: pattern grids convert to the loose pattern shape, each instrument's samples extract to assets, instruments associate by index. v1 takes the first sample per instrument; split maps/keyzones are named as dropped in the response warnings, not silently lost.
  - schema tool and validation extend to sample entries (asset existence checked server-side).
- born visible: asset store appears in `casu trackist doctor` (count, total bytes, unreferenced bytes) and the registry entry; no new subdomain, no new service — it is part of trackist like projects are.
- tests: upload/dedupe/sniff/cap tests, from-url guard tests (private host, redirect, oversize), reference-integrity tests, converter decode/fallback tests, xrns-to-project round trip on demo.xrns, headless proof a sample project opens and plays its actual samples.

## explicitly out of scope

- base64 sample audio embedded in song json (512kb cap, version duplication).
- sample-by-external-url as a stored reference (permanence/cors); url is an import path into the asset store only.
- multi-sample split maps/keyzones within a sample instrument, automation instruments/envelopes — later schema versions ride this shape. (meta instruments moved in scope, phase 1c.)
- full song/pattern server-side render/export; single-instrument bake (phase 1d) is in scope, rendering a whole project to audio is not.
- editor save-back (oz edits a loaded project and persists it) — named open call below, not smuggled into either phase.
- any mcp accept/reject tool; accept stays oz-session only.

## build notes (2026-12-23, phase 1-1d landed; canonical flip same night)

- canonical flip landed 2026-12-23 ~23:23 cst on oz authorization: service-channel deploy (registry a259d21; instrument-schema.json synced to canonical-statics, caddy `/api/templates` + `/api/assets/*` + `/instrument-schema.json` handles on trackist + tracker hosts, driver token observed live canonical, commit d4b8b7be) and frontend ingest bundle 17b1048da9954173 @ d4b8b7be activated (73 files, token_verified, previous bundle e74933fe is the rollback). switch mode prod before and after.
- verified live canonical after flip: instrument-schema.json 200 json, /api/templates returns both seeds, acid/phonk template pages 200, baked asset from e2e proposal #2 serves audio/wav (proposal left pending oz accept), mcp trackist_template_list + trackist_instrument_schema succeed canonical-side, smoke project + library player + chiptunes.json unregressed.
- mcp and backend schema fetches try canonical first, then preview (pre-flip scaffolding, now self-healed to canonical).
- seed templates authored through mcp: acid `p-51cf9c5dc5aa26212601`, phonk `p-477eae54a992decb962c` (second seed stands as phonk unless oz swaps it).
- input-modality slice (2026-12-23 late, oz-directed, preview-first): bottom-sheet note input follows the selected instrument — meta kit/layer/split turns the footer button and sheet into labelled pads (child + note + choke), anything else keeps piano/scale board; sidebar PADS tab folded into the sheet, no duplicate surface. opening a project selects the cursor track's `defaultInstrument`; switching tracks (keyboard crossing, tap/click into a track, nano track picker) selects that track's default, manual selection sticks until the next switch, no-default tracks leave selection unchanged. nano mouse wheel over a step scrubs the EDIT parameter by the drag quanta (notch = one unit, trackpad deltas accumulate, ctrl+wheel untouched, empty step place-then-adjust, never removes). root cause of the same-kick report: project load never set selection, leaving index 0 (a kit child) under the piano.

- sub-instrument pool slice (2026-12-23 late, preview batch with input-modality): frontend `93e8ef37` preview-deployed (driver token observed live preview, inst-3, schema json carries pool form); backend `d14ee14` + casu-mcp `b0d6018` committed/pushed, not deployed — backend dev unit is the same process canonical caddy proxies, mcp has no preview channel, so both deploys ride oz's canonical flip call. pool subs internally flagged instruments sharing audio/export index machinery; json/ui/export speak pool. templates still stored legacy-form until backend/mcp deploy, then re-authored pool-form via proposal (converter already normalizes them pool-form in the ui; accept is oz-session only). bake api: `pool_id` or `instrument_index`+`pad_note` exactly one source, agent proposal / oz direct unchanged, `bake:true` processed in `instrumentPool`.

- modality+pool canonical flip landed 2026-12-23 ~23:41 cst on oz authorization: backend driver dev deploy (`d14ee14`, healthz ok assets+node), casu-mcp deploy.sh from clean worktree at `b0d6018` (exit 1 at caddy reload, pre-existing log permission; service restarted, unauth 401, 12 tools, schema tool serves instrumentPool once canonical schema synced), frontend service deploy syncing pool-form instrument-schema.json (token commit 93e8ef37) + ingest bundle 1e2c4cfbd552237a @ 93e8ef37 inst-3 activated token_verified (71 files, pads.js gone; rollback bundle 17b1048da9954173 @ d4b8b7be). switch mode prod before and after. verified canonical: acid/phonk pages inst-3, /api/templates both seeds, schema json instrumentPool, smoke project + chiptunes.json + demo.xrns unregressed. pool bake round trip on throwaway p-9e5fee4c83a0ae77f998: pool_id kick baked to sha256:10e1b41f... proposal #5 pending, asset serves audio/wav canonical. templates re-authored pool-form as proposals pending oz accept: acid proposal #3, phonk proposal #4, both converter/validator warning-free (acid top kit+bass pool kick/snare/closed-hat/open-hat; phonk top kit/reese/fm bell pool 5 subs). bake proposal #2 on p-a047b17b4cd54b701d1e untouched, still oz's specimen.

## rollout

- phase 1: frontend converter + schema json (preview first), casu-mcp validation/schema/list tools, backend proposal patch + base-version. each surface preview/dev-proven before its canonical flip; flips are oz's call, batched or separate.
- phase 1b/1c/1d: live drum engine, meta instrument (kit/layer/split + pads), bake-instrument api with render-asset store, template instantiation/list + seed templates, preview-proven with a template-instantiated song built on a meta kit.
- phase 2 (when oz calls it): backend asset store (dev first, doctor-visible), converter sample fetch, frontend upload surface, mcp asset/xrns tools. canonical flip after a real sample project round-trips on preview.
- docs ride along: trackist readme, trackist-projects readme, casu-mcp connector doc trackist section, kb trackist entry — updated in the same feature sets, not after.

## open calls

- asset caps: 10mb/asset and 500mb total proposed; oz ratifies or adjusts.
- public-by-hash asset read vs authed read. proposed public, matching `p-<id>`; authed read breaks player links for anyone but oz.
- proposal tool naming: extend `trackist_pattern_propose` with patch payloads, or add `trackist_project_propose` and keep the old name as a deprecated alias. proposed: new name, alias kept.
- editor save-back: when oz edits a loaded `p-<id>` project, does saving write a new version directly (oz session), land as a self-proposal, or stay local-export only? proposed: direct new version under oz session, agent path unchanged. separate slice either way.
- preset ids: publish synth-lab presets in the schema json as referenceable ids, or params-only in v1? proposed: publish; agents compose better from named starting points.
- meta fallback: per-pad baked split-mapped fallback on xrns export (proposed, classic kit shape) vs silent degradation in other trackers. proposed: bake the fallback; silence where the kit was is a bad export.
- nested meta: depth cap 4 with cycle check (proposed) vs depth 1 only. proposed: cap 4, it costs a check, not a design.
- generator meta (arp/chord/strum): after kit/layer/split prove out (proposed), or in the same build? proposed: after; it is the only shape that rewrites note timing.
- second seed template: acid is proposed as one; oz picks the contrasting second (phonk skeleton exists as the smoke project lineage, chip, ambient, other).
- live engine order after drum: fm proposed next; oz reorders freely.
