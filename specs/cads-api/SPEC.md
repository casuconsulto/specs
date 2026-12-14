# the battery — cads expansion, positive inverse dimensions

spec v0, dec 14 2026. design capture from oz, main chat ~16:25–16:36
cst, while oz was on the bus to Tracy/IOP. spec only; implementation
is a separate go. lowercase except proper nouns, per house law.

## 1. the problem

the current instrument measures only what's wrong. four negative
dimensions, each 0-10: cravings, anxiety, depression, and
⏭️ skip ("desire to change the way i'm feeling", added dec 11 2026
on Tracy's suggestion). a perfect day and a numb, empty day both read
as flat zeros. the tracker cannot tell "doing great" from "feeling
nothing", and that is a bad instrument.

oz's fix: add positive dimensions as the exact inverses of the
negatives — four negative, four positive, paired — so patterns
between the two sides become visible. the interesting data is where
the pair does *not* mirror: craving 0 with its inverse also 0 is
numbness, not peace; both high is ambivalence, a real state worth
seeing. independent positive scales (gratitude, energy, whatever)
would not show that; inverse pairs do.

## 2. decisions (oz, dec 14 2026)

### 2.1 the pairs

| negative | emoji | positive inverse | emoji |
|---|---|---|---|
| craving | 💉 | satisfaction | 😌 |
| anxiety | 😬 | comfort | 🫠 |
| depression | 😔 | inspiration | ✨ |
| discontent | ⏭️ | contentment | ▶️ |

each dimension has an emoji; the emoji is the indicator in chat
logging and the label in the ui. notes on the choices:

- 💉 craving: syringe, not cigarette — oz's craving history is iv,
  and the honest glyph wins over the generic one.
- 🫠 comfort: melting face, one of oz's favorite emoji of all time.
  "melt into the moment and not care" — comfort as the absence of
  bracing, which is exactly anxiety's inverse.
- ✨ inspiration: noun, not "inspired" — matches the positive set's
  register (satisfaction/comfort/inspiration/contentment are states
  you can be in, words oz would say aloud). the dimension came out
  of the day itself: a bus conversation about Elon/Tesla
  infrastructure rhymed with oz's own hub work, and oz named the
  shift — ideas of reference turning into ideas of inspiration.
- ▶️ contentment: play, not pause ⏸️. pause still intervenes in the
  moment, freezing it; play lets the track run as it is. ⏭️ skip the
  track vs ▶️ let the track play — same control-panel family,
  literal opposites.
- satisfaction over satiety: satiety is the clinical word, precise
  but a lab coat; satisfaction is the felt sense in the same human
  register as the rest of the positive set.

### 2.2 skip renamed to discontent

"skip" was only ever chosen because it starts with s and cads
already had an s in it. the dimension's meaning is unchanged —
desire to change the way i'm feeling; how much i'm not comfortable
with the moment and want it to change — but its name becomes
**discontent**, because it echoes "restless, irritable, and
discontent", the dangerous trio. naming it discontent wires the
tracker into that warning system: a discontent spike is one leg of
the trio, not just a feeling.

contentment is discontent's inverse because it is the plain
antonym: discontent is wanting to feel different, contentment is
not wanting to feel different, being ok with how things are.
acceptance was considered and rejected: acceptance is a practice,
a lever that produces contentment; the instrument captures how oz
feels / what he's experiencing, not effort. states, not practices —
the journal payload is where practices live. (acceptance doesn't
disappear; it's upstream, how contentment gets made, same as
meetings and step work are how the other numbers move.)

euthymia was considered for both the craving and skip inverse
slots (default affect, baseline restored) and not chosen in the
final set. recorded here so it doesn't get re-derived; it remains
oz's word and the notebook project's name, just not a dimension.

### 2.3 two graphs, split, not superimposed

the view is two graphs — negative set and positive set — split
(stacked halves) so both are visible at the same time. explicitly
not superimposed on one graph: superimposing implies the two sides
are opposites on a single axis, and they're not. oz can be anxious
and inspired at once (he was, on the bus); separate graphs preserve
that. the pairing is read vertically, across the split, at the same
x position.

### 2.4 emoji primary, with a legend (oz, dec 14 ~16:38 cst)

emoji are the primary indicators everywhere — capture, graph,
readout, entry log, confirmation echo. every surface that shows
emoji carries a legend mapping emoji to dimension name, so the
glyphs never have to be memorized to be read. ascii indicators, if
kept at all, are secondary and legacy parse-only (section 4.2):
accepted on input where they already exist, never the display
form, and no new ascii codes are invented for the positive set.
this closes the positive-ascii-indicators open question.

### 2.5 emoji as the graph points (oz idea, dec 14 ~16:38 cst)

oz: "you could also theoretically have each point just be the
emoji rather than a dot." design direction, implementation detail
decided at build (considerations in section 5): the plotted point
for a reading is its dimension's emoji glyph instead of a dot
marker, so the graph reads as a field of 💉😬😔⏭️ / 😌🫠✨▶️ at
their values. the legend (2.4) is what makes this legible rather
than decorative.

### 2.6 noon prompt: default four, then optional positives (oz, dec 14 ~16:41 cst)

the noon prompt stays the default four (the negatives, + PEMS as
today), and then prompts for the positive four afterwards, if oz
feels like providing them. two-stage: stage one is exactly today's
prompt, unchanged; stage two is an optional follow-up for the
positives that oz can skip or decline without penalty — no
re-asking, no guilt, no incomplete-check-in framing. partial
positives are accepted as subsets, same as everywhere: any of the
four, labeled by emoji, recorded as a partial entry (or merged
into the noon entry, build detail). declining stage two leaves a
complete, normal noon check-in; the positives remain anytime-
capture as well. this closes the noon-prompt open question.

### 2.7 the instrument is called the battery (oz, dec 14 ~16:42–16:43 cst)

oz named it: **the battery** — in the sense of a battery of
questions, and also checking how charged he is for each. the name
closes the naming question (section 7). it also walks away from
the acronym constraint that shaped the old instrument: "skip"
existed because of an s; battery constrains nothing and describes
the whole thing — eight gauges, asked together, reading charge.
(tacitus gloss, accepted in context: a battery has two terminals,
positive and negative, which is literally the two-graph structure;
the pairs are circuits.)

lineage, written in with oz's approval: a counselor oz had in
residential talked about his emotional battery — an empathy/heart
battery (how capable of emotions you are), a mind battery (how
capable of thinking, focusing, or being present for a thing), and
a body battery (how awake you are). the name is not just a pun;
it carries that frame forward into the instrument. (tacitus
observation, not an oz claim: the counselor's three map onto
PEMS's physical/emotional/mental; spiritual is absent from his
set, or folded into heart. read that way, PEMS is which battery
is being read and the eight dimensions are how charge shows up.)
internal spec text only; no public-facing use, and no counselor
name was given.

## 3. existing system (verified dec 14 2026)

ground truth from the repos, not memory:

- **cads-api** (`~/workspace/cads-api`, github ozmos343/cads-api):
  stdlib python + sqlite, ec2, systemd `cads.service`, caddy
  `handle /cads*` on api.casuconsulto.click, backend 127.0.0.1:8006.
  live endpoints: `GET /cads` manifest, `/cads/health`,
  `/cads/manifest.json`, `/cads/entries[.json|.csv|.txt]`,
  `/cads/measures[.json|.csv|.txt]`, `/cads/latest.json`,
  `POST /cads/entries` (bearer token, env only), plus
  `POST /cads/entries/<id>/followups`. public reads redacted at
  serve time via `redact.py` (cleared names: Nik, Steve, Derrick,
  Tracy; everyone else role-only). db stores verbatim.
- **schema today**: `entries(id, timestamp, date, cravings, anxiety,
  depression, skip, pems_json, process, note, extra_json,
  created_at)`, `problems(entry_id, problem_json)`,
  `measures(key, value_json)`. partial entries first-class: any
  subset of dimensions, nulls for the rest, multiple entries a day.
- **capture today** (`capture.py`): anytime capture, no extra
  scheduled prompts. oz drops indicated scores in chat — "⏭️ 5",
  "S:5", "C0 A3 S6", "cravings 0, anxiety 3" — tacitus records via
  `record.py` and confirms back what was recorded, every time.
  subsets allowed; every score carries its indicator; an unlabeled
  number always gets asked about, never silently recorded, never
  ignored. out-of-range reported, never clamped. descriptive text
  after the scores becomes the entry note. the noon prompt asks all
  four dimensions + PEMS.
- **cad-pems page** (hub, `casuconsulto.click/cad-pems/`, renderer
  `~/workspace/vercel-apps/projects-hub/api/cad-pems/_render-cad-pems.js`,
  588 lines): ssr time-series chart, x = real timestamp, rolling
  one-month window that grows from the oldest entry until it spans
  30 days then rolls (oz, dec 11–12), oldest left. null dimension =
  gap; >36h scored gap breaks the segment. four series with colors
  (cravings #41ff70, anxiety #ffb000, depression #ff2e88,
  ⏭️ skip #00e5ff), series toggles, readout cells, window stats,
  entry log with chips. chart tests:
  `test-cad-pems-chart.js` (139 lines). static fallback variant
  exists at `cad-pems/index-static.html`.
- **free-form check-ins**: collected until oz is satisfied, entered
  as partial entries with a journal payload (process/note); not
  harvested for the day's check-in unasked. unchanged by this spec.

## 4. api changes

### 4.1 schema

add four nullable integer columns to `entries`, mirroring the
existing four:

```sql
satisfaction INTEGER, comfort INTEGER,
inspiration INTEGER, contentment INTEGER
```

migration is additive (`ALTER TABLE ... ADD COLUMN`, guarded so it
runs once) and never touches existing rows. historical entries keep
null positives forever — positives start empty, no fabricated
history, no backfill, no inferring satisfaction from low craving.
the absence is honest: before dec 14-ish, the instrument didn't ask.

the `skip` column: **keep the column, rename the meaning.** all
historical ⏭️/skip values are discontent readings — same dimension,
same 0-10 scale, new name. renaming the sqlite column is cosmetic
and risks the box db for zero data benefit; instead the api layer
maps column `skip` ↔ dimension `Discontent`, and every public
surface says discontent. (if a future migration renames the column
anyway, it must be a tested, reversible, one-shot script in the
`migrate.py` tradition: verified against both copies, refuses to
run twice.)

### 4.2 dimension registry

one canonical table in code (today it's `DIM_NAMES` in `app.py` +
`DIMENSIONS` in `capture.py` + `DIMENSIONS` in the renderer — three
copies of the truth, which is how they drift). the spec'd shape: a
single dimension definition per dimension carrying name, emoji,
legacy ascii indicator (parse-only, may be null — 2.4), pair
partner, polarity (negative/positive), and
column name; api, capture, measures, and renderer all derive from
it (renderer gets it via the manifest/measures endpoint rather than
a fourth hardcoded copy — see 4.4).

ascii indicators (resolved by oz, dec 14 ~16:38 cst, section 2.4:
emoji primary with a legend everywhere; ascii is secondary,
legacy parse-only — no new codes for the positive set):

| dimension | emoji | ascii | pair |
|---|---|---|---|
| Cravings | 💉 | C | Satisfaction |
| Anxiety | 😬 | A | Comfort |
| Depression | 😔 | D | Inspiration |
| Discontent | ⏭️ | S (legacy) | Contentment |
| Satisfaction | 😌 | — (emoji only) | Cravings |
| Comfort | 🫠 | — (emoji only) | Anxiety |
| Inspiration | ✨ | — (emoji only) | Depression |
| Contentment | ▶️ | — (emoji only) | Discontent |

the positive letters would be genuinely awkward anyway
(satisfaction/contentment both want s/c, comfort wants c), and oz's
ruling settles it: positives are emoji-only, letters stay a
negative-set legacy parse path. inventing a letter cipher nobody
remembers is how scores get misfiled. but `S` must keep parsing
forever:
historical habit, and `S5` in chat means discontent 5, full stop.
likewise the word `skip` keeps parsing as discontent, and `Skip`
as a json key keeps being accepted on write (below). back-compat
is read/write acceptance, not display: nothing new is ever
*rendered* as skip.

### 4.3 write path

`POST /cads/entries` accepts the new dimensions everywhere the old
ones are accepted: full names (`Satisfaction`, `Comfort`,
`Inspiration`, `Contentment`, `Discontent`), in the `CADS` dict,
a new `scores` dict (already accepted), or top-level. legacy keys
`Skip` and letter `S` map to Discontent. validation unchanged:
integers 0-10, never clamped silently, any subset, at least one
score/pems/process or the entry is refused as a typo.

grouping key question: today scores ride in a `CADS` object. with
eight dimensions that name is wrong twice (skip is discontent;
positives aren't in the acronym). proposal: accept `CADS` forever
(back-compat), accept `scores` as the neutral name (already
works), and emit both `CADS` (legacy four, with `Discontent`
replacing `Skip`... or alongside it during transition) and
`scores` (all eight) on read until consumers migrate. exact
transition shape is an open question (section 8); the invariant is
no consumer breaks silently — daily page, dashboard ingest, and
snapshot consumers get checked before the emit shape changes.

### 4.4 read path

- `entries.json`: each entry carries all eight dimensions, nulls
  where unmeasured (partial-safe, as today). positives null for
  all pre-expansion history.
- `entries.csv`: add `satisfaction,comfort,inspiration,contentment`
  columns; rename `skip` header to `discontent` (csv consumers:
  check dashboard ingest before flipping the header; if it keys on
  `skip`, emit both columns during transition).
- `entries.txt`: emoji-labeled line, e.g.
  `2026-12-14 16:35 CST  💉0 😬3 😔1 ⏭️2 😌6 🫠7 ✨8 ▶️5`,
  partials show — per missing dimension, as today.
- `latest.json`: last known value per dimension, all eight,
  per-dimension timestamps (partial entries update only what they
  measure — a ✨-only entry must not pretend comfort was
  re-measured).
- `measures.json`: definitions for all eight, including pair
  relationships and emoji, so dumb clients render from data, not
  from a hardcoded copy. discontent's definition carries the
  lineage: "0-10, desire to change the way i'm feeling (⏭️);
  named skip dec 11–14 2026, renamed discontent dec 14".
- `manifest.json`: dimensions list grows to eight with polarity
  and pairing; version bumps.

redaction unchanged: numbers and oz's words public, other people's
names role-only, `redact.py` the one door. positive dimensions
change nothing about that boundary. spec and measures text are
internal/plain; no recovery narrative beyond dimension definitions
in any public-facing copy.

### 4.5 capture parsing

`capture.py` learns the eight emoji as indicators, with or without
variation selectors (⏭️/▶️ especially), optional `:`/`=` and
spacing, same shapes as today: "🫠 7", "✨8 — bus driver gets it",
"💉0 😬3 ✨8". word forms too: "satisfaction 6", "comfort: 7",
"inspiration 8", "contentment 5", "discontent 2", plus legacy
"skip: 6". single letters C/A/D/S keep working; positive letters
only if oz ratifies them (4.2).

the hard rules carry over untouched: subsets fine, every score
labeled by its indicator, an unlabeled number gets asked about,
out-of-range reported not clamped, leftover text becomes the note,
confirmation echo every time. the echo grows the new glyphs:
`recorded: 💉0 😬3 ✨8 — bus driver gets it`. echo order: negatives
in pair order, then positives in pair order, so the receipt reads
like the graph.

noon prompt (oz ruling, dec 14 ~16:41 cst, 2.6): two-stage.
stage one is today's prompt unchanged — the default four
negatives + PEMS. stage two then prompts for the positive four,
optional: oz can skip/decline without penalty, no re-asking, and
partial positives are accepted as subsets (emoji-labeled, partial
entry or merged into the noon entry, build detail). declining
stage two is a complete noon check-in, not an incomplete one.
positives also remain anytime-capture. the earlier tacitus lean
(eight numbers as two lines of four in one prompt) is superseded:
eight-plus-pems in a single ask is friction, and friction kills
logging; the optional second stage keeps the invitation without
the obligation.

## 5. two-graph view (cad-pems page)

renderer changes in `_render-cad-pems.js`, same ssr, same window
math, same data source:

- **layout**: two stacked chart panels sharing one x axis and one
  window (rolling month, growing-then-rolling, oldest left —
  unchanged). top panel: negative set. bottom panel: positive set.
  same y scale 0-10 both, so vertical comparison across the split
  is honest. x ticks on the bottom panel only (or both, if it reads
  better); a shared hover/tooltip time cursor across both panels if
  it comes cheap, not a requirement.
- **series**: eight, four per panel, colors: existing four keep
  theirs (cravings #41ff70, anxiety #ffb000, depression #ff2e88,
  discontent keeps skip's #00e5ff — continuity of the line matters
  more than the name change). positive colors are a design choice
  at build: pair-matched hues (satisfaction in cravings' green
  family, etc.) would make pair-reading instant; distinct hues make
  within-panel reading easier. tacitus lean: pair-matched family,
  lighter/desaturated variant for the positive, so the eye pairs
  them across the split without a legend lookup. oz eyeballs it;
  his visual call is the verdict.
- **labels**: legend and toggles per panel, emoji + name
  (💉 craving, 😌 satisfaction, …). the legend is a requirement,
  not decoration (oz, 2.4): emoji primary everywhere, legend maps
  glyph to dimension name on every surface that shows glyphs.
  series toggles keep working, scoped per panel. readout cells
  grow to eight, grouped by pair or by polarity — build-time
  call, pair grouping preferred. window stats per dimension,
  all eight.
- **points as emoji** (oz idea, 2.5; implementation detail at
  build): each plotted point can be the dimension's emoji glyph
  rather than a dot. practical considerations to settle at build:
  glyph size vs dot (emoji need ~12–16px to read, dots read at
  3–4px, so emoji points are visually heavier and may swamp the
  line); overlap at dense timestamps (anytime capture can cluster
  readings minutes apart — glyphs collide where dots merely
  touch; options: shrink on density, offset, or fall back to
  dots past a density threshold); a dots/emoji toggle so oz can
  flip between precise and expressive views, default decided by
  eyeball; ssr renderer performance (text nodes per point vs
  circles — trivial at current entry counts, but measure, and
  the static fallback carries the same markup); mobile legibility
  (glyphs at phone width, color-emoji rendering differences
  across platforms, ⏭️/▶️ presentation forms). line continuity
  and gap rules unchanged either way; the glyph is the marker,
  not a replacement for the series.
- **gaps**: null = gap, >36h scored gap breaks the segment —
  unchanged, applied per dimension. positives will be mostly gap
  at first; the bottom panel starts sparse and fills in. that is
  correct and should not be papered over with interpolation,
  zero-fill, or a "no data yet" placeholder that hides the panel.
  empty bottom panel with axes and legend is the honest day-one
  state.
- **entry log**: chips grow to eight emoji-labeled values per
  entry, partials show only what was measured (as today).
- **static fallback**: `cad-pems/index-static.html` regenerated to
  the same two-panel shape per the static-fallback rule (same
  renderer/data, stamped, standalone, not deployed routinely).
- **tests**: `test-cad-pems-chart.js` grows cases: two panels
  render, positives plot in bottom panel only, shared window,
  discontent label replaces skip, historical skip-keyed entries
  still plot (renderer accepts `Skip` or `Discontent` key during
  transition), positive nulls are gaps not zeros.

daily page and dashboard consumers of cads data: inventoried at
build, updated or explicitly left on the legacy emit shape
(4.3). no silent breakage.

## 6. migration and rollout

1. api first: schema columns + registry + capture + read/write
   shapes, contract tests grown (`tests/test_api.py`: new
   dimensions round-trip, legacy `Skip`/`S` write maps to
   discontent, historical rows read back with null positives,
   confirmation echo with emoji, redaction untouched). deploy via
   the deployment driver, preview-first, token observed live —
   noting the readme's honest status that cads-api has no
   deploy-budget registry entry yet; that bootstrap (preview vhost
   + registry entry) is a prerequisite or an explicitly named
   exception, oz's call.
2. box db migration is additive-only; snapshot before, snapshot
   after (`snapshot.py`), counts verified equal.
3. renderer second: two-panel cad-pems against the new api shape,
   preview, oz eyeball (phone included — split graphs on a narrow
   screen is the risk), then prod batch per standing rules. hub
   deploy via `deploy-hub.sh` full set, always.
4. capture habits flip immediately once api lands: emoji logging
   works, echo confirms, `S`/`skip` still parse.
5. rollback: api columns are additive and ignorable; renderer
   rollback is the previous hub deploy. no step destroys data.

## 7. naming

closed dec 14 ~16:42–16:43 cst (oz): the instrument is **the
battery** (2.7). "cads" was cravings/anxiety/depression/skip;
skip is discontent now, so even the negative set spells cadd, and
the positive set spells nothing — the acronym no longer describes
the instrument and no longer constrains it. code names
(`cads-api`, `/cads`, cad-pems) stay regardless unless oz says
otherwise; renaming routes/repos is churn with breakage risk and
no measurement benefit. user-facing surfaces say the battery;
plumbing keeps its old names.

## 8. open questions

- ~~positive ascii indicators~~ closed dec 14 ~16:38 cst (oz):
  emoji primary with a legend everywhere; ascii secondary,
  legacy parse-only, no new codes (2.4, 4.2). legend placement/
  form per surface is a build detail; its presence is not.
- emoji graph points (2.5, 5): glyph size, density fallback,
  dots/emoji toggle and its default, mobile rendering — decided
  at build with oz eyeballing it.
- emit shape transition: `CADS` object vs `scores`, `Skip` key
  alongside `Discontent` for how long, csv header flip timing —
  decided with the consumer inventory in hand.
- ~~noon prompt: eight dimensions or four + anytime positives?~~
  closed dec 14 ~16:41 cst (oz): two-stage — default four
  negatives + PEMS as today, then an optional prompt for the
  positive four, skippable without penalty, partial subsets
  accepted (2.6, 4.5).
- positive series colors: pair-matched families vs distinct hues.
  (tacitus lean: pair-matched, 5.)
- readout/stats grouping: by pair or by polarity.
- does the pair gap get its own derived view someday (e.g.
  satisfaction − craving over time, the numbness detector)? not
  in this spec; the two-graph split is the v1 pattern surface.
  named so it's a deliberate later, not an accretion.
- ~~naming~~ closed dec 14 ~16:42–16:43 cst (oz): the instrument
  is the battery — battery of questions, checking how charged he
  is for each; lineage from a residential counselor's emotional/
  heart, mind, and body batteries (2.7, 7).

## 9. provenance

oz's decisions (dec 14 2026, ~16:25–16:36 cst, main chat, on the
bus to Tracy/IOP): positive dimensions as exact inverses, four and
four; two split graphs, not superimposed; emoji per dimension; the
final pairs and glyphs; 🫠 comfort and its meaning; skip →
discontent and the dangerous-trio reasoning; contentment over
acceptance (states, not practices); ▶️ play over ⏸️ pause;
satisfaction over satiety; inspiration as noun; euthymia considered
and not chosen; spec it while he's in Tracy/IOP. follow-up rulings
dec 14 ~16:38 cst: emoji primary but with a legend (ascii legacy
parse-only); graph points can be the emoji rather than a dot.
dec 14 ~16:41 cst: noon prompt remains the default four, then
prompts for the positive four afterwards if he feels like
providing them — two-stage, second stage optional/skippable,
partial positives as subsets. dec 14 ~16:42–16:43 cst: the
instrument is named the battery (battery of questions; checking
how charged he is for each), closing the naming question; the
residential counselor's emotional/heart, mind, and body battery
lineage written in with oz's approval ("sure"). tacitus additions
accepted in context: positive/negative terminals as the two-graph
structure, pairs as circuits, acronym constraint walked away
from; the PEMS mapping of the counselor's three is a tacitus
observation, not an oz claim.

tacitus proposals (unratified unless oz says otherwise): dimension
registry consolidation, emit-shape
transition, pair-matched colors, readout
grouping, derived pair-gap view as a named later, rollout order.

standing rules inherited, not re-decided here: anytime capture
subsets with labeled indicators, unlabeled number gets asked
about, confirmation echo every time, partial entries first-class,
free-form check-ins as partial entries with journal payload,
rolling oldest-left graph, redaction boundary, preview-first
deploys, static fallback variant, granular commits pushed
frequently, spec copy in specs-history same turn.


## 10. build notes (dec 14, 2026, oz GO ~16:44 cst)

built same day. decisions made at build, within spec leans:

- emit shape: `scores` (all eight, canonical) alongside legacy
  `CADS` {Cravings, Anxiety, Depression, Skip, Discontent} — Skip
  kept because dashboard ingest keys on it (consumer inventory:
  dash-refresh/dashboard_sync.py reads CADS.Skip; hub + daily
  renderers read CADS; snapshot.py reads public shape). csv emits
  both `skip` and `discontent` headers plus the four positives.
  measures.json gains a `battery` registry list + legend; legacy
  `CADS` definitions group kept. manifest version 2.0.0, dimensions
  as objects with polarity/pair/emoji.
- registry consolidation landed in capture.py `REGISTRY`; app.py
  derives schema columns, latest, manifest, measures from it.
  renderer keeps its own copy (colors are renderer business) but
  accepts scores/CADS/Skip/Discontent shapes.
- positive colors pair-matched lighter/desaturated (spec lean):
  satisfaction #a4e8b0, comfort #ffd08a, inspiration #ffa4c8,
  contentment #93e2f0. oz eyeball pending.
- emoji points default, dots/emoji toggle, glyph shrinks with
  panel density. oz eyeball pending (phone especially).
- noon prompt cron (cad-pems-daily-prompt) updated to two-stage.
- deploy: cads + cads-preview registered in deploy-budget registry
  (service manifests modeled on tasks); preview instance deployed
  via driver to ec2 :8026, verified on-box (manifest/txt/csv/
  latest + record.py POST smoke, smoke entry wiped). public
  preview host blocked on porkbun A record cads.preview -> ec2
  (*.preview wildcard points at cloudzy, so acme fails) — browser
  task owed. canonical api NOT redeployed and hub NOT deployed:
  preview-first, prod batch is oz's call after eyeball. hub tree
  also carries unrelated dirty work, so a hub deploy would ship
  more than the battery.
- tests: api 19 unittests (parser positives/legacy, round-trip,
  historical null positives, legend), hub chart 48 checks, daily
  renderer 13 tests.
