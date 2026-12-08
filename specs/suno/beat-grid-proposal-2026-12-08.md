# beat-grid pulsation in the DSL — design proposal

date: 2026-12-08
status: proposal only — for oz's call before anything is implemented.
oz's decisions recorded Dec 8, 00:33 CST — see §9. no code changes ride
along with this doc.
provenance: dj-guest proof record (`dj-guest-proof-test-record-2026-12-07.md`,
inexpressible item 1), dj-hate-you record (`dj-hate-you-kinetic-record-2026-12-08.md`),
DSL spec v0.2 (`dsl/dsl-spec-2026-12-04.md`), design doc (`design-2026-12-02.md`),
v2 driver (`render_v2.py`, `s_beat_pulse`), timing helpers (`kinetic.py`,
`beat_grid`).

## tl;dr

the DSL needs two things, and only two: a **tempo declaration** (the grid)
and a **pulse** (something that repeats a tween once per grid step while an
element is held). the recommended shape is a song-level `tempo` line in the
playbook, overridable per section, plus a `pulse` prim that reads like the
other prims but runs on the beat instead of on a fixed clock or a stretch.
a system strategy `"beat pulse"` is then built from it, the way `"scale
pop"` and `"tracking spread"` are built from ordinary prims today. the
per-component change list is in §5. the calls oz has to make are in §4 —
the big one is whether the grid is one song-wide clock or per-word
anchored the way v2 actually did it.

## 1. what v2 actually does (the ground truth to reproduce)

