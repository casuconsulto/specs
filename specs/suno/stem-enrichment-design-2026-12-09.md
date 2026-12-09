# stem enrichment for kinesys — design proposal

date: 2026-12-09
status: proposal only — for oz's call before anything is implemented.
no code changes ride along with this doc. no deploys, no renders,
no cache changes.
provenance: the take-44 v5 blockage (Dec 9, 2026) — the stem was
separated, the corrected timings were built and verified, and there
was no path to carry them into a render. the v5 unblock (option B,
cache-row replacement) is being done in parallel by another
coordinator; this design makes option B unnecessary next time.
sources read for this doc: `~/workspace/kinesys-service/worker.py`,
`server.py`, `pipeline/transcription_cache.py`,
`pipeline/align_subscriber.py`, `pipeline/align_whisperx.py`,
`pipeline/align_upload.py`, `pipeline/groq_transcribe.py`,
`~/workspace/suno/lyric-video/stupid-take44-v5-timing-changes.md`,
`stupid-take44-v5-timings.json`, `stupid-take44-v5-alignment.json`,
`dj-stupid-people-take44-v5.play`, and the beat-grid proposal
(`beat-grid-proposal-2026-12-08.md`) for the house style.

## tl;dr

every upload should get a vocal stem. the shape is a second
VM-side listener that mirrors the WhisperX align subscriber
exactly: it pulls the audio from the box, runs Demucs, transcribes
the isolated vocal with Groq, merges the stem timings with the
full-mix timings, and posts the merged result back to a new
`stem_timings` cache row. the worker prefers stem timings over
aligned over original. the job never waits on any of it — the
enrichment lands after the job is renderable, and the composer
offers it as a swap, the same way WhisperX refined timings arrive
today. the one hard part is the guard: the current guard assumes
an enrichment only re-times the original words, never adds any.
stem timings legitimately add words, so the guard becomes a
three-source merge — original timings + stem timings + lyric
sheet, with the lyric sheet as the arbiter of which words exist.
the calls oz has to make are in §6.

## 1. the problem: the v5 case study

take 44's v4 timings were regionally wrong against the actual
vocal — verse 2 ~1s late, the chanted chorus up to ~2s off, the
outro missing a whole third pass. the timing-accuracy check proved
it; the fix was a vocal stem, and the stem worked. the numbers:

- separation: Demucs `htdemucs`, 13m 59s for a 213s track on VM
  CPU, offline from the cached weights. vocals.wav 37.7MB,
  no_vocals.wav 37.7MB.
- fresh timing on the stem: Groq whisper-large-v3-turbo, no prompt,
  on the stem downmixed to mono 16kHz (6.8MB — the 37.7MB stem
  exceeds Groq's 25MB free-tier cap; Whisper resamples to 16kHz
  mono internally, so nothing is lost). three calls in the manual
  run: full stem (411 words) plus two tail slices that recovered
  the outro passes the full-stem call under-covered.
- the merge: 493 words vs v4's 469 — 292 changed ≥0.1s, 24 new
  outro pass-3 words (204.28–211.94), 436 stem-paired, 26
  interpolated, 31 kept at v4, 1 vetoed. monotonicity violations
  41 → 4. L53 "saves" settled (v4 was ~1.4s early). a new finding:
  L29 "ready to disappear" was ~1.1–1.3s early.
- the alignment built from the merged timings: 74 events (v4: 70),
  69 matched / 4 interp / 1 interp-head. the only staging change
  the v5 playbook needed: outro range `63..70` → `63..74`.

and then it blocked. the worker gets timings from exactly two
sources: a transcription-cache hit on key `(audio_sha256,
prompt_sha256)`, or a fresh full-mix transcribe. there is no
timings-upload or override input anywhere. all three ways in
failed:

1. **seed the cache** (`seed_cache_remote.py`): refuses — the key
   already exists. the no-clobber guard is explicit: "a re-run of
   authoring must never clobber a job's row".
2. **POST the v5 timings as the aligned row** (`POST
   /cache/aligned`): `store_aligned`'s guard pairs the submission
   against the original Groq row by LCS and emits exactly one
   output word per original word. run against the live original
   it produced 469 words with the pass 3 dropped entirely, and 2
   pass-2 head words guarded back to the Groq stub times. the
   guard assumes the aligner only deletes words, never adds them.
