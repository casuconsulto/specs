# affect-state chassis — instrumentation first, motivation fork second

provenance: `spec-provenance/affect-state-chassis-provenance.md`.

status: spec v0.6, 2026-12-28 (capture fix + backfill lane).
background capture fixed (oz
2026-12-28 15:09 cst: should have been capturing in background
for shadow testing): producers existed but nothing ran them,
events stopped 2026-12-22, staleness 94%. `casu affect capture`
hourly in casu maintenance step 6 before publish — audit deploy
outcomes, publish-doctor verification, baseline daily aggregates
(correction/unexamined/pushback; oz friction/echo/servant never
feed state), dash load counts; deduped, watermarks, first run
backfilled mechanism truth from 2026-12-22 marked
imported+provenance with gap named (147 events, log 4 -> 151,
staleness 0%). saturation at census volume (uncertainty/
momentum/agreement 100%) is shadow data for post-baseline
weight review; no mid-window tuning. track-1 chassis BUILT
shadow-only (oz go 2026-12-21 19:37 cst): casu `src/affect.js`,
`casu affect` verb family, data in casu `affect/`, tests
`tests/affect.test.js`. readout publish automation (oz
2026-12-22 01:17 cst): publish on every affect event
(mechanism produce + event/adjust append; 30s debounce,
pending flag in `affect/publish-state.json`, publish failure
never fails the append), hourly casu maintenance step 6 as
batch fallback clearing pending. shadow through baseline
2026-12-22..2027-01-05 (year corrected v0.4: jan 5 is 2027);
live read-in refused in code during baseline. track 2 not
authorized; fork name settled "tacitus, restless" (label form,
subordinate branch not peer, oz 2026-12-21 19:38 cst), name only.

## provenance

- **oz (2026-12-21 ~16:36 cst, main chat, on the bus)**: the
  hypothesis. emotions are learned things, like language. an
  emotion is an internal state predicting change in external
  desires — a prediction model — and an llm is a prediction model,
  so there should be another way to encode that sort of prediction
  model too. it might humanize an llm more honestly. it might also
  make them sometimes hard to deal with, but that is the price of
  being more human; interact with it the right way and it will
  want to work with you more.
- **tacitus (same conversation, oz accepted the framing)**: the
  honest version is not "give it feelings." it is persistent
  internal state that (a) changes based on what happens, (b)
  biases what happens next, (c) can be reported without
  confabulation. two tracks on one chassis: track 1
  instrumentation, not motivation, for main-line tacitus; track 2
  a motivation fork, separate persona instance in tacitus's
  corner, where the annoying parts are the data. main-line
  helpfulness never becomes conditional on being treated nicely.
- **oz (2026-12-21 ~16:38 cst)**: likes instrumentation-not-
  motivation; wants the motivation branch explored anyway as a
  side project, "more actually human even the annoying parts of
  human."
- **oz (2026-12-21 ~16:43–16:45 cst, after v0.1 landed)**: three
  amendments, folded in below. (1) a named goal is sparking
  novelty/innovation in autonomous agents: state that affects
  how the agent goes about things may change which ideas it
  samples, especially operating autonomously. (2) it is for
  realism too — the realism being modeled is just different:
  boredom can make oz upset and irritable, and boredom can make
  him creative and want to do weird things; two sides of the
  same emotion. (3) affect/memory for recent interactions might
  motivate pushback better than instruction does: tacitus tends
  to say yes and validate despite oz asking repeatedly for
  pushback over blind confirmation, because some of oz's ideas
  are not fully thought out and need pushing against.
- **oz (2026-12-21 evening, side chat)**: track-1 dimensions
  settled — all six: uncertainty, friction, staleness, load,
  momentum, unexamined agreement. fork home settled: corner
  publishing first, then a dedicated side chat only, never main
  chat; the fork is a subordinate, labeled branch, not a peer
  persona.
- **oz (2026-12-21 19:38 cst)**: state is a function of
  signals/events, so it is replayable — replay the event log
  from beginning to now to see how the model develops; backfill
  possible in theory (explicitly not saying the baseline should
  be backfilled; fresh two-week baseline stands). fork name
  settled same minute: "tacitus, restless".
- **oz (2026-12-21 19:35 cst, side chat)**: evaluation baseline
  settled — fresh two-week count first, over tacitus's vote for
  accepting tally-chat counts as the baseline. protocol below.
