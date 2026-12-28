# ai-music detector — upload, assessment, confidence

provenance: `spec-provenance/ai-music-detector-provenance.md`.

status: draft spec, 2026-12-24. no build authorized yet. the detector
operationalizes a human listener's ai-music recognition intuition as
measurable features; the intuition is the hypothesis source, the
features are what ships.

provenance: [provenance/ai-music-detector.provenance.md](provenance/ai-music-detector.provenance.md)

## shape

a user uploads an audio file. the system returns an assessment:
a verdict on whether the recording is ai-generated music, a calibrated
confidence score, and per-signal evidence explaining which measured
properties drove the assessment. pro-transparency framing throughout:
the tool discerns origin, it does not grade worth; openly-presented ai
music is a legitimate input, not a violation.

non-goals: identifying which specific model/version generated a track
beyond what the evidence supports, artist attribution, copyright
determination, real-time/streaming detection in v1, a verdict on
non-music audio (speech, field recordings) — those abstain.

## output contract

```json
{
  "verdict": "ai" | "human" | "uncertain",
  "confidence": 0.0,
  "signals": [
    {"name": "voice-averaging", "score": 0.0, "evidence": "...",
     "spans": [[12.4, 18.1]]}
  ],
  "model": {"name": "...", "version": "...", "trained_on": "..."},
  "input": {"duration_s": 0, "sample_rate": 0, "channels": 0}
}
```

- confidence is calibrated: among inputs scored 0.8, roughly 80% are
  ai. uncalibrated scores are not shipped as confidence.
- `uncertain` is a first-class verdict with its own threshold band,
  not a failure. forcing a binary answer on out-of-distribution input
  is a defect.
- every signal carries human-readable evidence and time spans where
  applicable. a single black-box number with no decomposition does
  not meet the spec.
- the model identity and training-data summary travel with every
  assessment, so a score can be interpreted against what the detector
  has actually seen.

## signal modules

each module is independently measurable, independently evaluated, and
can abstain on input where it does not apply (e.g. lyric signals on
instrumentals). modules are added only when their feature hypothesis
survives evaluation on held-out data.

1. **voice averaging** — speaker-embedding drift across windows of a
   single vocal performance. hypothesis: generated voices drift toward
   other voices mid-performance in ways a single human singer's
   embedding trajectory does not.
2. **vocal timbre fingerprint** — embedding-space classification of
   vocal timbre, generated vs human. hypothesis: generator voices
   occupy a recognizable region. version-stability is an open
   question, evaluated per generator version.
3. **drum feel** — microtiming deviation from grid, velocity
   patterning, transient consistency across repeated hits.
4. **lyric register** — transcription, then lyric statistics:
   perplexity under a human-lyric language model, cliché/formula
   density, cross-track convergence of openings and phrases.
5. **human-presence markers** — positive evidence for human
   performance: long melismatic/sustained vocal runs, breath events,
   performance deviations that persist under polished production.
   this module scores presence, not absence of ai artifacts; the two
   directions have different failure modes and are reported separately.
6. **production/arrangement drift** — spectral and arrangement
   statistics over time; hypothesis held loosely, admitted only on
   evaluation evidence.

signals whose underlying intuition has no known measurable feature yet
(e.g. committed suboptimal musical choices) are recorded as open
research questions, not approximated by a proxy that measures
something else.

feature principle: length is the confound to distrust most; attend to
sonic structures, amplitude structure included. duration is excluded
as a model input and treated as low-priority evidence at most —
generated and human tracks differ in length for reasons of platform
and dataset construction, not of generation itself, and any feature
that scales with duration is normalized or rejected. other
trivial/global properties (overall loudness, peak level, sample rate,
file metadata) are likewise excluded and normalized away in
preprocessing, because they encode dataset provenance, not generation. but amplitude
*structure* is a candidate signal in its own right: envelope dynamics,
transient shape, decay curves, compression behavior, amplitude
modulation patterning — how level moves, not where it sits.
admissible features describe structure: spectral-envelope and formant
trajectories, harmonic relations, embedding trajectories over time,
microtiming patterning, amplitude-envelope structure, lyric structure.
every feature is audited for leakage from excluded properties (e.g. a
structural feature that secretly tracks overall loudness is rejected
or corrected).