3. **a new cache key**: impossible legitimately. `clean_prompt`
   truncates the lyric sheet to its first 1000 chars, and the
   only v5 sheet change (the 4th quatrain) sits at the end — the
   74-line sheet hashes to the same prompt sha.

the service change exists to close this hole permanently: a
supported path for corrected timings to reach a render, for any
track, without hand surgery on the cache.

## 2. the listener: one pattern, one listener per enrichment

### recommendation: a second subscriber, mirroring the align subscriber

oz's sketch was "a listener on your VM that will pull down audio
files and run WhisperX on them or Demucs on them or whatever".
the honest shape of that is **one pattern, one listener per
enrichment** — not one merged process doing everything. the align
subscriber is proven and working; the stem step is ~5x slower
with different failure modes, and folding it into the align
subscriber would make every WhisperX alignment queue behind a
14-minute separation for no benefit. so:

- the **align subscriber stays exactly as it is** — untouched,
  same service, same state file, same endpoints.
- a new **stem subscriber** copies its shape wholesale: stdlib
  only, `http.client` (not urllib — urllib overwrites
  `Connection: close` and the VM egress truncates close-marked
  responses at ~1MB, measured Dec 7), SSE on `GET /events` with
  `last_event_id` replay, catch-up on reconnect, a 10-minute
  stream deadline that forces reconnect + catch-up, atomic state
  file, `Restart=always` systemd unit, reinstallable by
  `ensure-subscriber.sh` after a VM replacement (home survives,
  `/etc` does not — the existing pattern), watched by the
  5-minute watchdog cron (extended to cover both subscribers).

the extension point — oz's "or whatever" — is the pattern
itself. every enrichment is:

1. a VM-side subscriber that pulls audio via `GET /cache/audio`
   plus the timings it needs,
2. a `POST /cache/<kind>` endpoint,
3. a row type in the cache DB with a provenance block,
4. a precedence slot in the worker,
5. a timeline/stage-6 detail.

a third enrichment copies the stem subscriber. there is no plugin
system, no config file of enrichments, no generic runner — the
pattern is the framework, and it is deliberately small.

### what runs where

**the VM only.** the box (EC2 t3.micro, 909MB RAM, 526MB
available) cannot run Demucs — torch plus the htdemucs model
needs gigabytes — and it cannot run WhisperX align either, which
is why the align subscriber already lives on the VM. the Cloudzy
box (1GB RAM) likewise cannot. the VM is the only host with the
RAM (8GB), the models cached (htdemucs weights + the ~360MB
wav2vec2 align model in the hatch torch cache), and the Groq key
path. the box's role stays what it is: the API, the cache, the
guard, and the storage of record. the VM pulls out; nothing
pushes in — the box cannot reach the VM, the same direction the
align subscriber already uses.

### the per-key stem pipeline

for each new cache key, in order:

1. **skip-check**: `GET /cache/stem/{sha}/{prompt}` — 200 means
   already enriched, skip (a replayed event after a crash must
   not re-separate). 404 means work to do.
2. **fetch**: `GET /cache/timings/{sha}/{prompt}` (the original
   Groq words) + `GET /cache/audio/{sha}` (the full mix). same
   two fetches the align subscriber already makes.
3. **separate**: Demucs `htdemucs`, two-stems vocals, in the
   whisperx venv, as a subprocess (a torch crash cannot take
   the listener down — same as `align_whisperx.py`). offline
   from the cached weights; no downloads. measured 13m 59s for
   213s of audio (~4x realtime on VM CPU).
4. **transcribe the stem**: Groq whisper-large-v3-turbo, no
   prompt, browser user-agent, reusing
   `pipeline/groq_transcribe.py`'s `transcribe_via_groq` — the
   same call the service already makes, on the downmixed stem
   (ffmpeg to mono 16kHz; 6.8MB for a 213s stem, under the 25MB
   free-tier cap; Whisper resamples to 16kHz mono internally, so
   nothing is lost). **two calls, not one**: the full stem, plus
   a tail slice of the last 45s. the v5 manual run showed the
   full-stem call alone under-covers repeated outro material
   (411 words on the full stem; the slices recovered the outro
   passes). the two Groq outputs are merged by the same
   time-constrained pairing as §4. cost is ~$0.002 per call
   ($0.04/audio-hour) — negligible.
