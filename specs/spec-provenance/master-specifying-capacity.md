# master — specifying capacity across the specs

tl;dr — the short answer to the question this set exists to answer: yes, oz can
specify systems independent of having an ai tidy it up for him, and the record
shows it in four distinct modes, not one. he originates fully-formed directives
that stick (151 of 549 genesis entries, 28%); he corrects and overrules (38
entries, including two wholesale rejections — the paradox v1 kill and the
federation re-centering); he delegates with constraints and revert authority
(38 entries); and he commissions with route decisions (recomp). the ai's real
contribution is formalization, elaboration, and delegated fills — plus a small
number of load-bearing designs of its own that oz has not yet ruled on (the daw
routing resolution, the journal-watcher safety mechanism, the imap build
recommendation, the plan-object schema). the honest qualifications: about a
fifth of the corpus is unattributable (115 of 588 idea-items), and the ai's de
novo column is mostly proposals awaiting verdict, not decisions — de novo only
counts as specifying when it sticks. the daw pilot's delegation-heavy shape is
not the norm across the set.

---

## 1. what this is

oz asked (dec 3, 2026) for a provenance document per spec — who came up with
what — and a master document tying them together with an analysis of his
capacity to specify, especially in terms of evaluating the outputs produced
and the experience with them. the point is transparency about the division of
labour, and a real answer to whether he can specify systems on his own.

the set: 20 provenance documents, 588 spec-decision items traced, covering
nov 15 – dec 3, 2026. the pilot (daw as an api) was written by tacitus dec 3;
the other 19 were written dec 4 by a coordinator subagent fanning out to
per-spec workers, each following the pilot's format. this master document was
written by tacitus from the 20 per-spec docs, with the per-spec tallies
re-added by hand and the four most load-bearing docs spot-read in full
(plan-object/diogenes, lyric-video, imap-mcp, paradox-engine). the aggregate
numbers below are compiled from the per-spec tallies; the arithmetic was
checked, not re-derived from the sources.

## 2. method (the same as the pilot, applied across the set)

per item, three separate attributions — **idea** (who first put it on the
table), **articulation** (who wrote it into the spec), **verdict** (oz:
adopted / reshaped / rejected / left open) — plus a fourth, **genesis**: how
the item got to the point it was at. genesis taxonomy: de novo, seed +
development, collaborative, correction / overrule, delegated, adopted,
builder chain, discovery + diagnosis, unknown. confidence marks: confirmed /
inferred / unknown. unknown means unknown — never guessed, never inferred
from plausibility. builders (antigravity, markus, subagents) are a separate
layer from spec authors.

two counting conventions run through the set, and both are reported wherever
they differ:

- **origin convention** (the default): who first put the concept on the
  table. a decision oz picked from options tacitus framed counts as
  tacitus's idea, oz's verdict.