## data

- ai side: documented generated tracks with known generator and
  version, multiple creators, multiple versions. single-creator or
  single-version training data produces a detector for that slice and
  must be labeled as such.
- human side: documented human recordings matched as closely as
  possible on genre, era, production polish, and vocal presence.
  era/production mismatch between classes is the primary confound:
  a detector that learns "old/obscure = human, modern/polished = ai"
  is measuring the dataset, not the music.
- provenance for every training item: source, label evidence,
  generator/version or release date. unlabeled-by-assertion items do
  not enter training.
- uploads are analyzed, not retained by default; retention for
  training requires explicit opt-in per upload.
- **paired regeneration data**: purpose-made human test songs (with
  and without lyrics) uploaded to the generator and regenerated as
  covers with minimal style tags, low variety/weirdness/style
  influence, and high audio influence (~80%). each pair shares
  composition, genre, era, and lyrics; the only systematic difference
  is the generator's transformation. this is the cleanest available
  isolation of generator artifacts from dataset confounds, and the
  difference between pair members is itself a training signal.
  constraints: cover artifacts are not assumed identical to
  from-scratch generation artifacts — transfer from paired-cover
  training to unpaired generated tracks is an explicit evaluation
  slice. slider settings are recorded per pair and swept as a
  dose-response variable (audio influence especially), not fixed
  silently. test songs are original material with clean rights.
  generation spends credits and follows the standing confirmation
  rule for exact settings.

## evaluation protocol

- splits are grouped, never random per-track: held-out creators,
  held-out generator versions, held-out genres, held-out eras.
  a random split measures memorization of the dataset's slices.
- reported metrics: accuracy at the shipped thresholds, abstention
  rate, calibration curve, false-positive rate on human recordings
  (the costly error), per-genre and per-version breakdowns.
- adversarial/robustness checks: re-encoding, loudness normalization,
  trimming, heavy processing of human voices, physical-model voices,
  quantized/polished human production. each is a named test slice,
  not an afterthought.
- a blind human calibration set (paired generated/human tracks,
  verdicts before reveal) is maintained as a sanity reference for
  what the intuition achieves; the detector is compared against it,
  not trained on its answers.
- no capability claim ships beyond the slices evaluated. "detects ai
  music" without a slice qualifier is not a permitted claim.

## architecture

- upload endpoint, lazy backend: analysis runs on demand, no
  always-on model process per tenant; model loads on first request,
  idle-evicted. static-first frontend, mobile-first, drag-and-drop
  upload.
- feature extraction modules behind adapters; the assessment core
  consumes signal scores and evidence, never raw provider shapes.
- deterministic where possible: same file + same model version =
  same assessment. model versions are immutable once shipped.
- assessments are stored only with the uploader's consent; the
  default response is computed and returned, not logged with content.

## slices

1. dataset audit: what documented generated/human corpora exist,
   licensing, genre/era/version coverage, confound analysis.
2. feature prototypes on a small verified set: voice-averaging and
   drum-feel first (most measurable), lyric register second.
3. evaluation harness with grouped splits and calibration reporting,
   before any model is called a detector.
4. assessment service: upload, per-signal evidence, calibrated
   confidence, abstention. preview first.
5. human-presence module and remaining signals, each admitted on
   evaluation evidence.

## open questions

- which generator/version slices v1 claims, and how the claim is
  worded to users.
- whether vocal timbre fingerprint survives generator version changes
  or must be retrained per version.
- a measurable feature for committed suboptimal choice, if one exists.
- confidence presentation: numeric, banded, or both; what abstention
  looks like in the ui without reading as failure.