5. **merge**: the §4 guard/merge, run on the VM or the box —
   see §4.3 for the placement call.
6. **post**: `POST /cache/stem/{sha}/{prompt}` with the merged
   timings + provenance. the box guards, merges if needed, and
   stores. then advance `last_event_id` (atomic write).
7. **cleanup**: the temp dir goes away; the stems stay per §5.

catch-up: on start and every reconnect, `GET
/cache/unenriched` — keys with a transcription but no stem row —
mirroring `GET /cache/unaligned`. that covers rows that predate
the event log and events missed while down. a failed key is
logged and its event id still advances (the row stays
unenriched, so the next catch-up retries it) — with a cap, see
§6.4: max 3 attempts per key, then marked skipped with a reason,
so a track that will never separate doesn't burn 14 minutes of
CPU on every reconnect forever.

## 3. trigger: every upload, automatic

### recommendation: automatic for every upload, default on

oz said it plainly: "for anyone uploading an arbitrary track,
Demucs should run on it". so the stem subscriber triggers on
every `transcription-cached` event, the same event the align
subscriber already listens to. no per-job toggle at upload — the
uploader has no information to decide with, and the upload page
is busy enough already. the kill switches are service-side: an
env flag to disable the stem subscriber entirely, and the
watchdog can stop it the same way it stops the align subscriber.

the cost is bounded by the upload rate. this is a personal
service, a few tracks a day at most: ~14 minutes of VM CPU per
track, serialized FIFO behind other enrichments. at five uploads
in a day that is ~70 minutes of separation — the VM absorbs it
in the background.

### the invariant: the job never waits on enrichment

this is the same rule as align, and it is an invariant, not a
preference. the job is renderable at stage 3 (timings ready) on
the full-mix timings. the stem enrichment lands later and the
composer offers it as a swap (stage 6) when it arrives, exactly
the way WhisperX refined timings arrive today. if the subscriber
is backed up, the only effect is the swap offer arrives later.
nothing in `run_job` blocks on a stem row, and a missing stem
row is never an error — the worker falls through to aligned,
then original, exactly as it falls through to original today
when no aligned row exists.

two delivery paths, both required:

- **future jobs**: a job uploaded after the stem row lands
  cache-hits and renders from the stem timings directly — the
  worker prefers the stem row (see §4.4). no per-job action.
- **the triggering job**: the job that produced the audio is
  already prepared with full-mix timings in its `words.json`.
  the stem timings reach it through the composer's swap offer
  (stage 6), the same way the WhisperX swap works today — the
  swap recomputes entry start/end from line indices.

### the added-lines wrinkle (needs a call — §6.5)

enrichment can add lines. v5's alignment has 74 events where v4
had 70, and the v5 playbook needed one edit: outro `63..70` →
`63..74`. in the automatic flow, who makes that edit? the
timings know the new lines exist; the playbook doesn't. the
recommendation is: **the composer flags uncovered lines and the
user extends the section** — in the builder, one tap — because
staging new lines is an authoring decision (what moves do the
new lines get?), not a timing decision, and the machine should
not invent staging. the alternatives are auto-extending any
section range that ends at the old last line (magical, and wrong
whenever the added lines belong to a different section), or
falling back to default staging for uncovered lines (renders
something, but silently stages the new lines differently from
their neighbours). the flag-and-extend shape keeps the human in
the loop exactly where the decision lives.

## 4. the service input and the guard

### 4.1 recommendation: a new `stem_timings` row type

the worker's timings come from a new cache row, same key
`(audio_sha256, prompt_sha256)`, alongside the two rows that
already exist:

| row | what it holds | written by |
|---|---|---|
| `transcriptions` | the original Groq/local words | the worker, on transcribe |
| `aligned_timings` | WhisperX re-timed words | the align subscriber, via `POST /cache/aligned` |
| `stem_timings` | merged stem-corrected words | the stem subscriber, via `POST /cache/stem` |

