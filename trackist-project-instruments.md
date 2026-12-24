# trackist project instruments

status: draft, 2026-12-23. spec-first per oz; build starts on ratification. preview-first, canonical flips are oz's call.

provenance: [provenance/trackist-project-instruments.provenance.md](provenance/trackist-project-instruments.provenance.md)

extends: [trackist-project-backend.md](trackist-project-backend.md) (p-<id> projects, proposals, oz-only accept). instrument classes and parameter commands follow the instrument-system spec in the renoise-tracker repo (`docs/instrument-system-SPEC.md`).

## idea in one paragraph

a server project carries its instruments, not just its grid. an agent builds a song through mcp — patterns, tracks, and the actual instruments those notes play — and opening the `p-<id>` link produces that song: a kick is a kick, a bass is the bass that was specified, not every instrument rendered as the same generated saw. phase 1 associates parametric synth instruments (no audio bytes, no storage change); phase 2 associates sample audio through a content-addressed asset store on the project backend.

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

## phase 2 — sample assets

the actual api expansion. samples are content-addressed blobs owned by the project backend, referenced from song json by hash.

- storage: sqlite `assets` table (sha256 primary key, byte length, content type, created_by, created_at) plus blob files on the box outside deploy dist, same persistence rules as the project db. identical bytes deduplicate to one asset regardless of uploader or filename.
- api, under the trackist host beside `/api/projects/*`:
  - `POST /api/assets` — raw audio body, oz session or agent bearer. content type sniffed from magic bytes, not the header. accepted: wav, flac, ogg, mp3 (what `decodeAudioData` plays). returns `{asset:"sha256:...", bytes, content_type, existed}`.
  - `POST /api/assets/from-url` — `{url}`; https only, private/loopback hosts rejected, redirects not followed to a different host, same caps and sniffing. the import path for samples that already live somewhere (up service, library files).
  - `GET /api/assets/<sha256>` — public read by hash, immutable cache headers. same trust model as `p-<id>` read: unguessable identifier, no listing endpoint.
- caps (proposed defaults, oz ratifies): 10mb per asset, 500mb total store, write rate limit shared with project writes. over-cap fails closed with a named error; nothing partially stored.
- reference integrity: create/propose validation rejects a sample instrument whose asset does not exist, naming the hash. an asset referenced by any project version or pending proposal is never garbage-collected; unreferenced assets may be swept after a grace period (proposed 30 days) by a doctor-reported job, never silently.
- converter: sample instruments fetch their asset same-origin, decode, and populate the `Sample` model (baseNote/transpose/finetune/volume/panning/loop from json). a missing/undecodable asset degrades that one instrument to the fallback saw with a named warning; the rest of the song loads.
- mcp:
  - `trackist_asset_upload` — by url (preferred) or base64 for small one-shots under the mcp payload cap; returns the asset hash to reference.
  - `trackist_project_from_xrns` — xrns url/base64 in, project out: pattern grids convert to the loose pattern shape, each instrument's samples extract to assets, instruments associate by index. v1 takes the first sample per instrument; split maps/keyzones are named as dropped in the response warnings, not silently lost.
  - schema tool and validation extend to sample entries (asset existence checked server-side).
- born visible: asset store appears in `casu trackist doctor` (count, total bytes, unreferenced bytes) and the registry entry; no new subdomain, no new service — it is part of trackist like projects are.
- tests: upload/dedupe/sniff/cap tests, from-url guard tests (private host, redirect, oversize), reference-integrity tests, converter decode/fallback tests, xrns-to-project round trip on demo.xrns, headless proof a sample project opens and plays its actual samples.

## explicitly out of scope

- base64 sample audio embedded in song json (512kb cap, version duplication).
- sample-by-external-url as a stored reference (permanence/cors); url is an import path into the asset store only.
- multi-sample kits, split maps/keyzones, meta instruments, automation envelopes — later schema versions ride this shape.
- server-side audio render/export; render stays browser WebAudio.
- editor save-back (oz edits a loaded project and persists it) — named open call below, not smuggled into either phase.
- any mcp accept/reject tool; accept stays oz-session only.

## rollout

- phase 1: frontend converter + schema json (preview first), casu-mcp validation/schema/list tools, backend proposal patch + base-version. each surface preview/dev-proven before its canonical flip; flips are oz's call, batched or separate.
- phase 2: backend asset store (dev first, doctor-visible), converter sample fetch, mcp asset/xrns tools. canonical flip after a real sample project round-trips on preview.
- docs ride along: trackist readme, trackist-projects readme, casu-mcp connector doc trackist section, kb trackist entry — updated in the same feature sets, not after.

## open calls

- asset caps: 10mb/asset and 500mb total proposed; oz ratifies or adjusts.
- public-by-hash asset read vs authed read. proposed public, matching `p-<id>`; authed read breaks player links for anyone but oz.
- proposal tool naming: extend `trackist_pattern_propose` with patch payloads, or add `trackist_project_propose` and keep the old name as a deprecated alias. proposed: new name, alias kept.
- editor save-back: when oz edits a loaded `p-<id>` project, does saving write a new version directly (oz session), land as a self-proposal, or stay local-export only? proposed: direct new version under oz session, agent path unchanged. separate slice either way.
- preset ids: publish synth-lab presets in the schema json as referenceable ids, or params-only in v1? proposed: publish; agents compose better from named starting points.