- **picker-credit convention** (flagged per spec where it matters): if oz
  choosing among framed options counts as his, his share rises — ipa 16 →
  20 oz (4 tacitus), markus 13 → 8 oz (14 tacitus, the other way: the rules
  are his artifacts, the selection and phrasing are the workers'). there is
  no single convention that flatters oz; the choice moves individual specs
  in different directions, not the overall verdict.
- **bundle convention**: where a delegated bundle contains many picks (the
  daw's 11 provisional picks, the lyric-video's 14 strategies, imap's 40
  subagent items, the harness's grouped items), the per-spec doc reports
  both the bundled count and the individual count. the aggregate below uses
  the bundled count by default and gives the bundle-corrected total
  alongside.

## 3. scope — what is in the set, and what turned out not to be a spec

the inventory was ~20 files matching *spec*/*design*/*brief*. six of them
turned out not to be specs, and the per-spec docs say so up front rather
than forcing them into the shape:

- **queue federation** — "a thinking doc, not a build spec" (self-described).
  7 open questions, nothing built from it.
- **glitch language brief** — a design brief describing oz's own art, not a
  spec. the discipline it forces is noted in its doc: "idea: tacitus" there
  means tacitus did the looking and naming, not that he invented the
  property.
- **design avenues (phase2-brief)** — a rollout brief for a coordinator
  subagent; it decides nothing itself, and its design language was
  superseded the next day by direction 04.
- **orchestration kit's design-notes.md** — a sanitized design-rationale
  rewrite for a stranger, not a spec (critic-spec.md in the same pair is).
- **imap-mcp design** — a real document but an unsettled research report
  with a recommendation, not a settled spec.
- **recomp-launcher-check/spec.md** — a copy of the original launcher spec,
  excluded from the manifest spec's tallies.

they are kept in the set because the question is about oz's specifying
across the work, and the non-specs are informative about it — the federation
doc is where his correction mode is clearest, the glitch brief is where his
evaluation is sharpest. but the aggregate counts them as what they are, and
section 7 separates them out where the distinction changes the reading.

## 4. aggregate tallies

### 4a. idea column (588 items, bundled count)

| origin | count | share |
|---|---|---|
| oz | 248 | 42% |
| tacitus (incl. assessment workers and delegated subagents) | 205 | 35% |
| unknown | 115 | 20% |
| external / other (sq, sol, markus-as-builder, chatgpt, device daw, posthog/decision-model sources) | 20 | 3% |

### 4b. bundle-corrected idea column (643 items)

counting the four reported bundles individually — the daw's 11 picks (+10
tacitus), the lyric-video's 14 strategies (+12 tacitus), imap's 40 subagent
items (+24 tacitus), the harness's grouped items (+9 tacitus):

| origin | count | share |
|---|---|---|
| oz | 248 | 39% |
| tacitus | 260 | 40% |
| unknown | 115 | 18% |
| external / other | 20 | 3% |

the two counts tell the same story from opposite ends. bundled, oz leads by
7 points; bundle-corrected, the columns are nearly even. the difference is
entirely delegated and elaborated material — items tacitus (or a subagent)
produced inside space oz authorized. neither count is the "true" one; the
bundle correction is the more honest shape for how much of the *words* in the
specs are tacitus's, and the bundled count is the more honest shape for how
many *decisions* are oz's. the evaluation in sections 5–8 is built on the
genesis column, which is where that distinction is actually recorded.

### 4c. genesis column (549 entries)

entries, not items — six specs group entries (daw 33 entries / 38 items,
recomp 11 / 18, yung innanet 29 / 32, glitch 11 / 33, design avenues 33 /
35, plus the daw's 4.3/5.5 groupings), so the entry total is lower than the
item total. the genesis column is the one that answers the question, because
it separates the modes.

| genesis | count | share |
|---|---|---|
| de novo (oz) | 151 | 28% |
| de novo (tacitus) | 81 | 15% |
| seed + development | 64 | 12% |
| collaborative | 19 | 3% |
| correction / overrule | 38 | 7% |
| delegated | 38 | 7% |
| adopted | 28 | 5% |
| builder chain | 4 | 1% |
| discovery + diagnosis | 23 | 4% |
| unknown | 100 | 18% |
| de novo (sq) / de novo (sol) | 2 / 1 | <1% |

read it this way: oz's 248 idea-items break down into 151 fully-formed
directives he originated, 38 corrections/overrules, 38 delegations (where
the idea is his only in the sense that he authorized someone else to
decide), and the remainder spread across seeds he handed off and adoptions.
tacitus's 205 idea-items break down into 81 de novo proposals — and most of
those are proposals awaiting verdict, not decisions (section 6). the two
columns are not the same kind of thing, and the master doc's main analytical
move is refusing to treat them as if they were.

## 5. the three kinds of unknown — do not pool them

the unknown share (115 of 588 idea-items, 100 of 549 genesis entries) is
not one gap. the per-spec docs distinguish three kinds, and pooling them
would misread the evidence:

**(a) lost sessions.** the nov 30 main-chat session is gone (compacted) —
that is the daw pilot's 17 unknowns and the federation's 9, the same night,
the same gap. the irc v0.1 session internals (12) and the v0.2 revision's
authorship (5) are the same kind: the work happened, the record of who said
what did not survive. nothing about oz's capacity can be concluded from
these except that the sessions were collaborative in form (live
back-and-forth), which the per-spec docs note and do not over-read.

**(b) unreviewed single-pass drafts.** the plan-object schema detail (10
items), the stateful-dictation elaborations (8 items, including the
load-bearing scope-resolution order), the imap subagent's research (40 items
bundle-corrected), and the journal-watcher's safety mechanism are
unattributable not because a record was lost but because no per-item
discussion ever happened — tacitus or a subagent wrote in one pass and oz
never reviewed the result. these unknowns are informative in a different
way: they mark the exact boundary of oz's verdict authority. the design is
tacitus's draft awaiting him, not a joint design, and the per-spec docs say
so. the plan-object doc makes the sharpest version of the point: oz said
nov 23 he does not know the plan-object definition, five days after the
schema was drafted — delegation without the constraint half, which the
evaluation should not count as oz specifying by constraint.

**(c) verdict gaps.** the record is complete and the attribution is known,
but oz has not ruled yet. lyric-video: 12 of tacitus's 15 de novo entries
are doc-only proposals awaiting verdict (renderer pick, sampling rules,
staging plan, layouts, playbook examples, pun tagging, structure
persistence, fps, time question, palette). journal watcher: the safety
mechanism (§6.5, candidate-name detector + stall) is tacitus's design, oz
has never ruled on it. markus spec: no recorded case of oz correcting a
worker's rule — the record cannot distinguish "needed no correction" from
"didn't exercise verdict authority rule-by-rule." daw: the declarative /
routing resolution, tacitus's, unconfirmed since dec 1. imap: the entire
build recommendation. these are the most actionable unknowns in the set:
each one is a verdict oz can still exercise, and each verdict would change
the tally in a known direction.

## 6. verdict weighting — de novo only counts when it sticks

the lyric-video doc states the rule, and it holds across the set: "de novo
is the strongest evidence of independent specifying capacity only when the
decision sticks; a de novo proposal nobody has ruled on is evidence of
drafting, not of specifying."

oz's de novo column (151 entries) is decisions: directives that were
adopted, built on, or enforced. tacitus's de novo column (81 entries) is
mostly proposals: 12 of 15 in lyric-video, the daw routing resolution, the
journal-watcher safety mechanism, the imap recommendation, the plan-object
open questions. counting the two columns side by side without the verdict
column would be the basic error this whole exercise exists to prevent.

the corollary: the strongest evidence of oz's specifying is not the de novo
count at all — it is the verdict record. every correction in section 7 is a
verdict. every adoption of a tacitus proposal is a verdict (the ones he
adopted are his decisions too, under the picker-credit convention — ipa's
open-door, keep-all-variants, keep-both-forms). and every item left open is
a verdict deferred, which is itself informative: the open questions that
have sat unanswered longest (the federation's 7, the journal-watcher's §10
trio, the paradox build's fate) mark the boundary between what oz cares
enough to settle and what he lets sit.

## 7. oz's four modes — with the evidence

**mode 1: de novo directives.** 151 genesis entries. the pattern is
consistent across specs: short, plain, decisive statements, in his own
words, and the spec (or the build) follows them. the plan-object doc lists
them — separate services, planner speed, local-first, two-tier layout, 2gb
threshold, fractal tree, weighting factors, diogenes boundary, funnel shape,
finding-stays-agy — and the daw doc lists the same shape: anarchy flagship,
latency stance, interpolation principle, ui polish direction, go-all-out.
the lyric-video doc has the densest single example: one message, dec 2
15:00, supplying 8 items (pool, playbooks, motifs, fly-in, scale tween,
build/structures, substitution/pun, fade) — more than a third of oz's column
in that spec, in one message. the paradox doc has the cleanest: six de novo
directives at 18:21 nov 15, each adopted verbatim. de novo is also where the
specs skew most differently: plan-object 21 of 28 oz items de novo,
lyric-video 20 of 22, paradox 9 of 11 — against daw, where de novo is a
minority of oz's column and delegation dominates.

**mode 2: correction and overrule.** 38 genesis entries, and the list is the
strongest single body of evidence in the set — because a correction leaves a
trace in a way origination in a live session does not. the catalog, across
specs:

- daw: interpolation (oz vs tacitus's fixed set), the overclaim twice,
  drive-upload process, suno upload limits, the play bug (found by use).
- federation: one nov 30 message re-centered the whole sketch on capacity
  + communication and demoted tacitus's draft/stream framing to one
  candidate mechanism, plus two same-day attribution corrections crediting
  sq.
- journal watcher: three overrules in two days (Steve/Derrick nov 25,
  Tracy nov 26), each on stated grounds about the person.
- queue innovator: four corrections in one evening, including the 19:22
  kill of the watcher-function framing ("judging what counts as an insight
  is a model call, not a function call") — a reframe from code to judgment
  that the whole redesign is built on.
- glitch: the ascii correction — the brief's central claim (halftone dot
  screen is the constant) was wrong, and oz corrected it from first-hand
  knowledge of his own process. the purest specifying-by-evaluation moment
  in the set: only the person who made the art could have made that
  correction.
- plan-object: leaves-are-subsystems, the seneca reframe, the diogenes
  placement redirect, the suno mcp kill.
- yung innanet: four corrections in one day, including the theory-of-mind
  rewrite ("he can't see that… ai's need a theory of mind module"), which
  went into AGENTS.md as a standing rule.
- lyric-video: the dec 2 15:28 fade correction, overruling tacitus's "fade
  is a prim" and replacing it with the attributes model that all of layer 0
  now rests on.
- xrns: the nov 28 reframe — one short directive, two expansions added by
  oz in sequence, his "isgood," markus building it the same afternoon.

two wholesale rejections sit above the corrections as a class of their own:
**paradox v1** — oz killed chatgpt's entire constitution-and-points design
and replaced its premise with six de novo v2 directives (no rules at all,
invent systems too, build together not beat, nebulous multi-path objective,
code as play sandboxed, a rule must be performed). the paradox doc's point
stands: a wholesale rework is stronger evidence than a correction. and
**the headless-context kill** — oz ran the a/b test himself on the lenovo
and proved by measurement that minimal context saves ~nothing, killing the
spec's own mechanism the day it was written. specifying by measurement is
the same mode as specifying by correction, with numbers instead of words.

one correction ran the other way, and it matters: the plan-object doc
records oz's skills attribution being superseded by the 682-token
measurement the same day — and the spec kept his version anyway.
evaluation leaves a trace only if someone writes the trace into the spec.

**mode 3: delegation with constraints.** 38 genesis entries. the daw pilot
is the exemplar: the 11 provisional picks, with oz's reversibility rule
("we can always revert on them later") and the bounded scope as the
constraints, revert authority kept. the harness doc has the audit delegation
(the model-names audit, run by subagent, delivered). the imap doc is the
negative case: oz asked a question and tacitus delegated the research to a
subagent — no reversibility rule, no constraints, no scope set by oz beyond
the question itself — and the doc is explicit that this is not delegation
with constraints, it is a question awaiting 7 answers. the plan-object doc
makes the same distinction for the schema draft. the mode varies sharply by
spec: delegation-dominant in daw and imap, near-absent in xrns (zero
delegated entries — oz never asked tacitus to pick answers there), yung
innanet (zero delegated — he answered every open call himself), paradox
(zero delegated — the design was settled before filing).

**mode 4: commissioning with route decisions.** clearest in recomp: oz
originated none of the spec's content, but he pointed at the project, chose
the subdomain over the tarball's own DEPLOY.md route, commissioned the
database and the spec, and named markus as implementer — and quoted
tacitus's four upgrades back verbatim with "i like the ideas." the same
shape appears in xrns (the brief's commission, the round-trip proof bar)
and in the 343-harness design (oz approved the design, then wrote the
daemon, the fail-closed delegation, and the model-tag fix himself in one
late-night run dec 1, 22:54–23:25 — five hours after approving the design).
commissioning is the weakest mode as evidence of specifying capacity, and
the recomp doc is honest about that: "the one place his hand touches
content is quoting tacitus's four upgrades back verbatim." but it is still
specifying — route decisions and implementer choices are decisions, and the
recomp spec would not exist without the commission.

## 8. what the outputs show — built, verified, stale, superseded

the evaluation is not only about who said what in the spec. it is about
what the spec produced, and whether the output needed oz's correction. the
set splits five ways:

**built and verified.** daw (engine through all milestones, real song demo,
byte-identical rebuilds — the most built-out spec in the set), xrns /
trackist (brief → markus built → tacitus verified the round-trip
independently → deployed), markus spec v3.2 (approved, installed in the
Drive project, live at markus.casuconsulto.click), yung innanet video brief
(16 of 193 videos live on ri%, the rest in progress under oz's standing
upload instruction). in these, oz's verdicts are visible in the built thing:
the daw's anarchy mode and uuids, trackist's multi-format reframe, the
markus dossier's frame.

**built, with oz's corrections visible in the build.** the daw's
interpolation correction changed the engine's design; the glitch
correction changed the brief in five places the same day and then the
direction-04 rollout; the yung innanet corrections changed the brief and
AGENTS.md. these are the cases where the evaluation record is strongest,
because the correction has a before and an after in the artifact.

**spec-only, unbuilt.** journal watcher, ipa, stateful dictation, plan
object + diogenes, lyric-video (the pipeline), federation (thinking doc).
here the evaluation rests on the spec text and the chat record alone. the
verdict gaps in section 5(c) live here, and they are the set's largest
actionable item: 12 lyric-video proposals, the journal-watcher safety
mechanism, the plan-object schema, the imap recommendation.

**stale or superseded.** plan-object + diogenes were never updated with oz's
nov 23 settlements (the funnel spec §9 still carries his superseded skills
attribution). design-avenues was superseded in 24 hours by direction 04 —
the nov 26 corrections against his own archive are the strongest specifying
evidence in that doc, and the supersession reads as iteration working, not
failure. the orchestration kit predates the nov 23 queue-model reversal, so
it is a pre-reversal snapshot. staleness is not a failure of specifying; it
is a failure of maintenance, and the per-spec docs flag each case with the
question of whether oz wants the spec updated.

**filed and silent.** paradox (filed to markus nov 15 18:46, queue at zero,
nothing in the record since), queue innovator (half-built nov 15, then
silent — whether `innovator.py` was ever built is unknown), yung innanet
(whether oz authorized markus rendering all 193 after the one-song test —
no recorded go-ahead; oz may have told markus directly on windows). the
record cannot distinguish "didn't happen" from "happened off-record," and
the per-spec docs do not try.

## 9. the ai's actual contribution, honestly

the question was whether oz can specify independent of ai tidying. the
answer needs the other half stated plainly: what the ai actually did, beyond
tidying.

- **formalization** is the largest share: the thesis wording in the daw
  spec, the plan-object schema's shape, the lyric-video's five-prims
  formalization and nine-attribute enumeration, the markus rules' phrasing.
  formalization is real work, and in several places it is load-bearing — the
  plan-object schema has no other author — but it is work on oz's frame,
  not a frame of its own.
- **elaboration** is the second share: the 14 lyric-video strategies, the
  imap survey of 8 projects, the journal-watcher's §6 design, the
  stateful-dictation elaborations. elaboration under delegation is oz's
  specifying by constraint; elaboration without review is tacitus's draft
  awaiting oz (section 5b).
- **design of its own, unconfirmed.** three items in the set are tacitus
  designs that oz has not ruled on and that the rest of the design rests
  on: the daw declarative/routing resolution (dec 1), the journal-watcher
  safety mechanism (§6.5), the imap build recommendation (3.3). plus the
  plan-object schema, unreviewed. these are the places where the ai did
  more than tidy, and where the evaluation is genuinely incomplete until oz
  rules. they are also the places where the provenance exercise earns its
  keep: without it, those would read as joint decisions. they are not.
  they are proposals.
- **correction of oz, by measurement.** the skills attribution (plan
  object), the suno upload limits (daw), the faust subset interpreter flag
  (daw). the ai side catches oz too, and the record shows it — the
  evaluation cuts both ways, which is what makes it credible.
- **the builder layer.** antigravity's 13+ guesses in the daw build, its
  ops added beyond the frozen v0.1 list (accepted under milestone
  reporting, not individually approved by oz), the faust subset interpreter
  (scaffolding, flagged as such). markus's builds (trackist, the yung
  innanet renders, the markus mirror). the builders are not spec authors,
  but their choices enter the built output, and the per-spec docs keep them
  visible as a separate layer.

## 10. the answer, in full

oz can specify systems independent of having an ai tidy it up for him. the
evidence for that is not one number — it is the convergence of four modes
across twenty specs, and it is strongest exactly where an ai would be
expected to carry him:

- **at the frame:** he sets theses (daw engine/face split, plan-object
  separate services, paradox no-rules premise, federation capacity +
  communication) in short, plain, decisive statements, and the specs follow
  them.
- **at the verdict:** he corrects, overrules, and rejects — 38 correction
  entries, two wholesale rejections, one measurement kill — and the
  corrections are specific, grounded (in his own art, in his own use of the
  thing, in stated grounds about a person), and adopted into the artifacts.
- **at the constraint:** he delegates with reversibility rules and bounded
  scopes, and keeps revert authority — which is a specifying style, not an
  absence of one.
- **at the route:** he commissions, chooses the deployment route, and names
  the implementer.

the qualifications, stated as plainly as the answer:

- about a fifth of the corpus is unattributable, and the core ontology of
  the daw spec — the spec this whole exercise started from — is in that
  fifth. the nov 30 reconstruction (open item 3 in the pilot) is still the
  single most valuable missing evidence.
- the ai's de novo column is mostly proposals awaiting verdict. the set's
  overall 42/35 split (bundled) or 39/40 (bundle-corrected) flatters the ai
  if read as a split of *decisions*, because a large part of the ai column
  is drafting that oz has not ruled on. weighted by verdict, oz's share of
  *decisions* is well above his share of *items*.
- the middle of specs — schema detail, option lists, elaboration — is where
  the ai does most of its work, and whether that middle is oz's depends on
  whether he exercised verdict authority over it. where he did, it is his.
  where he did not, it is a draft awaiting him, and the per-spec docs mark
  each case.
- the mode varies by spec, and that variance is itself a finding: he is
  de novo-dominant on plan-object, lyric-video, and paradox; correction-
  dominant on federation, journal watcher, queue innovator, and glitch;
  delegation-dominant on imap and daw; commission-only on recomp. the daw
  pilot's delegation-heavy shape is not the norm. any summary of "how oz
  specifies" that picks one mode is wrong.

what would strengthen the evaluation, in order of value: (1) oz's verdicts
on the open items in section 5(c) — the 12 lyric-video proposals, the
journal-watcher safety mechanism, the daw routing resolution, the imap build
recommendation, the plan-object schema review; (2) his reconstruction of the
nov 30 night (daw + federation), which would move up to 26 items out of
unknown; (3) updating the stale specs (plan-object, funnel §9) so the
provenance docs describe living documents, not frozen ones.

## 11. per-spec index

| spec | items | oz / tacitus / unknown / ext. | status | one-line finding |
|---|---|---|---|---|
| daw as an api (pilot) | 38 | 16 / 4 / 17 / 1 | built + verified | delegation-heavy; routing resolution unconfirmed; nov 30 gap |
| irc streaming | 36 | 11 / 2 / 19 / 4 | v0.2 live; §16 unbuilt | v0.2 dual-primitive split unattributable; v0.2 narrower than v0.1, no recorded decision to drop anything |
| 343-harness | 27 (36) | 12 / 14 / 0 / 1 | design + cloud instance live | zero unknowns; oz wrote the daemon + model-tag fix himself |
| queue federation | 22 | 7 / 5 / 9 / 1 | thinking doc, nothing built | oz clearest in correction, not origination; sq's seed |
| journal watcher | 37 | 15 / 20 / 2 / 0 | spec only | safety mechanism is tacitus's, unruled; oz overruled redactions 3× in 2 days |
| imap mcp | 22 (46) | 4 / 16 / 1 / 1 | unsettled research report | inverse of the pilot: 15/22 delegated, one question from oz |
| plan object + diogenes | 56 | 28 / 9 / 15 / 4 | draft specs, unbuilt, stale | de novo-dominant (21 oz); schema is tacitus's unreviewed draft |
| markus spec v3.2 | 29 | 13 / 9 / 7 / 0 | live v3.2 | oz at the frame, workers on the rules; no recorded rule-by-rule correction |
| ipa repository | 31 | 16 / 8 / 6 / 1 | spec only | built by a question run; oz's verdict authority over framed options; 6 items recovered via perplexity handoff he doesn't remember |
| stateful dictation | 19 | 5 / 6 / 8 / 0 | spec only | whole chat survives and still 8/19 unattributable — one-pass worker draft |
| recomp asset manifest | 18 | 6 / 9 / 1 / 2 | spec for markus; database built | commission-only; oz originated none of the content |
| xrns tracker | 28 | 12 / 9 / 6 / 1 | built + deployed (trackist) | nov 28 reframe is the clearest oz-specifying evidence in the pair; zero delegated |
| yung innanet video brief | 32 | 17 / 11 / 2 / 2 | brief; 16/193 videos live | zero delegated; oz answered every open call himself, corrected tacitus 4× in one day |
| glitch language brief | 33 | 9 / 19 / 5 / 0 | descriptive brief; applied in direction 04 | the ascii correction — only the maker could make it |
| lyric-video design | 49 (61) | 22 / 25 / 2 / 0 | design doc; pipeline unbuilt | verdict gap, not evidence gap: 12 tacitus proposals unruled |
| design avenues | 35 | 16 / 17 / 2 / 0 | rollout brief, superseded in 24h | not a spec; oz's nov 26 corrections are the strongest evidence in it |
| headless context | 16 | 8 / 8 / 0 / 0 | research report; mechanism killed by measurement | oz killed the spec's own mechanism with his own a/b test |
| queue innovator | 14 | 9 / 2 / 3 / 0 | filed queue item; build fate unknown | 4 corrections in one evening; the 19:22 kill reframes code as judgment |
| orchestration kit | 24 | 11 / 3 / 10 / 0 | as-built docs; critic-spec unshipped | script-orchestrated loop is the sharpest attribution; 10/24 unknown |
| paradox engine | 22 | 11 / 9 / 0 / 2 | filed to markus; build fate unknown | wholesale rejection, not correction; zero unknowns |

## 12. open items and convention questions (for oz)

1. **the verdict gaps (section 5c)** — the 12 lyric-video proposals, the
   journal-watcher safety mechanism, the daw routing resolution, the imap
   build recommendation, the plan-object schema review. ruling on any of
   them changes the tallies in a known direction and closes the largest
   actionable gap in the set.
2. **the nov 30 reconstruction** — which of the daw section-2 decisions and
   the federation's 9 unknowns were yours first? for each: brought in fully
   formed, arrived at together, or something i proposed and you adopted?
   up to 26 items move out of unknown.
3. **picker-credit vs origin** — the set defaults to origin. ipa and markus
   flag the alternative tallies. is origin the right default for the master
   evaluation, or should picker-credit apply where oz chose among framed
   options?
4. **non-spec membership** — federation (thinking doc), glitch (descriptive
   brief), design-avenues (rollout brief), design-notes (rationale rewrite),
   imap (unsettled recommendation). keep them in the set, or split the set
   into specs and companions?
5. **stale specs** — plan-object + funnel §9, design-avenues supersession.
   update the specs to match the settled decisions, or leave the provenance
   docs as the record of where they froze?
6. **the build fates** — paradox (filed nov 15, silent since), queue
   innovator (half-built nov 15, silent since), yung innanet (markus
   rendering all 193 — authorized or not?). any of these known to you
   off-record?
7. **the format itself** — idea / articulation / verdict / genesis +
   confidence + both tallies, per spec, aggregated here. does it hold for
   the next batch, or does it need changing before more specs get the
   treatment?

## 13. sources

- the 20 per-spec provenance documents in `~/workspace/spec-provenance/`
  (listed in section 11; each carries its own sources section with chat
  ids, file paths, and memory references).
- pilot: `~/workspace/spec-provenance/daw-as-api-provenance.md` (tacitus,
  dec 3–4, 2026).
- the other 19: written dec 4, 2026 by a coordinator subagent fanning out
  to per-spec workers; tallies compiled here from their reports and
  spot-verified against the files (plan-object/diogenes, lyric-video,
  imap-mcp, paradox-engine read in full for tallies and assessments;
  all 20 files verified present on disk, 9,329 lines).
- method note: the aggregate genesis total (549 entries) is lower than the
  aggregate idea total (588 items) because six specs group entries; both
  totals are reported with their own denominators and the grouping is
  stated per spec in its doc.