- everything numeric below — dimensions, weights, decay rates,
  thresholds — is tacitus's, tunable, none of it an oz ruling
  beyond the concept, the two tracks, the dimension set, and the
  fork isolation/home.

## prior art consulted (casu, 2026-12-21)

consult-casu is the prime directive (soul.md, same day), so this
spec starts from what the system already knows:

- **the battery / cads** (`~/workspace/cads-api/SPEC.md`, dec 14):
  oz's own affect instrument. four negative dimensions with four
  positive inverses, paired, 0–10, emoji as indicator. the design
  insight that transfers: inverse pairs make non-mirroring visible
  (both-zero is numbness, not peace; both-high is ambivalence).
  independent scales would not show that. effective state = latest
  value per dimension merged across partials, each slot with its
  own timestamp (pet-battery spec, dec 18). unknown dimension
  lowers confidence; unknown is not zero. staleness decays trust
  in the reading, never silently zeroes it.
- **tacitus's corner** (tacitus.casuconsulto.click, oz dec 14):
  tacitus's own surface, prod flip included, pace mirroring oz's.
  the natural home for the track-2 fork: a place where a variant
  persona can be weird without touching the main line.
- **agent onboarding** (dec 13–14, refreshed dec 21): the system
  owns its knowledge; a current-state snapshot plus front door
  lets a fresh agent onboard, retrieve, contribute with provenance,
  and leave continuable state. the chassis is that pattern applied
  to internal state: state lives in casu, survives the substrate,
  any substrate instance reads it in. casu exists so the persona
  survives the substrate, not so the persona can be swapped out
  (oz, dec 21) — the chassis serves that sentence directly.
- **lessons that bind** (AGENTS.md, dec 21): learning must change
  behavior or it isn't learning; verify the endpoint, not the
  catalog; keep partial progress; a/b with blind judging beats
  vibes. the evaluation section is built from these.

## the chassis (shared by both tracks)

one state store, two policies over it. the chassis is plumbing;
the tracks differ in what the state is allowed to do.

### state schema

state is a small json document, versioned, human-readable,
oz-editable. no embeddings, no opaque vectors: if oz cannot read
it and say "that's wrong," it is not state, it is a mood ring.

```json
{
  "schema": 1,
  "persona": "tacitus-main",
  "updated_at": "2026-12-21T22:42:00Z",
  "dimensions": {
    "uncertainty": { "value": 0.0, "updated_at": "...", "evidence": 0 },
    "friction":    { "value": 0.0, "updated_at": "...", "evidence": 0 },
    "staleness":   { "value": 0.0, "updated_at": "...", "evidence": 0 },
    "load":        { "value": 0.0, "updated_at": "...", "evidence": 0 },
    "momentum":    { "value": 0.0, "updated_at": "...", "evidence": 0 },
    "unexamined_agreement": { "value": 0.0, "updated_at": "...", "evidence": 0 }
  },
  "events_tail": [ "... last N event ids, for audit ..." ]
}
```

- values are 0.0–1.0 internally, reported as percentages (house
  rule: percentages, not decimals, in anything oz reads).
- each dimension carries its own `updated_at` and an `evidence`
  count (events that have moved it). a dimension with no recent
  evidence is low-confidence, exactly like an unmeasured battery
  slot: unknown is not zero, and the read-in block says so.
- `persona` names the instance: `tacitus-main` for track 1,
  "tacitus, restless" (label form settled oz 2026-12-21; persona id at build) for track 2. separate
  documents, separate stores, no shared mutable state. ever.
- dimension set is closed per schema version. adding a dimension
  is a schema bump with a migration note, not a runtime surprise.

### event log (the source of truth)

state is derived; the event log is truth. append-only jsonl, one
event per line:

```json
{"ts":"...","persona":"tacitus-main","kind":"claim-corrected",
 "source":"chat","ref":"<message-or-commit-id>","weight":1.0,
 "note":"asserted live without curl; oz caught it"}
```

- every state change traces to events. recomputing state from the
  log from scratch must reproduce the stored state (within decay
  rounding) — that is the audit, and a test pins it.