the worker's precedence becomes **stem > aligned > original**.
the original is never overwritten — the house invariant, kept.
the aligned row is untouched. a future job cache-hits and gets
the best timings with no per-job action, and the job's status
records which row it rendered from (`stem_from`, alongside
today's `aligned_from`), so the provenance is auditable from
`GET /jobs/{id}`.

why not the other two shapes:

- **a per-job timings override** (`POST /jobs/{id}/timings`,
  or an upload field): direct, but it helps only that one job.
  the next upload of the same audio would render the old
  timings again, and the override bypasses the cache's
  provenance entirely. an override input is still worth having
  as a manual escape hatch (see §5, open questions) — but it is
  not the enrichment path.
- **fixing the aligned row's guard to admit added words**:
  conflates two different things in one row. a WhisperX
  re-timing and a stem re-transcription have different failure
  modes, different provenance, and different guards. one row
  with a `from` flag would work mechanically, but it would make
  the aligned row's meaning ambiguous ("aligned" would no
  longer mean "WhisperX re-timed the original words") and the
  guard would have to branch on provenance anyway. separate
  rows, separate guards, one precedence order.

### 4.2 the guard: from re-timing to a three-source merge

the current guard (`apply_guard` in
`transcription_cache.py`) is built for a re-timer: LCS-pair the
submission against the original by word text, emit exactly one
output word per original word, keep the original time for any
word moved >2s or dropped by the aligner, reject the whole
submission if fewer than half the original words pair. it exists
because WhisperX once placed outro "home." ~9s off — a forced
aligner will put a word on the wrong vowel rather than admit a
mismatch.