`render_v2.py`, `s_beat_pulse`, chorus 3 of dj-guest, `BPM = 125` (taken
from the track's style tags):

- entry: scale 0.5→1.0 and opacity 0→1 over `in_dur = min(0.3s, 0.6 ×
  window)`, ease-out-back / ease-out-quad. window here is next-word-start
  minus word-start, floored at 0.05s.
- hold: for each beat time `b` in `beat_grid(start + in_dur, next_start,
  125)` — one scale tween 1.0→1.08 over `step/2` (0.24s), then one
  1.08→1.0 over `step/2`, both ease-out-quad. `step = 60 / 125 = 0.48s`,
  so one full pulse cycle is exactly one beat.
- exit: fade out over 0.12s at the next word's start.
- a ring spawns at each line's first word (`r0=12, r1=130, life=0.6s`) —
  already expressible in v0.2 as a `when ... starts then create ring`
  link, and already in the proof playbook. the ring is not part of this
  proposal except as context: the pulse is the only missing piece of C3.

two facts about v2's grid matter for the design, and both are easy to
miss:

1. **v2's grid is per-word anchored, not song-global.** `beat_grid`
   (`kinetic.py`) returns times starting at the `start` you pass in, so
   the first pulse lands at `start + in_dur` — when the entry finishes —
   and then every 0.48s after that. the pulses are not aligned to any
   song-wide downbeat. it reads as on-beat because the sung words in a
   chorus land near beats anyway, but strictly the grid restarts at every
   word. a real beat grid (one clock for the whole song) is a different
   thing, and the proposal has to pick one — see §4, question 1.
2. **a word shorter than one beat simply doesn't pulse.** if `start +
   in_dur >= next_start`, `beat_grid` returns an empty list and the word
   gets entry + exit only. that graceful degradation is worth keeping:
   no error, no pulse, no special-casing in the playbook.

dj-hate-you has no v2 beat-pulse implementation to copy — its record
says the same thing as the proof record ("entry pop + ring only, as in
the proof"). the 116bpm worked example in §3.2 is therefore the shape
the hook sections *would* have taken, modelled on guest's C3, not a
transcription of existing code. that is stated here so nobody goes
looking for a hate-you `s_beat_pulse` that doesn't exist.

## 2. the declaration: where the grid lives

### recommendation: song-level, with a per-section override

a song has one tempo until it doesn't. both real cases are one tempo
for the whole track (guest 125, hate-you 116), and a mid-song tempo
change is the exception, so the declaration belongs at the playbook
level and a section may override it — the same shape as the spec's
existing "playbook knows the song, sections are lyric ranges" split.

```
playbook "dj-guest" for song dj-guest {
  tempo 125 bpm

  section chorus-3, lines 45..52 {
    use "beat pulse"
  }
}
```

```
playbook "dj-hate-you" for song dj-hate-you {
  tempo 116 bpm

  section hook-1, lines 17..22 {
    use "beat pulse" on word[1] of line 17
  }
}
```

a section override, for a tempo change or a half-time/double-time feel
in one passage:

```
  section bridge, lines 53..60 {
    tempo 62 bpm
    use "beat pulse"
  }
```

notes on the shape:

- **bpm is a number, and the DSL's numbers are already rational** (spec
  §numbers: decimals, fractions, percentages all mean the same value).
  a non-integer tempo like `125.5 bpm` needs no new number machinery.
  bpm must be > 0 — the validator rejects 0 or negative, the same way
  it rejects a `fixed` duration with no value. a bpm of 0 is not
  "no grid", it's an error; "no grid" is simply not declaring a tempo.
- **the declaration is a tempo, not a clock.** it says how far apart
  the beats are. where the beats *fall* — the anchor — is a separate
  parameter, and it is the one genuinely open design question (§4.1).
  the minimal form above leaves the anchor at its default; the full
  form is `tempo 125 bpm, offset 0.0s` (or `downbeat at 0.0s` — same
  value, see §4.1 for why the name matters).
- **a strategy never declares a tempo.** a strategy is reusable across
  songs ("beat pulse" has to work on a 125bpm track and a 116bpm one),
  so the grid lives in the playbook, which is the thing bound to one
  song. a strategy that needs a grid *assumes* one and fails loudly
  without it (§5, compiler). this mirrors the existing split: sections
  are lyric ranges in the playbook, strategies are song-agnostic.
- **no tempo inference in the DSL.** where the number comes from —
  suno style tags (where v2 got 125), a tap, oz typing it in — is the
  playbook author's business, not the language's. the service *may*
  later offer the track's known bpm as a default (see §5.4), but the
  DSL itself takes the number as written. a playbook that declares no
  tempo and uses no pulse compiles exactly as v0.2 does today.

### what was considered and set aside

- **per-section only (no song-level declaration).** every section that
  pulses would repeat the tempo, and a one-tempo song would state it
  half a dozen times. the override covers the multi-tempo case without
  the repetition.
- **tempo as a strategy parameter** (`use "beat pulse" @ 125 bpm`).
  puts a song fact inside a reusable strategy and breaks the
  strategy/playbook split. rejected for the same reason a strategy
  never declares a lyric range.
- **tempo as a prim clause** (`scale: ..., on beat 125 bpm`). repeats
  the tempo on every prim that wants it, and two prims on the same word
  could disagree about the grid. the grid is one fact per song (or per
  section); it gets declared once.

## 3. the pulse itself: shape and worked examples

### recommendation: a `pulse` prim, on the grid, plus a system strategy

the pulse is a prim — one attribute tweened over time, like every other
prim — but its clock is the beat grid instead of a fixed duration or
the element's sung duration. that makes it the third duration mode,
alongside `fixed` and `stretch`, and it keeps the layer-0 rule intact:
a prim owns one attribute, and prims at different granularities can
run simultaneously (an entry pop and a pulse on the same word touch
different time windows of the same attribute, and the renderer
sequences them the way v2 does — entry first, pulses after).

the prim form, written to read like the other prims:

```
pulse scale: 1.0 -> 1.08, every beat, ease-out-quad
```

clauses, in the spec's existing comma-separated clause style:

| clause | meaning | default |
|---|---|---|
| `every beat` / `every 2 beats` / `every 1/2 beat` | grid subdivision: pulse once per N beats (a fraction is a subdivision — `every 1/2 beat` pulses twice per beat) | `every beat` |
| `ease-out-quad` / `ease <name>` | easing, same names as every other prim | `linear` (but see the worked examples — v2 uses ease-out-quad) |
| `on <target>` | target override, as on any prim | the strategy/section default target |
| `from <time>` / `after <prim-name>` | when pulsing starts, if not at entry end | entry end (see below) |

what `pulse` means, precisely, in renderer terms: for each grid time
`b` inside the element's hold window, emit two tweens of the attribute
— `from -> to` over half the pulse period, then `to -> from` over the
other half — exactly v2's two half-step tweens. the pulse period is
`step × N` where `step = 60 / bpm` and `N` is the `every` value, so
each half-tween is `step × N / 2`. the hold window is entry-end to
element-end (next word start, or the element's own end where the
renderer knows it). a word whose hold window contains no grid time
gets no pulses — v2's graceful degradation, kept.

the start of pulsing defaults to **entry end**: the pulse begins when
the word has finished arriving, which is what v2 does (`beat_grid(start
+ in_dur, ...)`). if a section has no entry prim, pulsing starts at the
element's start. an explicit `after "drop"` clause (naming a prim, the
v0.2 named-prim mechanism) can pin it to a named entry instead — useful
where the entry is a strategy invocation rather than an inline prim.

why a prim and not the other two shapes that were considered:

- **a beat timing relation on existing prims** ("a scale prim with
  `on beat` as its duration mode", i.e. `scale: 1.0 -> 1.08, on beat`).
  this is nearly the same thing — `pulse` *is* that mode, given a
  keyword. the difference is only readability: `pulse scale: ...`
  says "this repeats on the grid" at a glance, where `scale: ...,
  on beat` hides the repetition inside a duration clause and reads
  like a single tween. the proposal recommends the `pulse` keyword
  with the `every` clause carrying the repetition; if oz prefers the
  mode spelling, the compiled JSON is identical either way (§5.1) and
  only the surface syntax changes.
- **a strategy only** ("just ship `use \"beat pulse\"` and let the
  renderer know what that means"). this is how the design doc first
  listed it (Dec 3, oz: yes — "current word pulses with the beat,
  scale coupled to tempo"), and the system library *should* carry a
  `"beat pulse"` strategy. but a strategy with no underlying prim
  would be a magic name: the renderer would have to special-case one
  string, and nobody could write a *different* pulse (opacity instead
  of scale, every 2 beats, a deeper amplitude) without a new magic
  name. the prim is the mechanism; the strategy is the packaged
  default built from it. both ship: `pulse` in the grammar, `"beat
  pulse"` in `dsl/system/`.

### 3.1 worked example — dj-guest chorus 3, 125bpm

the v2 behaviour, transcribed into the proposed DSL. step is 0.48s;
each half-tween is 0.24s.

as a system strategy (`dsl/system/beat-pulse.strat` — the packaged
default, song-agnostic, no tempo inside it):

```
strategy "beat pulse" version 1 {
  layout: center-stack
  target: word

  scale: 0.5 -> 1.0, 0.3s fixed, ease-out-back
  opacity: 0 -> 1, 0.3s fixed, ease-out-quad
  pulse scale: 1.0 -> 1.08, every beat, ease-out-quad
}
```

and the playbook section that uses it (replacing the proof playbook's
"beat pulse (partial)" comment and its per-word entry overrides — the
overrides stay, they're the per-word IN caps v2 applies; only the
missing pulse line is added):

```
playbook "dj-guest" for song dj-guest {
  tempo 125 bpm

  section chorus-3, lines 45..52 {
    use "beat pulse"
    # per-word IN overrides as in the proof playbook (v2 caps IN at
    # 0.6 x window per word) — unchanged
    scale word[1] of line[45], 0.5 -> 1.0, 0.14s fixed, ease-out-back
    opacity word[1] of line[45], 0 -> 1, 0.14s fixed, ease-out-quad
    # ... remaining words as before ...
    when word[1] of line[45] starts then create ring at word center, lifetime 0.6s
    # ... one ring link per line, as before ...
  }
}
```

note the entry durations in the strategy (0.3s fixed) are the
*defaults*; v2's real entry is `min(0.3, 0.6 × window)` and the proof
playbook already handles that with per-word overrides, which this
proposal does not touch. the `pulse` line is the only addition. the
ring links are already expressible and already in the proof playbook;
they are shown here only to place the pulse in its full C3 context.
(the ring-radius gap — v2's 130 vs the DSL's 110, proof record item 7
— is separate and untouched by this proposal.)

compiled, the pulse move is a prim move with a beat duration:

```json
{
  "kind": "prim", "attribute": "scale",
  "target": {"granularity": "word"},
  "from": 1.0, "to": 1.08, "unit": "ratio",
  "duration": {"mode": "beat", "every": {"num": 1, "den": 1}},
  "easing": "ease_out_quad", "hold": 0, "stagger": null
}
```

(the `every` value carries the DSL's rational-number shape — `1/2`
for a half-beat subdivision — the same way the spec's numbers already
do.)

### 3.2 worked example — dj-hate-you hooks, 116bpm

step is `60 / 116 ≈ 0.517s`; each half-tween ≈ 0.259s. the hooks
(shout slam: HATE YOU! letters slam down, other lines fly in
center-stack) never had a pulse in any implementation — this is the
shape they would take, reusing the same system strategy, with only the
tempo line differing from guest:

```
playbook "dj-hate-you" for song dj-hate-you {
  tempo 116 bpm

  section hook-1, lines 17..22 {
    use "shout slam"
    pulse scale: 1.0 -> 1.08, every beat, ease-out-quad
  }

  section hook-2a, lines 43..48 {
    use "shout slam"
    pulse scale: 1.0 -> 1.08, every beat, ease-out-quad
  }

  section hook-3, lines 69..74 {
    use "shout slam"
    pulse scale: 1.0 -> 1.08, every beat, ease-out-quad
  }
}
```

two things this example is deliberately showing:

- the pulse composes with a strategy it wasn't written for. `"shout
  slam"` owns the entry (letter slam + center-stack fly-in); the
  inline `pulse` rides on top of it for the hold. that composition is
  the point of making pulse a prim rather than a sealed strategy: any
  section can add a pulse to whatever entry it already has, at any
  granularity (word here; `pulse scale ... on line` would pulse a
  whole line).
- the tempo is declared once for the whole song. the three hook
  sections don't repeat it, and nothing else in the playbook changes:
  a 116bpm song with no pulse anywhere compiles exactly as v0.2 does
  today.

a harder, louder variant the hooks could have used instead — pulse on
every *half* beat during the screamed lines, which is one clause, not
a new strategy:

```
    pulse scale: 1.0 -> 1.12, every 1/2 beat, ease-out-quad
```

## 4. calls for oz

1. **grid anchor: one song-wide clock, or per-word like v2?** v2
   restarts the grid at each word's entry end, so pulses are never
   aligned to a song downbeat. a song-wide grid needs an anchor: the
   natural one is song start (`offset 0.0s` — first beat at 0.0s), with
   an explicit `offset` for tracks whose first downbeat isn't at zero.
   recommendation: **song-wide grid, anchored at song start plus an
   optional offset** (`tempo 125 bpm, offset 0.0s`), because "beat
   grid" means one grid, and because a per-word grid makes the pulse
   phase depend on whisper's word boundaries, which shift between
   transcriptions (the V4 lesson: anything computed from one run's
   timings is fragile). the cost is that a song-wide grid can put a
   pulse mid-word-entry if the entry straddles a beat — the renderer
   skips grid times before entry end, so the first pulse is the first
   grid time *after* the entry, and the phase is stable across runs.
   if oz wants v2's exact behaviour instead, the anchor is `per word`
   and nothing else in this proposal changes — the pulse expansion
   just starts its grid at entry end per element, which is what v2
   does. this is the one decision that changes rendered output, so
   it's his.
2. **is `pulse` the right keyword, or the duration-mode spelling?**
   `pulse scale: 1.0 -> 1.08, every beat` vs `scale: 1.0 -> 1.08, on
   beat`. same compiled JSON, different reading. recommendation:
   `pulse`, because the repetition is the salient fact and should be
   visible at the start of the line.
3. **does the system library get `"beat pulse"` as a strategy?**
   recommendation: yes — it's already in the Dec 3 strategy list
   (oz: yes to all 14), and the proof playbook's `use "@system/scale
   pop"` claim is the placeholder it replaces. the strategy is the
   §3.1 shape: entry pop + pulse, no tempo inside.
4. **tempo source: typed in, or offered from track metadata?** v2 got
   125 from the suno style tags. recommendation: the DSL takes the
   number as written, and the *service* may later pre-fill it from
   known track metadata (suno style tags carry bpm) with the
   playbook's declaration winning. that's a service feature, not a
   language feature, and it's not in this proposal's scope — but oz
   should say now whether he wants the pre-fill at all, because it
   decides whether a playbook author ever has to look the bpm up.
5. **subdivision range: any rational, or a fixed set?** `every 1/2
   beat`, `every 2 beats`, `every 3 beats` all fall out of the
   rational-number machinery for free. recommendation: any rational,
   validated to be > 0. no reason to restrict it.

## 5. what changes, per component

### 5.1 the DSL spec (v0.3)

- grammar: a `tempo` declaration — `tempo NUMBER bpm [, offset
  duration]` — allowed at playbook top level and inside a section
  (section overrides song). a `pulse` prim — `pulse <attribute>: <from>
  -> <to> [, every <rational> beat(s)] [, ease ...] [, on <target>]
  [, after <name>]` — allowed wherever a prim is allowed (strategy
  body, section body, playbook top level, `on` blocks; not inside a
  `create` or `build` block, same as other prims' placement rules).
- JSON shape: playbook top level gains `"tempo": {"bpm": <rational>,
  "offset": <seconds>}` (absent when undeclared); a section gains an
  optional `"tempo"` of the same shape (absent when it inherits the
  song's). a pulse move compiles as a prim move with `"duration":
  {"mode": "beat", "every": {"num": N, "den": D}}` — the `every`
  rational reuses the spec's existing rational-number JSON shape.
- the system library gains `dsl/system/beat-pulse.strat` (§3.1).
- authoring guidance: a note that pulse phase is stable across
  re-transcription only if the grid anchor is song-wide (the V4
  lesson, applied to beats), and that a word shorter than one beat
  gets no pulse.

### 5.2 the compiler + validator

- parse `tempo` (song + section) and `pulse`; carry both into the JSON
  shapes above. `pulse` outside a prim position is a syntax error, as
  with any misplaced prim.
- validation errors (loud, not silent — the v0.2 named-prim rule):
  bpm ≤ 0; `every` ≤ 0; a `pulse` (or a `use` of `"beat pulse"`) with
  no tempo in scope — no tempo at song level and none in the section.
  the last one is the important one: a pulse with no grid must fail
  at compile time, because the alternative is a video that silently
  doesn't pulse, and the DSL's standing rule is to error rather than
  silently do nothing.
- `POST /dsl/validate` enforces the same checks — it already exists,
  so this is new checks in the existing endpoint, not a new endpoint.
  (the hate-you record's column-shape lesson applies here too: a
  shape the compiler accepts but the renderer rejects is a bug class
  this proposal is trying not to repeat — the pulse's renderer
  support in §5.3 ships with the compiler support, not after it.)
- tests: the existing `dsl/tests/test_dsl.py` suite (61 tests) gains
  cases for tempo parsing/inheritance/override, pulse parsing, the
  three errors above, and the compiled JSON shapes.

### 5.3 the renderer

- grid resolution: from the compiled plan's tempo (section override
  wins over song), compute the beat times for the song once per render
  — `offset + k × (60 / bpm)`, or per-element from entry end if oz
  picks the v2 anchor (§4.1). the grid is computed from the plan, not
  from the audio: no beat detection, no onset analysis, no new
  dependency. (beat *detection* from audio is a different, much
  bigger feature and is explicitly out of scope.)
- pulse expansion: for each element carrying a pulse move, take its
  hold window (entry end → element end), take the grid times inside
  it, and emit the two half-step tweens per grid time, exactly as
  `s_beat_pulse` does today — `from -> to` over half the pulse
  period, `to -> from` over the other half, with the move's easing.
  the expansion happens at staging/render time, not compile time,
  because the hold window depends on the job's fresh word timings —
  the same reason the V4 fix moved timing decisions into stretch.
  a pulse move on an element whose hold window holds no grid time
  expands to nothing.
- the entry pop and the pulse sequence on the same attribute: the
  renderer already sequences multiple tweens on one attribute by
  time (v2 puts entry then pulses on the same element's scale), so
  no new tween-compositing rule is needed — but the renderer must
  not let a pulse tween overlap the entry tween when a grid time
  falls inside the entry. grid times before entry end are skipped;
  the first pulse starts at the first grid time at or after entry
  end.
- the `"beat pulse"` system strategy needs no renderer special case:
  it compiles to ordinary moves (entry prims + a pulse move), and the
  renderer only ever sees moves. that is the whole point of the prim
  shape — no magic names in the renderer.
- frame checks: the proof checker's C3 check (check 9) and any future
  beat check gain a pulse assertion — e.g. scale at a grid time vs
  scale at a half-beat offset — rather than the current entry-only
  assertion. the existing 18 checks keep passing unchanged: a pulse
  adds tweens inside the hold, it doesn't move entry or exit.

### 5.4 the service (kinesys) + playground — notes, not changes in this proposal

- service: if oz wants the tempo pre-fill (§4.4), the service would
  read bpm from the track's known metadata (suno style tags) into the
  staging path and let a playbook `tempo` override it. no service
  change is needed for the DSL itself to work — a playbook with a
  typed-in tempo compiles and renders with the §5.2/§5.3 changes
  alone.
- playground: the TypeScript port needs the same catch-up the spec's
  "assumptions and gaps" section already lists for v0.2 additions —
  `tempo` on playbooks/sections and `"duration": {"mode": "beat"}`
  on moves — before a pulse playbook round-trips through it. same
  follow-up class, not a new one.

## 6. adjacent gap, noted not scoped: fractional stretch — BUILT Dec 8, 2026 (service 0.8.5)

the proof record's follow-up (item 2, and its "follow-ups this proof
surfaces" section): **the DSL has no "half the window" duration.**
v2's most common timing shape — spread over half the window, close
over the other half (V4 tracking spread) — cannot be written; the
proof approximated it as spread over the full sung duration plus a
0.15s snap close. a fractional stretch (`stretch 1/2`) would close
that gap for V4 and any similar strategy.

**built Dec 8, 2026, service 0.8.5 — this section is now a build
record, not a proposal.** syntax: `stretch <rational>` — a fraction
of the element's window (`stretch 1/2`, `stretch 0.5`, `stretch
50%` — same value; also `over stretch 1/2`). plain `stretch` still
means the full window. valid range is over 0 and at most 1
(`stretch 0`, `stretch 2`, `stretch -1/2` are compile errors).
compiled JSON: `"duration": {"mode": "stretch", "fraction": {"num":
1, "den": 2}}`. expansion is at render time (the window comes from
the job's fresh word timings). linger/overhang decisions, specced
in DSL spec v0.3 and implemented in the renderer: a tween that
starts late (link trigger, stagger) may end past its element's
exit — it runs its full authored duration, holds its final value,
and the staging notes say so; it can never block the next element
because tween durations never drive element exit, and linger is
per-element, not global; the video renders to exactly the audio
duration, so nothing past the song end is ever rendered. verified
live by job `05d866fd935e` (dj-hate-you, V4 shape on "No", line 49
word 1, window 1.20s): frame checks 4/4 — ink width peaks
mid-window, halves symmetric, close completes by window end.
DSL spec v0.3 (`dsl/dsl-spec-2026-12-04.md`) carries the full
spec; the proof record's item 2 is marked resolved there too.

the rest of this proposal — the beat grid, `pulse`, `tempo` — is
unchanged and still unbuilt. fractional stretch does not need a
grid, and pulse does not need fractional stretch; the two stay
independent.

it is noted here because beat work touches the same duration
machinery: `pulse` adds a third duration mode (`beat`) next to
`fixed` and `stretch`, and `stretch 1/2` is a fractional form of
the existing `stretch` mode. the two are adjacent but independent
— pulse does not need fractional stretch, and fractional stretch does
not need a grid. (update Dec 8, 2026: fractional stretch has since
been built, service 0.8.5 — see the top of this section. the
paragraph above is the proposal as written, kept for the record.)

also adjacent, for the record, not scoped: the proof record's other
inexpressible items (structure group-clear timing, the `max(slice,
floor)` letter-IN form, ring radius, center-stack exit linger) are
untouched by this proposal.

## 7. what stays out of scope

- beat detection from audio. the grid comes from a declared bpm, full
  stop. a track whose declared bpm is wrong pulses wrong, and that is
  the author's error to catch, the same as a wrong lyric range.
  revised by §9.1: detecting the bpm to *fill in* the declared number
  is now wanted — the grid at render time still comes from the
  declared value, never from onset analysis in the renderer.
- tempo maps / ramps (bpm changing continuously). a section override
  covers a step change; a ramp is a different feature.
- any change to existing prims, strategies, or the v0.2 JSON shape
  beyond the additive `tempo` and `"mode": "beat"` fields. v0.2
  playbooks compile byte-identical with no tempo declared.
- fractional stretch (§6) — built Dec 8, 2026, service 0.8.5; no
  longer out of scope, recorded in §6.
- no deploys, no service changes, no playground changes ride with
  this proposal. the §5.4 notes are there so the follow-up work is
  visible, not so it starts now.

## 8. open questions (beyond oz's calls in §4)

- should `pulse` allow a `hold` clause (a pause after each pulse
  cycle)? v2 has none — the up/down halves fill the beat exactly —
  so the proposal leaves it out. if a use case shows up, it's one
  clause.
- should the pulse amplitude be allowed to decay across the hold
  (1.08, then 1.06, then 1.04...)? v2 holds it constant. left out;
  a decay would be a new parameter, not a correction.
- does the grid need a time signature or a downbeat marker beyond
  `offset` (e.g. pulse only on beats 1 and 3)? `every 2 beats` plus
  an offset already expresses that. no new machinery proposed.

## 9. oz's decisions (Dec 8, 00:33 CST)

recorded after oz read the proposal. these supersede the §4 questions
they touch; the rest of §4 is still open.

### 9.1 bpm is auto-detected where feasible, and it's a song property, not just a DSL line

- when a song first loads / a playbook first starts up, bpm is
  detected from the audio where feasible and auto-populated into the
  playbook's tempo. the author can alter it.
- bpm is displayed separate from the editor as a song property the
  user can change — a properties panel in the playground, not a line
  buried in the DSL text. the property is the default tempo; the
  property and the playbook's tempo declaration are one fact, not
  two — the property IS the declaration, shown and edited outside
  the editor.
- this decides §4.4 (yes to pre-fill) and extends it: the source is
  detection from the audio, not only track metadata. metadata (suno
  style tags) is still a fallback source where detection isn't
  feasible or returns nothing.
- open: where detection runs — service pipeline (cached, shared by
  every client, same stage as transcription) or in the playground on
  the audio file. service-side is the natural fit, but it's a call
  for the implementation pass.
- open: what "not feasible" means in practice — a track with no
  clear pulse should leave the property unset, not fill in a wrong
  number. detection can be wrong by a factor of two (half/double
  time) on some tracks, which is exactly why the property stays
  editable; a wrong-but-confident number is worse than none.

### 9.2 mid-track tempo change is a `bpm` directive

- to change tempo mid-track, the playbook uses a `bpm` directive in
  a section (`bpm 62`, rational numbers as elsewhere). this replaces
  the proposal's `tempo 62 bpm` section-override spelling — the
  keyword is `bpm`, the unit is implied.
- the top-level tempo keeps the proposal's shape but lives in the
  song property (§9.1); the directive is the override mechanism.
- a ramp (continuously changing bpm) is still out of scope — the
  directive is a step change, same as §7.

### 9.3 other metadata: key, and reactive audio variables

- the same treatment extends to other extracted metadata: the track's
  tonal center / key is detected and made available to the song as a
  property, like bpm.
- further: the current dominant frequency / tone class (the chromatic
  note sounding at that moment) and amplitude are exposed as
  variables the playbook can use, so a playbook can add dynamics
  driven by the audio itself — e.g. scale or colour responding to
  amplitude, or a move keyed to the note class.
- honest split, recorded here because it changes the cost: key and
  bpm are static per-song metadata — detect once, display as a
  property, done. dominant frequency and amplitude are time-varying
  signals — they need per-moment analysis (an extraction stage in
  the pipeline, cached like transcription timings) and a binding
  syntax in the DSL for a playbook to use them. that is a bigger
  design piece than the beat grid, and it gets its own proposal pass
  before anything is built — this section records the intent, not the
  machinery.
- open questions for that pass: what "amplitude" means (whole-mix
  level? per frequency band?), how often the signals are sampled,
  what the DSL syntax for binding a variable to a prim looks like,
  and whether the signals are computed at render time or cached per
  song like timings.

### 9.4 grid anchor — resolved by evidence (Dec 8, Track B)

this resolves §4.1. §4 is left as written; the call and the numbers
behind it live here.

**recommendation: support BOTH anchors, with `per-word` the default.**
the per-word anchor is v2's behaviour and the default; the song-wide
anchor is opt-in per playbook, for songs where it actually works.
the proposal's §4.1 recommendation (song-wide) is reversed on
evidence — not because song-wide is wrong in principle, but because
on the only proven chorus it deletes most of the pulses, and its
promised benefit (pulses on the real beat) has no grounding in the
audio as far as any evidence on hand shows.

#### the experiment

`beat_grid_anchor_analysis.py` (in this directory) builds chorus 3
of dj-guest (lines 45..52, 50 words, 170.23–185.91s, 125bpm,
step 0.48s) twice through the v2 driver's own machinery
(`render_v2.build_elements` + `kinetic.beat_grid` / `Element` /
`Tween`), once per anchor, and compares the scale tweens frame by
frame at 24fps. the per-word build was verified tween-identical to
the real v2 driver first: 50/50 C3 words, 0 mismatched.
`beat_grid_audio_check.py` is the supporting audio check (spectral
flux on `whisperx-exp/dj_guest_16k.wav`, numpy only). full outputs:
`beat_grid_anchor_results-2026-12-08.txt`,
`beat_grid_audio_check_results-2026-12-08.txt`.

#### finding 1 — song-wide doesn't shift the pulses, it mostly deletes them

| | per-word (v2) | song-wide (offset 0.0s) |
|---|---|---|
| total pulses in C3 | 53 | 20 |
| words with zero pulses | 0 / 50 | 32 / 50 (64%) |
| hold time with scale > 1.01 | 7.0s of 8.4s (75%) | 3.0s (32%) |

C3 words are short — mean window ~0.31s against a 0.48s beat — so
a per-word grid guarantees one pulse per word (the grid starts at
entry end by construction), while a song-wide grid only pulses a
word if a grid line happens to fall inside its ~0.12s hold. the
proposal's §4.1 cost paragraph prices only a mid-entry pulse; the
pulse-count collapse is the real cost, and it is the decisive one:
under song-wide, 6.3s of the chorus's 8.4s of hold time shows a
flat, non-pulsing word. where both anchors do pulse, the first
pulse lands 0.074s apart on average (median 0.044s, max 0.28s =
6.7 frames); across hold frames the mean |Δscale| is 0.0275
against a 0.08 pulse amplitude, max 0.0786 — 59% of frames differ
by ≥0.02 (≈3px on a 150px-cap word), 34% by ≥0.04. rendered spot
check at the worst frame (t=176.988s, "steps,"): per-word scale
1.079, 24,533 ink px, bbox 461×148; song-wide scale 1.000,
20,637 ink px, bbox 426×137 — a 35px width difference, plainly
visible. the difference is not subtle, and it is not a phase
quibble: it is whether the chorus pulses at all.

#### finding 2 — the fragility argument inverts

the V4 lesson is real, and the boundary shifts behind it are
measured, not theoretical: whisperx align-only vs the faster-
whisper baseline, C3-region tokens (n=57): mean +0.090s, median
+0.090s, mean |.| 0.114s, p95 |.| 0.314s, max 0.683s; 86% move by
more than one frame, 19/57 by more than a quarter beat. a per-word
pulse train moves by the full boundary shift; wrapped to one beat
the phase shift is mean 0.098s (~2.4 frames), p95 0.195s
(~4.7 frames). and the faster-whisper-vs-faster-whisper case from
the proof record is bigger still: "even" 195.58s local → 197.14s
on the service run, +1.56s = 3.25 beats.

but the visible quantity is not phase, it is whether a word
pulses — and there per-word is the *stable* anchor. Monte Carlo,
300 re-transcriptions of C3 with boundaries jittered by the
measured C3 delta distribution: the per-word pulse count changes
for 0.0% of words (common per-word shift) / 3.0% (independent
shifts of start and next-start); the song-wide count changes for
35.4% / 38.9% — a word that had one pulse and loses it loses its
whole pop. song-wide pulse *times* are exact across runs, but
only for the words that keep a pulse. per-word phase jitters a
few frames; song-wide presence flips for a third of the words.
and the V4 lesson does not transfer 1:1 in the first place: V4
failed because a hardcoded duration made a link never fire — a
render error. a per-word pulse shifting 2–5 frames breaks
nothing; the render still completes, the pop still lands right
after entry. jitter is not failure.

#### finding 3 — offset 0.0s is ungrounded, and 125bpm is uncorroborated

a song-wide grid is only "on the beat" if the offset matches the
track's real downbeat phase, and neither proxy on hand finds one.
word-start phases vs the 0.48s grid are uniform (resultant length
R=0.018 over all 654 words, R=0.031 for C3; R=1 would mean all
onsets on one phase, and a bpm scan over 90–160 finds no bpm with
R above 0.10). v2's own pulses are not on the beat either — C3
entry-end phases are uniform (R=0.102) — so per-word sacrifices
no beat alignment v2 actually had; it preserves exactly what
shipped and read as on-beat. the audio check agrees: spectral-flux
autocorrelation peaks at a 0.432s lag (0.517) and its double 0.864s
(0.561), not at 0.48s (125bpm, 0.200); phase folding at every
candidate tempo is near-uniform (1.04–1.56× mean concentration),
so no downbeat phase is recoverable by this method. two
independent proxies faintly suggest ~140bpm rather than 125
(audio 0.432s lag; line-start phases best at 140bpm, R=0.435) —
suggestive, not conclusive, and a question for the §9.1 bpm-
detection work, not for the anchor call. the point for §4.1 is
narrower: the song-wide default as written (125bpm, offset 0.0s)
rests on a tempo from style tags and an offset from nowhere.

#### the third option, weighed honestly

both anchors with a per-playbook setting and a default:

```
tempo 125 bpm, anchor per-word     # default — v2 behaviour
tempo 125 bpm, anchor song-wide, offset 0.0s
```

in the spec's clause style (§3 table, comma-separated clauses).
JSON: `"tempo": {"bpm": ..., "offset": ..., "anchor":
"per-word" | "song-wide"}`, anchor absent = `per-word`. an
`offset` with `anchor per-word` is a validation error (loud, per
the v0.2 rule — a meaningless offset must not sit there silently).
a section-level override rides on the §9.2 `bpm` directive, same
clause; that detail is for the implementation pass.

cost: one branch in the renderer (grid times from entry end, as
`beat_grid` does today, vs `offset + k × step`), one clause in
the grammar, one JSON field, tests for both paths. that is small,
and it is the honest shape of the problem: the anchor is a
per-song question, not a global one. a fast chorus at 125bpm with
0.3s words wants per-word; a slow song with words held over
several beats wants song-wide, where multiple pulses per word
phase-lock across words into a real groove — something per-word
cannot express. the setting is an escape hatch with an
evidence-backed default, not a punt: the default question *is*
settled (per-word), and the option exists for the case where
song-wide earns it.

what this means for §4.1: the song-wide recommendation is
withdrawn. the grid is per-word unless a playbook says otherwise;
the `pulse` expansion in §5.3 gains the anchor branch; the
authoring guidance note (§5.1) is rewritten to say what the
evidence says — per-word pulse phase jitters a few frames across
re-transcription (measured: mean ~2.4 frames, p95 ~4.7 frames in
C3) but never breaks, while song-wide pulse *presence* flips for
roughly a third of words per re-transcription, and a song-wide
grid needs a fitted offset to be on the beat at all.

#### what is still open (and what would settle it)

- whether a song-wide grid with a *fitted* offset actually looks
  better than per-word to oz's eye. that is aesthetic, not
  numerical: render C3 twice through the v2 driver (the analysis
  script already builds both element sets — an encode is the only
  missing step) and watch them side by side. the default does not
  depend on the answer.
- the track's true tempo and downbeat phase. a proper beat tracker
  (or oz tapping it by ear) could establish both for dj-guest; the
  crude flux analysis here could not. that matters for the §9.1
  bpm-detection work and for any playbook that opts into
  song-wide, not for the default.
- stakes, stated plainly so the call reads at its true size: the
  proof video passed 18/18 with entry-pop only and no pulse at
  all, so the pulse is a subtle 8% scale wobble, not what makes C3
  read as C3. the default matters for preserving v2's exact feel
  and for not silently deleting the effect in fast passages — not
  for passing checks.