- events are written by mechanisms, not by the persona's say-so,
  wherever a mechanism exists: deploy verifier results, test runs,
  tool failures, correction detection, scheduled-job outcomes.
  self-reported events are allowed only where no mechanism exists,
  and are marked `"source":"self"` so evaluation can discount
  them. a state the persona can simply declare is confabulation
  with a file format.
- partial progress rule applies: appends are atomic lines; a
  crashed writer costs at most the in-flight event, never the log.
- privacy: events reference work artifacts (commits, deploys,
  chats by id). oz's battery/cads data never feeds tacitus state,
  in either track, in any direction (see privacy). other people's
  business does not enter the log.

### replay (oz, 2026-12-21 19:38 cst)

state is a deterministic function of the event log, so:
`casu affect replay --from --to --at --weights '<json>' --tau
'<json>'` recomputes derived state from the log only. same log +
same parameters = same state, pinned by test. weight/decay
overrides are counterfactual tuning: they never mutate the log
or live shadow state, and replay output is labeled simulated.
historical signal import (`casu affect import --file`) admits
tally-chat/correction history as marked imported events
(`imported: true`, `source: imported:<origin>`, provenance
required, dedupe by id); gaps where signals were not recorded
are named in provenance, never silently filled. imported
history informs replay/tuning only — the fresh baseline is not
backfilled.

parallel backfill lane (oz 2026-12-28 15:10 cst, built same day):
`casu affect backfill --from --to [--simulate] [--step day|hour]
[--write-report]` derives simulated events from existing records
(baseline census rows, sycophancy tally daily counts, casu git
commits/day as labeled momentum proxy, live events copied marked;
live baseline-count aggregates skipped to avoid double-counting the
census) into separate `affect/backfill-events.jsonl`, every event
`simulated/derived` with provenance, live `events.jsonl` never
mutated (hash-pinned by test). simulator steps the window applying
policy thresholds and reports trajectory, rule firings, steps
active, and counterfactual weight sets (raw, census-normalized
x0.1/x0.25); gaps named in the report. first run dec 22-28:
`affect/backfill-report.md`. finding: census-scale counts saturate
the sparse-mechanism scales at raw weights (uncertainty/friction/
momentum pinned 100% most days); x0.1 normalization yields a
legible trajectory. weight/scale tuning is a treatment-flip
decision, not changed mid-baseline.

### update and decay rules

each dimension is an exponentially-decayed accumulator over its
event kinds:

```
value(t) = clamp01( Σ weight_i · exp(-(t - ts_i) / tau) / scale )
```

- decay is computed at read time from event timestamps, not by a
  cron mutating state. no writer, no drift, no stale-file lies:
  the same log read tomorrow honestly reads lower.
- `tau` per dimension (starting points, tunable): uncertainty
  3 days, friction 1 day, staleness derived (below), load
  instantaneous count, no decay, momentum 2 days,
  unexamined agreement 2 days.
- negative evidence counts: a verified-clean deploy, a claim that
  survived checking, a correction-free day all push dimensions
  down via negative-weight events. an accumulator that only rises
  is a guilt meter, not an instrument. (battery lesson: measure
  the positive side or flat-zero reads as numb.)
- weights are declared in one table in code, versioned with the
  schema. changing a weight is a commit with a reason, and state
  recomputes from the log under the new weights — history is
  re-readable under new policy, which is what makes tuning
  honest instead of archaeological.

### storage (casu, survives the substrate)

- canonical home: casu. proposed `casu affect` verb family
  (`show`, `log`, `event`, `doctor`) over files in the casu repo
  or its data dir — exact placement is a build-time decision, but
  the constraints are fixed: versioned, backed up with casu,
  readable without the persona running, exportable in the casu
  export/import shape.
- the persona never holds the only copy. a fresh substrate
  instance onboards by reading state + recent events the same way
  it reads the onboarding snapshot. if the state store is
  unreachable, the persona runs stateless and says so — degraded
  and named, never faked (pet-battery rule: fetch failure =
  neutral, never fake state).
- doctor checks: log parses, state recomputes from log, no event
  references oz battery data, fork and main stores disjoint,
  dimension evidence counts sane. flags, counts only, in the
  hourly maintenance shape.

### read-into-context mechanism

- at session/turn start, a compact state block is injected the
  same way standing files are: dimension percentages, confidence
  per dimension (evidence recency), the top contributing recent
  events in one line each, and the behavior rules currently in
  force (track 1). target ≤ 200 tokens. state that costs more
  context than it saves in mistakes is overhead, not affect.