a stem transcription is not a re-timing. it is a **new
transcription of different audio**, and its word list differs
legitimately in three ways the current guard cannot express:
words the original missed (the outro 3rd pass), words the stem
missed (Groq-on-stem heard 411 words on the full stem vs 469
original — dense and overlapping sections lose words), and
mishearings (lie/life, waves/weighs, can't/can). so the guard
becomes a **merge**, and the lyric sheet becomes the arbiter:

1. **pairing — time-constrained LCS.** pair the original words
   and the stem words by text, but only within a 5-second
   window (the v5 method), plus same-slot pairing for
   mishearings — two words that differ in text but occupy the
   same time slot are the same sung word heard two ways. this
   is the v5 method, proven on the case study: 436 stem-paired
   of 469.
2. **paired words take stem times.** the stem is the better
   ear for onsets — the vocal is isolated, the instrumental
   is out. this is the whole point.
3. **unpaired original words keep original times.** the stem
   missed them; the full mix heard them. 31 words in v5.
4. **unpaired stem words are admitted only if the lyric sheet
   backs them.** an added stem word must match an unmatched
   lyric line — a line the original alignment left as `interp`
   — when the merged timings are run through
   `align_upload.py`. the v5 proof: L71–74 matched with frac
   1.0 / 0.86 / 1.0 / 1.0. an added word that matches no lyric
   line is a hallucination and gets dropped. this is the key
   rule: **the lyric sheet is the ground truth for which words
   exist.** neither transcriber gets to invent a word.
5. **the 2s guard stays, for paired words.** a paired word
   whose stem time is >2s from its original time keeps the
   original time — the same backstop as today. in v5 the real
   moves ran up to ~2.4s, but those were zero-duration stub
   replacements (v4's pass-2 head words at 199.45/199.47/199.49
   were never real timings), and stubs don't pair under the
   time-constrained LCS, so they take the local-validated times
   through rule 4's path instead of tripping the guard.
6. **the segment-boundary veto.** Groq stamps some words
   exactly 0.5s before a segment boundary and spanning it — a
   known artifact, not a real onset. a stem word carrying that
   signature **and** disagreeing with the original by >2s is
   vetoed (v5: six such stamps dropped outright). the veto is
   the specific artifact signature, not a vague "two sources
   agree" rule — because the aligned row is itself sometimes
   wrong (WhisperX was the biased source in v5), agreement
   between the original and the aligned row is not truth.
7. **coverage floor — the whole-row reject.** if fewer than
   half the original words pair, the submission is rejected
   whole, same threshold as today. a stem run that bad is
   unusable as a whole, not patchable word by word.
8. **monotonicity check.** the merged word list must be
   near-monotonic in time. v5 went from 41 violations to 4.
   a merge with many order violations is a broken pairing —
   reject the row, keep aligned/original.

what stops garbage, stated plainly: the coverage floor, the
monotonicity check, the lyric-sheet arbitration (no word gets
in that the lyrics don't contain), the 2s guard on paired
words, and the segment-boundary veto. and the last backstop is
structural: **a failed validation stores no row**, and the job
keeps aligned/original. enrichment fails safe; it never fails
a job.

### 4.3 where the merge runs

the WhisperX split is: the VM runs only the model and returns
finished timings; the box owns the guard, the merge, and the
storage. the stem merge should follow the same split — **the
box owns the merge** — for the same reason: the box holds the
original row and the lyric-derived alignment, so it can validate
against them; the VM holds neither. the stem subscriber posts
the raw stem transcription (both Groq calls' outputs) plus the
downmix provenance, and `POST /cache/stem` runs the merge in
`transcription_cache.py` next to `apply_guard`, where the next
enrichment reuses it instead of reinventing it. the one cost is
that the merge needs the lyric sheet — the box has it (the
job's `lyrics.txt`, via the job that produced the key), so the
endpoint resolves the sheet from the key's source job the same
way `GET /cache/audio` resolves the audio from the key's source
job today.

### 4.4 precedence, stated as a rule

worker cache-hit order: **stem_timings, then aligned_timings,
then transcriptions.** the status records which row the job
rendered from (`timings_source`: `stem` / `aligned` /
`original`, with `stem_from` / `aligned_from` provenance).
precedence is safe because storage is gated (§4.2): a stem row
only exists if it passed validation, so "stem wins" never means
"an unvalidated stem wins". a job prepared before the stem row
landed keeps its own `words.json` — the swap (§3) is how it
gets the stem timings, not a retroactive rewrite.

## 5. storage and retention

stems live on the **VM only**. the render uses timings, not
audio, so the stem never needs to leave the VM: it is produced
there from audio pulled via `GET /cache/audio`, and consumed
there by the Groq call and the merge. the box's disk (13G free)
is never involved, and the box's RAM (909MB) is never asked to
run a model.

the numbers: ~38MB vocals.wav + ~38MB no_vocals.wav per 213s
track (~75MB total). the VM has 86G free. at a few tracks a
week that is ~1GB a year; at a track a day, ~27GB a year. the
DB rows are small (a words.json is ~50KB; the transcriptions
DB is 807KB at 43 jobs) — no DB concern.

retention recommendation: **stems are a cache, not an
archive.** keep both stems per key on the VM, under
`data/stems/<audio_sha>/`, and prune on two triggers, whichever
comes first: keys with no job referencing them in 180 days, or
the stems dir passing 20GB (oldest first, `no_vocals.wav`
before `vocals.wav` — the vocal is the one a future
re-transcription needs; the instrumental has no consumer today
and is reproducible only by re-running the separation, which is
the honest cost of dropping it). the timings rows in the DB are
the permanent record — pruning a stem never loses a timing,
only the ability to re-transcribe without re-separating. the
prune is a small script + a cron entry, not a service feature.

## 6. failure modes

- **Demucs OOM or slow.** the VM has 8GB and the v5 run
  completed in 13m 59s, but peak RSS was never measured — the
  build measures it once (`/usr/bin/time -v` on the first
  automated run) and records it. on failure: the subscriber
  logs it, the key stays unenriched, the job keeps
  aligned/original. no retry storm: max 3 attempts per key
  (§2), then skipped with a reason, retryable only by a manual
  re-trigger.
- **stem transcription misses words.** expected, not a failure:
  Groq-on-stem heard 411 of 469 on the full stem. the merge
  keeps original times for unpaired words (rule 3), and the
  coverage floor is the backstop. the tail slice (§2, step 4)
  exists because the full-stem call under-covers repeated
  outro material.
- **stem transcription hallucinates.** the lyric-sheet
  arbitration (rule 4) drops added words that match no lyric
  line. a hallucinated repeat inside a paired region takes the
  stem time only if it pairs — a hallucination far from any
  original word doesn't pair, and one that pairs in the wrong
  slot trips the 2s guard or the monotonicity check.
- **stem timings worse than full-mix.** the merge is
  conservative by construction — it only changes what the stem
  plus the lyric sheet support. but "worse" is hard to detect
  automatically, so the human is the backstop: the triggering
  job's owner sees the swap offer with the pairing counts
  (stem-paired / interpolated / kept / vetoed) before accepting.
  for future jobs the stem row wins automatically — see §6.6
  for the question of whether a rejected swap should demote
  the row.
- **the subscriber dies / the VM restarts.** same as the align
  subscriber: `Restart=always`, the state file survives in
  home, the watchdog cron restores it, catch-up on reconnect
  re-processes any key missed while down. a key mid-separation
  at restart is simply unenriched — the next catch-up retries
  it (within the 3-attempt cap).
- **Groq down or the key missing.** the stem transcribe step
  fails, the key stays unenriched, the job keeps
  aligned/original. Groq never fails a job — the same rule as
  the worker's Groq path. the local fallback question (run
  faster-whisper small on the stem instead) is a build detail:
  the v5 manual run used local-small as a cross-check, not as
  a transcriber, and the stem Groq call is the proven path.
  local fallback is out of this design's scope; if Groq is
  down, enrichment waits.

### what the user sees

extend the upload timeline, don't add stages. the timeline is
six stages computed server-side (`_timeline` in `server.py`).
stage 4 is "refining timings" (WhisperX) and stage 6 is
"refined timings available". the stem enrichment folds into
both: stage 4's detail names both refinements and their states
("whisperx done · stem separating…"), and stage 6's detail
offers the stem timings when they land, with the pairing counts
as the evidence ("stem · 436 paired · 26 interpolated · 31
kept · 1 vetoed"). the composer swap offer gains the same
treatment: it offers stem timings alongside WhisperX refined
timings, with the counts shown, and the swap handles added
lines per §3's wrinkle (flag uncovered lines; the user extends
the section).

## 7. scope boundary

this is Demucs-only as the first enrichment, on the general
pattern of §2. the pattern is the extension point — "or
whatever" — and it is deliberately not a plugin system. what
the pattern buys: the third enrichment (beat detection, key
detection, the reactive audio variables from the beat-grid
proposal §9.3) copies the stem subscriber's shape and gets a
row type, an endpoint, a precedence slot, and a timeline detail,
without re-deciding the transport, the state file, the
catch-up, or the failure rules.

in scope for the build: the stem subscriber, the `POST
/cache/stem` endpoint + `stem_timings` row + merge, the worker
precedence change, the timeline/stage-6 details, the composer
swap offer for stem timings, the prune script + cron, the
watchdog extension.

out of scope: beat detection / bpm (beat-grid proposal §9.1,
its own pass), key detection (same), reactive audio variables
(same, bigger design), running Demucs on EC2 or the Cloudzy box
(can't — RAM), a local faster-whisper fallback for the stem
transcribe (Groq is the proven path; if Groq is down,
enrichment waits), a per-job timings override input (a manual
escape hatch worth having, but not the enrichment path — see
§8), any change to the align subscriber, any change to the
render path (the render reads `words.json` + `alignment.json`
exactly as today), and any public multi-user scaling (the
trigger and throughput answers assume a few tracks a day).

## 8. open questions (beyond the decisions in §6)

- should `POST /jobs/{id}/timings` exist as a manual escape
  hatch — a way to hand a job corrected timings directly,
  bypassing the cache? useful for one-off fixes (it would
  have unblocked v5 in minutes), but it bypasses the guard and
  the provenance, so it would need its own validation and its
  own audit trail. the design doesn't need it; the question is
  whether oz wants it anyway.
- the tail slice length (45s in §2) is a guess from the v5
  evidence (the outro passes were ~7s apart, the tail ~25s).
  the build should tune it against a second track with a
  repeated outro before locking it in.
- the exact prune thresholds (180 days / 20GB in §5) are
  placeholders — the VM has 86G free and the upload rate is
  low, so they can be set generously and revisited when the
  stems dir is actually big.
- the stem Groq call uses the free tier's 25MB cap, hence the
  mono-16kHz downmix. the dev tier is 100MB — if the downmix
  ever becomes a concern, the paid tier lets the full stem go
  up un-downmixed. the downmix loses nothing (Whisper resamples
  to 16kHz mono internally), so this is a non-issue unless a
  future enrichment wants the full-bandwidth stem.

## 9. what changes, per component

### 9.1 the service (EC2, `~/workspace/kinesys-service/`)

- `pipeline/transcription_cache.py`: new `stem_timings` table
  (same key, `stem_json`, provenance columns mirroring
  `aligned_timings` plus pairing counts); `store_stem` +
  `lookup_stem` + `list_unenriched`; the merge from §4.2
  (time-constrained LCS, lyric arbitration, 2s guard,
  segment-boundary veto, coverage floor, monotonicity check)
  next to `apply_guard`.
- `server.py`: `GET /cache/stem/{sha}/{prompt}`,
  `POST /cache/stem/{sha}/{prompt}`, `GET /cache/unenriched`;
  `_timeline` stage 4/6 details name both refinements; the
  worker's cache-hit order becomes stem > aligned > original,
  and the status records `timings_source` + `stem_from`.
- `worker.py`: the `_transcribe` cache-hit branch prefers the
  stem row; nothing else changes — the job still writes
  `words.json` verbatim from whichever row wins, and the
  first-word clamp + `align_upload.py` run after it unchanged.
- `pipeline/groq_transcribe.py`: reused as-is by the stem
  subscriber (no prompt, browser UA, 25MB cap); the downmix to
  mono 16kHz happens in the subscriber before the call.
- version bump + deploy through the existing path (the service
  deploys from the local repo; the box notes in the service
  README carry the procedure).

### 9.2 the VM (`~/workspace/kinesys-service/pipeline/`, run on the VM)

- new `stem_subscriber.py`, mirroring `align_subscriber.py`
  (stdlib only, `http.client`, SSE + catch-up + 10-minute
  deadline + atomic state file). per-key pipeline per §2.
- new `stem_enrich.py` (the per-key worker, run as a
  subprocess like `align_whisperx.py`): Demucs separation +
  stem downmix + the two Groq calls + the merge inputs.
  Demucs runs in the whisperx venv, offline from the cached
  weights — no downloads, ever.
- new `kinesys-stem-subscriber.service` + `ensure-subscriber.sh`
  updated to install both units; the watchdog cron extended to
  cover both subscribers; state file
  `data/stem-subscriber-state.json`.
- prune script + cron entry for §5.

### 9.3 the playground (`~/workspace/vercel-apps/kinesys/`)

- stage 4/6 details show the stem state (server-driven, so
  mostly a display change); the stage-6 swap offer covers stem
  timings with the pairing counts; the swap handles added lines
  per §3 (flag uncovered lines; the builder offers the
  section extension).
- the v4 checker (`check_stupid_take44_v4.py` and its siblings)
  is local tooling, not the service — but the build should make
  the checker read its expectations from the job's own
  alignment/timings instead of hardcoding v4's ("48 outro
  words", "467 words"), because enrichment changes those
  numbers by design. a checker that hardcodes the old count
  fails every enriched job.

### 9.4 what does not change

- the align subscriber, the WhisperX path, the Groq intake
  path, the render path, the DSL, the builder, the song
  payload shape. a job with no stem row behaves exactly as
  today. a playbook with no new lines compiles exactly as
  today.

## 10. decisions oz needs to make before the build starts

1. **listener shape**: one listener per enrichment (recommended
   — the align subscriber stays untouched, the stem subscriber
   mirrors it) or one merged listener doing WhisperX + Demucs?
2. **trigger**: every upload automatic, default on
   (recommended — what oz said) or a per-job opt-in toggle at
   upload?
3. **service input**: a new `stem_timings` row (recommended) or
   fold stem timings into the aligned row with a changed guard?
4. **precedence**: stem > aligned > original, automatic
   (recommended) or does the user choose per job?
5. **added lines**: composer flags uncovered lines and the user
   extends the section (recommended), auto-extend the section
   range, or default-stage the new lines?
6. **rejected swap**: if the triggering job's owner rejects the
   stem swap in the composer, does that demote the stem row for
   future jobs (recommended: yes — the human is the ground
   truth for their track), or does the row stand regardless?
7. **merge placement**: the box owns the merge (recommended —
   it holds the original row and the lyric sheet) or the VM
   posts a finished merged timings file?
8. **retention**: keep both stems per key on the VM, prune at
   180 days / 20GB (recommended) or delete `no_vocals.wav`
   after each run?
9. **stem transcription source**: Groq on the downmixed stem
   (recommended — proven in v5) or local faster-whisper small
   on the stem?
10. **build order**: stem subscriber + guard + row type first,
    composer swap second — or all at once? and does the manual
    timings-override escape hatch (§8) ride along or wait?
