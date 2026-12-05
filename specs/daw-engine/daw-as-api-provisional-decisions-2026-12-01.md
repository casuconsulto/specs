# daw as an api — provisional decisions for the bounded experiment

date: 2026-12-01
status: provisional, reversible — picked to unblock the first experiment, not settled
pairs with: `daw-as-api-spec-2026-11-30.md` (draft v0.1, 182 lines)
author: oz, with tacitus picking the temporary answers

## what this is

oz asked for temporary answers to the 11 open questions so antigravity can start working, with the explicit rule that we can revert any of them later.

rule for all of these: if a pick turns out wrong, reverting it is a decision change, not a rewrite. the bounded experiment is built so none of these picks get baked into the core shape.

the declarative/routing tension resolution from dec 1 is also accepted provisionally here: declarative gains conditional rules, routing lives in both schema kinds.

## bounded scope — what antigravity is actually building

implement only the signals core, in memory, no ui, no realtime.

- create / write / read / connect / disconnect
- group / place, plus the layered clock (musical / grid / micro)
- one driven instrument, one pattern
- prove it with one offline render to wav
- do not build skins, auth, or the full instruction set yet
- list every place where the spec forced a guess, and stop there

anything outside that scope is out, even if the spec mentions it.

## the picks — one per open question in the spec

### 1. minimum instruction set / api surface
freeze the v0.1 list exactly as written. no new ops during the experiment.
completeness test for this round only: can the frozen list do create track, place pattern, write notes, connect instrument, export wav? if yes, it passes for v0.1. if something is missing, log it as a gap — do not invent an op to fill it.

### 2. schema language
declarative only, in json, for the experiment.
the standard-daw schema is pre-loaded and is the only schema. `load_schema` accepts only that schema for now, anything else returns an error.
programmatic schemas are deferred entirely — see 11.

### 3. dsp execution model
lua (control) → engine api → faust (dsp) → wasm (sandboxed, portable), as in the spec.
two picks inside it:
- faust's own ui primitives (hslider / vslider / button) ARE the instrument's schema. one source of truth, no separate schema to drift.
- safety: a bad node fails alone. it outputs silence plus an error signal, the engine and the rest of the session keep running.
- audio-rate: a signal is audio-rate if it is connected to an audio-role input, control-rate otherwise. rate is inferred from the destination role at connect time, not stored on the signal.

### 4. project format — snapshot, log, or both?
both in spirit, snapshot only on disk for this round.
- save / load use a snapshot only: text manifest + audio blobs, content-addressed audio, references for schema-defined instruments, embedded faust source for bespoke ones.
- the transaction log exists in memory only, for rewind during the session. it is not persisted.
- on save, the log is cleared and the new snapshot becomes the base. you cannot rewind past a save.
reverting later means persisting the log. nothing in the snapshot format has to change to do that.

### 5. input
no live input at all for the experiment.
no audio input, no midi input, no monitoring path, no arming, no recording op.
input is `write` ops and file import of audio as a signal source only. the input story stays unwritten beyond that.

### 6. audio delivery
no streaming, no webrtc, no worklets.
delivery is offline render to a wav file on disk. `export` returns a file path. the client reads the file. that is the whole delivery mechanism for v0.1.

### 7. auth and api versioning
no auth. localhost, single user only.
api version is pinned to v0.1 and included in every call. a breaking change bumps the version, no compatibility layer yet.
federation / multi-user auth is out of scope until the engine works single-user.

### 8. tempo and time signature as signals
yes, both are signals.
tempo is a signal, time signature is a signal, both writable with `write`, mid-song changes allowed. beats-to-samples conversion is time-dependent and recomputed on change.
defaults for the experiment: 120 bpm, 4/4, constant unless written.

### 9. batch atomicity
all-or-nothing. if any op in a batch fails validation, the whole batch rolls back and nothing applies. no partial application.

### 10. anarchy mode's floor
anarchy mode is off for the bounded experiment — single user, no sync to fight over.
floor for when it turns on later:
- cannot destroy: transport, the active schema, the master bus, the project itself.
- rewind is batch-level only, not op-level.
- for now, only the owner can rewind. who else can rewind, and whether anyone can rewind anyone else's work, stays open.

### 11. programmatic schema sandbox
disabled for the experiment. declarative only, so there is no lua schema to sandbox yet.
when it turns on later, provisional sandbox: lua only, no filesystem, no network, no os access, engine api only, 100ms execution timeout. that part is a guess to revisit, not a decision.

## two extra picks from the instruction set notes

- **rewind granularity:** batch-level only. every applied batch gets one transaction id, `rewind` reverts to before that batch.
- **ids and addressing — settled by oz, dec 1 23:26 cst:** uuids are the elementary representation, stable across save / load. human names are labels / aliases only, never ids. `kind_n` (`pattern_1`, `track_2`, …) may be retained in metadata for serialized formats, for the user's benefit, but it is not the id.

## settled by oz, dec 1 23:26 cst — antigravity guesses reconciled

- **clock indexing:** 0-indexed globally. if people want 1-indexed, they build that into their schema. no 1-indexed display layer in the core.
- **tempo:** tempo is a signal. oz's words: "tempo is a signal. tempo is inherently constant. it may be for most cases but tempo automation and modulation is to be acceptable" — i.e. constant by default, automation / modulation of tempo allowed as a signal write.

## interpolation — oz, dec 2 01:38 cst

do not be opinionated about interpolation. the engine should offer different smoothing curves / interpolation processes as built-ins, and let the consumer define their own interpolation routine. interpolation is a pluggable function in the interpretation layer, not a fixed set (stepped / linear / bezier) chosen by the core. built-ins are examples / defaults only. a consumer-defined routine must be serializable in the project (reference vs embedded, like instruments) and deterministic, so offline renders stay reproducible.

## antigravity prompt — paste with the spec + this file

```
you have two files: the spec (daw-as-api-spec-2026-11-30.md, draft v0.1)
and the provisional decisions (daw-as-api-provisional-decisions-2026-12-01.md).
the decisions file overrides the spec only where the spec says "open".
everything in the decisions file is provisional and reversible — do not
treat a pick as settled design, and do not build extra machinery to
defend a pick.

build only the bounded scope in the decisions file: signals core in
memory, create / write / read / connect / disconnect, group / place,
layered clock, one driven instrument, one pattern, one offline render
to wav. no ui, no skins, no realtime, no live input, no auth, no
streaming, no programmatic schemas.

stop when the wav renders. list every place where the spec or the
decisions forced you to guess, and what you guessed. do not keep
going past the proof.
```

## what reverting looks like

- snapshot vs log: persist the log, keep the snapshot format.
- declarative-only schema: enable programmatic schemas, keep the declarative schema working.
- no live input / no streaming: add them as new delivery / input paths, do not rework the core.
- batch atomicity, tempo-as-signal, uuid ids: these are the hardest to revert — flag them first if the experiment strains against them.