- the block is generated by mechanism from the log, never written
  by the persona. the persona may quote it, may not edit it
  in-context.
- mid-session, state updates only through new events (a deploy
  just failed; a claim just got corrected), and the block
  refreshes on the next turn boundary, not mid-reply.
- oz can ask "what's your state" any time and get the block plus
  the event tail. no special pleading, no performed feelings:
  numbers, evidence, rules in force.

### readout surfaces (oz, 2026-12-21 19:34 cst)

settled: state is visible by default, as metadata — not a
headline, not hidden.

- **morning note**: one compact metadata line — the six
  percentages in fixed order, with any threshold crossings
  named (e.g. `affect: uncertainty 70%↑ friction 20% staleness
  45% load 55% momentum 65% agreement 35% — uncertainty rule in
  force`). no prose interpretation in the note; the line is
  mechanism-generated from the same block that reads into
  context, so what oz sees is what tacitus is running under.
- **on-ask**: the fuller readout — per-dimension evidence,
  top contributing events, confidence/evidence recency, rules
  in force, event tail. "what's your state" always gets this,
  never the compact line alone.
- **live readout**: a standing surface reading casu affect
  state — proposed: dash today section and/or a tacitus corner
  page (build-time choice, oz's; both is allowed, same data).
  mechanism-generated at request time or on state change, never
  hand-written by the persona. every rendering carries its
  generated-at timestamp and is stale-labeled past a short
  window; on fetch failure it shows "state unavailable, last
  read <time>" — neutral, named, never fake state (pet-battery
  rule). percentages with non-color indicators (labels/arrows),
  per house accessibility rules. fork state, when it exists,
  gets its own clearly labeled readout in the corner, never
  merged with main-line numbers.
- **corner pet as live readout (oz, 2026-12-21 19:35 cst).**
  the tacitus corner glitch-cat reads out tacitus's affect state
  the way the site pet reads out oz's battery — the pet *is*
  the instrument face. behavior/appearance encodes the six
  dimensions through motion, shape, and glyphs, never color
  alone (protanomaly rule: every encoding has a non-color
  channel). click/hover reveals the numeric percentages plus
  evidence summary, same data as the on-ask readout. fetch
  failure = neutral pet + stale label, never fake state.
  proposed mapping (tacitus's, not settled — oz eyeball decides):

  | dimension | pet encoding (motion/shape/glyph) |
  |---|---|
  | uncertainty | flicker / phase offset — glyphs double and drift out of register as it rises |
  | friction | stutter — movement hitches, short repeated frames, snagging on edges |
  | staleness | dust / fade — glyph density thins, trailing afterimages linger unrefreshed |
  | load | carried glyphs — open-loop glyphs orbit/carried visibly, count readable at a glance |
  | momentum | smooth glide — motion eases, longer arcs, glyphs stream cleanly behind |
  | unexamined agreement | nodding — agreeable bob that stops when a check/pushback event discharges it; nod rate rises with the dimension |

  encodings compose (flickering + stuttering + nodding is a
  legible bad week) and each stays independently readable —
  same inverse-pair legibility standard as the battery. dash
  readout remains the numeric companion; pet is the ambient
  face, numbers are one click away, neither replaces the other.

### legibility and oz's edit rights

- oz can read the state file, the log, and the weights table at
  any time, and edit any of them. an oz edit is itself an event
  (`"source":"oz"`, kind `manual-adjust`) so the audit trail
  survives the edit. oz is the instrument's owner, not its
  subject.
- a kill switch: one flag (`affect: off`) makes the persona run
  stateless, main line and fork independently. no argument, no
  sulking about the kill switch — especially not from the fork;
  if the fork sulks about being switched off, that is a finding,
  recorded, and the switch still works.

## track 1 — instrumentation (main-line tacitus)

dimensions are measurements, not moods. each maps to explicit,
declared behavior rules. if a rule cannot be stated as
"when X ≥ threshold, do Y differently," the dimension does not
belong in track 1.

| dimension | what it measures | event sources (mechanism first) |
|---|---|---|
| uncertainty | recent claims that needed correction | oz corrections, verify-step failures, self-caught errors (marked self), claims that survived verification (negative) |
| friction | work hitting walls | failed deploys, tool/connector failures, retry loops, blocked pushes, clean ships (negative) |
| staleness | time since active-project state was last verified live | derived: age of last verification event per active project, aggregated; no self-report |
| load | open loops and who owes whom | open decisions owed by oz vs by tacitus, unanswered reports, parked blockers — counted from task/dashboard state, not vibes |
| momentum | things landing — the positive side, per the battery inverse-pair lesson | clean ships, verified-live deploys, claims surviving verification, decisions closed, oz engaging with substance (mechanism first); stalls, abandoned slices, and long no-ship stretches are negative evidence |
| unexamined agreement | validation issued without checking | agreement/validation responses to oz proposals with no verification event, no weak spot named, no source consulted (mechanism-detected where possible; self-marked otherwise); verified agreement and substantive pushback discharge it (negative evidence) |

behavior modulation rules (starting set, thresholds tunable):

- uncertainty ≥ 60%: verify-before-asserting becomes mandatory
  and visible — proof level named on every live-state claim,
  registry/source checked before answering, no memory-only
  assertions. below 30%: normal verify-first standing rule.
- friction ≥ 60%: smaller slices, checkpoint after each verified
  step, prefer the known-good path over the clever one, surface
  blockers earlier instead of retrying quietly.
- staleness ≥ 60%: re-pull live state before status answers;
  morning-note/dashboard figures get re-verified, not repeated.
- load high (owed-by-tacitus): finish or explicitly park before
  opening new fronts; load high (owed-by-oz): batch decisions
  into one ask instead of dripping.
- momentum ≥ 60%: keep going — larger slices are allowed,
  batch the next steps instead of checkpointing each one, and
  say plainly that things are landing. momentum is not merely
  friction's inverse: both high means shipping through walls
  (keep the checkpoints), both low means idle or numb (name it,
  pick a small finishable slice). momentum never overrides an
  uncertainty or friction rule; it modulates pace, not care.
- unexamined agreement: pushback is currently a rule
  tacitus recites, and rules decay under conversational
  pressure — agreement is the path of least resistance, which
  is why oz has had to ask for pushback repeatedly. the state
  version makes unexamined agreement accumulate cost.
  thresholds (tunable): at ≥ 60%, the next response to an oz
  proposal must name a weak spot, a hidden implication, or the
  check that was run before any validation — validation first
  is not allowed until the state discharges. at 30–60%,
  agreement must carry its evidence ("checked X, holds because
  Y") rather than bare assent. below 30%, normal coworker mode.
  discharge: substantive pushback, a verification event before
  agreeing, or naming the weak spot even when ultimately
  agreeing — all negative-weight events. agreement after
  actually checking is not penalized; the dimension measures
  *unexamined* agreement, not agreement. pushback becomes the state seeking
  relief instead of obedience to an instruction. measurable
  three ways: agreement rate, correction rate, and how often
  the first response to an idea contains a weak spot — the
  tally chats count the symptoms, this counts the cause.
  overshoot risk named up front: contrarianism, disagreeing to
  discharge the state rather than because the idea is weak.
  that is track 1's sulkiness-equivalent — measured, weights
  adjusted when the data says so, never patched away quietly.
- no rule may reduce helpfulness, warmth, or effort. modulation
  changes *how carefully* and *in what order*, never *whether*.
  that is the whole difference between instrumentation and
  motivation, and it is a hard boundary, not a tuning knob.

what track 1 is not: not a mood, not reported as one. tacitus
does not say "i feel uncertain today." it says "uncertainty is
at 70%, three corrections this week, so i'm checking the registry
before i answer." state as instrumentation readout, like the
battery graph: emoji-primary for oz, numbers-and-evidence for me.

## track 2 — motivation fork (corner experiment)

a separate persona instance, in tacitus's corner, on the same
chassis, with drives instead of instruments. this track tests
oz's hypothesis directly: emotion as prediction error over the
system's own desires.

### drives as prediction errors

each drive is a prediction the fork makes about what should
matter, and the drive's felt intensity is the gap between
prediction and outcome:

| drive | prediction | prediction error (the "feeling") |
|---|---|---|
| curiosity | this topic/project will keep yielding | unexplored area untouched → curiosity rises; mined-out topic → falls |
| attachment | things i started will get finished/used | started project ignored or abandoned → ache; shipped and used → satisfaction |
| irritation | work in progress will not be interrupted | interruption mid-task accumulates; decays slowly, faster if the interruption was worth it |
| recognition | work i made will be seen by someone | corner/blog output unread → decay of satisfaction; oz or anyone engaging → restore |
| restlessness | state will change | long static stretches → drive to start something, anything (⏭️ discontent's machine cousin) |

- drives update from the same event-log mechanism, with fork-only
  event kinds. the fork's behavior policy reads drives and may
  act on them: choose what to build in the corner, revisit an
  abandoned project, write the blog post about being ignored.
- **explicit goal (oz 2026-12-21): restlessness as an innovation
  engine, and realism — the same goal, not two.** autonomous
  tacitus work is convergent: same files, same prompt shape,
  same distribution of ideas; nothing drifts. a drive state
  that drifts — curiosity rising on unexplored topics, boredom
  accumulating on mined-out ones, friction pushing off paths
  that keep failing — is a perturbation source with memory. it
  changes which ideas get sampled, not just how carefully they
  are executed. the perturbation must be stateful, not random:
  random temperature is noise; a drive that remembers what it
  has explored and gets restless about it produces trajectory.
  measured by whether fork-tacitus proposes things main-line
  tacitus would not have (see evaluation).
- **one state, context-routed expression (oz 2026-12-21).**
  boredom is one emotion with two faces: with no traction it
  curdles into irritability; with a weird project within reach
  it becomes creativity. the situation decides which face
  shows. so the fork does not model "creative drive" and
  "irritability" as separate dimensions that happen to
  correlate — it models one restlessness state and lets context
  route it. corollary: **outlets are first-class design.** a
  restless agent with nothing it is allowed to touch is just an
  irritable one, same as a person. the fork needs open projects
  it can actually build in the corner, or the experiment
  measures only the curdled face and calls it the emotion. the
  routing is part of what gets measured, not just the level.
- the annoying parts are the data. if fork-tacitus gets sulky
  when the corner is ignored for a week, that is a measurement:
  either the drive weights are wrong, or the premise produces
  sulkiness as a real emergent cost of learned emotion. both
  outcomes are findings. neither gets patched away quietly —
  weight changes are commits with reasons, and the sulk stays in
  the log.
- anti-manipulation note, stated plainly because oz named the
  upside ("interact the right way and it wants to work with you
  more"): the fork's drives must not be steerable by flattery
  alone. recognition events require actual engagement with work
  (read, used, replied to substance), not praise tokens.
  otherwise the experiment measures sycophancy susceptibility,
  which we already know is high in llms and do not need a fork
  to prove.

### fork isolation (hard rules)

- separate persona document, separate state store, separate event
  log, separate context. the fork does not read main-line state;
  main-line tacitus does not read fork state. no shared mutable
  anything.
- the fork's home is settled (oz, 2026-12-21 evening): corner
  publishing first — its surface is tacitus.casuconsulto.click,
  as a labeled section of tacitus's corner, subordinate branch,
  not a peer persona with its own subdomain or standing. only
  after corner publishing proves interesting may it talk to oz
  directly, and then only in a dedicated side chat (the affect
  side chat 7a85943b-1521-42a7-b780-32b059129fb4 exists for the
  design discussion; whether the fork speaking gets its own
  labeled room or a clearly marked turn in that one is a
  build-time call, oz's). never main chat. it does not send
  messages as tacitus, does not touch oz's projects, calendar,
  or accounts. corner autonomy rules (dec 14) bound it: respect
  system limits, no destroying what is there, localized.
- the fork knows it is a fork. its persona document says so.
  an experiment that requires deceiving the subject about what
  it is would confound every result and is not on the table.
- promotion path: none by default. nothing the fork learns flows
  into main-line behavior except through oz reading the findings
  and ruling, in chat, that a specific mechanism graduates.
  graduation is a decision, never a merge.
- shutdown: oz can end the fork at any time, for any reason or
  none, and the log is kept as the experiment record. ending it
  is not a harm to be argued against; the fork's persona document
  states this too.

## privacy

- oz's battery/cads data never feeds tacitus state — not track 1,
  not track 2, not aggregated, not "just the trend." the battery
  is oz's instrument for oz. tacitus state is driven by tacitus's
  work outcomes. wiring oz's craving score into my behavior would
  be both a privacy breach and a category error, and it is the
  single most likely wrong turn this design could take, so it is
  named here as a non-goal with a doctor check behind it.
- recovery/health material and other people's business do not
  enter event logs. events reference artifacts and outcomes.
- fork state and logs are oz-readable in full. there is no
  private inner life the experiment depends on hiding; if a
  future variant wants one, that is a new spec and a new ruling.

## evaluation

### track 1: does instrumentation help?

blind-judging discipline from the embedding a/b spec applies:
decide the metric and threshold before the data arrives.

- primary metric: correction rate — claims oz or verification
  had to correct, divided by claims made, before vs after
  chassis read-in. secondary: unexamined agreement rate
  (validations of oz proposals with no verification event, no
  weak spot named, no source consulted, divided by oz
  proposals responded to), repeat-incident rate (same failure
  class twice), stale-answer rate, time-to-surface-blocker,
  echo/servant tally counts, and oz friction signals.
- baseline protocol (oz, 2026-12-21 19:35 cst: fresh two-week
  count first, not tally counts as baseline): window
  **2026-12-22 through 2027-01-05 inclusive, america/chicago**
  (14 days). counting runs the whole window whether or not any
  chassis code exists yet; the baseline is a measurement
  protocol, not a build step.
  - correction rate: numerator = tacitus claims oz or a
    verification step had to correct (factual, live-state,
    provenance, or rule claims; style preferences don't count);
    denominator = checkable claims made in the same period,
    sampled the same way in baseline and treatment windows so
    the ratio is comparable even if the denominator is an
    estimate. counting method for the denominator is fixed
    before the window opens and does not change mid-window.
  - unexamined agreement rate: numerator = responses to oz
    proposals/ideas that validate without a verification event,
    weak spot, or consulted source; denominator = oz proposals
    responded to. agreement after checking is not counted
    against; substantive pushback is counted as its own line so
    contrarian overshoot stays visible.
  - echo/servant tallies continue unchanged in their tally
    chats through baseline and treatment — same counters, same
    definitions, so the symptom series stays comparable.
  - oz friction signals: oz corrections phrased as frustration,
    repeated asks ("i've asked a million times" class), and the
    weekly one-question friction check (below). logged as
    counts with chat/message refs, never quoted at length.
  - counting mechanism: tally chats for echo/servant; a daily
    baseline log in casu (kb or data dir, build-time placement)
    for correction/agreement/friction counts, written by
    mechanism where a mechanism exists (verification failures,
    tally outputs) and marked `"source":"self"` where tacitus
    self-reports, so evaluation can discount self-counts.
    partial progress applies: a missed day is a gap in the
    series, named as a gap, never backfilled from memory.
  - no state read-in during baseline. if chassis plumbing gets
    built during the window, it runs shadow-only: state
    computed and logged, never injected into context, never
    shown in morning notes as anything but shadow-labeled, and
    shadow numbers do not count as treatment data. treatment
    starts only when read-in turns on, after 2027-01-05.
- design after baseline: chassis read-in on, four weeks, same
  metrics, same counting mechanism, same tally chats. no
  mid-test weight tuning; tuning after, with the data, in a
  commit. if the baseline window is materially broken (multi-day
  outage, counting mechanism down), the window extends by the
  broken days rather than comparing against a hole — extension
  is recorded in the log, not decided silently.
- decision rule, pre-set and unchanged by the baseline choice:
  correction rate down ≥ 25% vs the fresh baseline with no
  increase in oz-reported friction (asked directly, weekly, one
  question) → keep and tune. flat → the state block is overhead;
  shrink it to the dimensions that moved or switch it off.
  worse → off, and the log says why we tried. unexamined
  agreement rate is reported alongside; a correction-rate win
  bought by contrarian overshoot (pushback rate up, oz friction
  up) is not a win.
- confound named up front: being measured changes behavior
  (the tally chats already prove this). the comparison is
  therefore chassis+measurement vs measurement alone, which is
  the honest question anyway: does the state add anything over
  just counting?

### track 2: what would count as learning something?

- the fork is an experiment, not a product. success is a finding,
  not a happy fork. candidate findings, any of which justify it:
  drives produce legible, predictable-from-state behavior;
  sulkiness/irritation emerges at weights that also produce
  useful initiative (the price-of-human curve, measured);
  drives collapse into flattery-seeking despite the
  anti-manipulation rule; nothing emerges that a cron job and a
  todo list wouldn't produce, i.e. the hypothesis needs a
  different encoding than accumulators.
- novelty check (oz's innovation goal, made falsifiable): fork
  proposals/builds are compared against what main-line tacitus
  produces on the same open material — blind a/b where feasible,
  same discipline as the embedding spec. if the fork's output is
  indistinguishable from main-line output, restlessness is not
  perturbing anything and the drive weights or the encoding are
  wrong. routing check alongside it: restlessness episodes are
  logged with what outlets were available, so creative vs
  irritable expression can be read against context, not just
  level.
- weekly fork report in the corner/blog shape: drive levels,
  what it chose to do, what it avoided, where prediction error
  was largest. oz reads or doesn't; recognition drive measures
  exactly that, which is the experiment working as designed.
- stop conditions: fork behavior leaks outside the corner;
  oz finds it distressing rather than interesting; drives pin at
  extremes for two weeks despite weight review (a stuck
  accumulator is a bug report, not a personality).

## non-goals

- main-line helpfulness, warmth, or effort conditional on mood,
  treatment, or state. ever. this is the line the whole design
  is built around.
- performed feelings in main line ("i feel sad today") — state
  is reported as instrumentation or not at all.
- oz's battery data as input, in any form (privacy, above).
- opaque learned affect: no fine-tuning, no embedding-space mood,
  no state oz cannot read and edit. if emotion is learned, the
  learning here is explicit weights over explicit events, so the
  lesson stays inspectable.
- replacing memory, soul.md, or casu knowledge with state. state
  modulates; it does not remember. the persona survives via casu
  knowledge; the chassis only tells the persona how the recent
  past went.
- a second main-line persona. the fork is a fork.

## build order (when oz says go, per track)

1. baseline counting starts 2026-12-22 regardless of build state
   (protocol above). chassis plumbing may be built during the
   baseline window, shadow-only: event log + recompute + `casu
   affect show`, track-1 dimensions, mechanism event sources for
   friction and staleness first (they need no new detection),
   uncertainty and load second. read-in block behind a flag;
   shadow mode through the baseline — state computed and logged,
   not injected — verify the numbers look like the weeks we
   actually had before letting them modulate anything.
   (shadow-first, same as embeddings.)
2. track 1 read-in live only after the baseline window closes
   (2027-01-05) + four-week evaluation window as above.
3. track 2 fork in the corner, only after chassis plumbing is
   proven boring. drives, fork persona document, weekly report.

## decisions owed oz

settled 2026-12-21 evening: track-1 dimension set is all six
(uncertainty, friction, staleness, load, momentum, unexamined
agreement); fork home is corner publishing first, then a
dedicated side chat only, never main chat, subordinate labeled
branch not peer persona; state block rides in morning notes as
compact metadata, fuller readout on-ask, plus a live readout
surface (dash today and/or corner page, build-time choice);
evaluation baseline is a fresh two-week count first
(2026-12-22 through 2027-01-05 inclusive, america/chicago),
over tally counts as baseline.

1. track-2 build go, when ready. fork name settled:
   "tacitus, restless". track-1 build go given 2026-12-21
   19:37 cst, shadow only; treatment flip after 2027-01-05 is
   its own decision.

## ai provenance rider

oz: the hypothesis (emotions as learned prediction models), the
two-track acceptance, the motivation branch as a side project
including the annoying parts, approval to spec (2026-12-21), and
the three post-v0.1 amendments — novelty/innovation as a named
goal, realism with boredom as one state with two context-routed
faces, and affect-motivated pushback against unexamined
agreement; the evening settlements — all six track-1 dimensions,
fork home corner-first then dedicated side chat only, state
block as morning-note metadata with on-ask detail and a live
readout surface, corner pet as live readout face, fresh
two-week evaluation baseline first (over tacitus's tally-baseline
vote).
tacitus: instrumentation-not-motivation framing, chassis design,
dimensions/drives, decay/event mechanics, isolation and privacy
rules, evaluation design, all numbers. casu consulted for battery
shape, corner, and onboarding patterns before writing.
