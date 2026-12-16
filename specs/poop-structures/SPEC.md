# poop structures — spec seed v0

a live-coding music dsl where notes and audio are both first-class citizens, written to be used every day.

status: spec seed only. no implementation authorized yet.
provenance: main chat, dec 13 2026, ~02:56–03:03 cst. oz riffing after his phone died on the bus trying to send this idea; tacitus framing in reply. amended dec 13 2026 ~05:23 cst from the "poop structures — music dsl" side chat: ergonomics/syntax ruling (2.12), tacitus proposals in reply (3.9), open question 1 narrowed accordingly. amended dec 15 2026 ~19:32 cst, same side chat: oz's answer to what arrives first (2.13), tacitus proposals in reply (3.10). amended dec 15 2026 ~20:53 cst, same side chat: multiple modes, one of them programmatic (2.14), tacitus proposals in reply (3.11). amended dec 15 2026 ~21:00 cst, same side chat: what arrives after the drums (2.15), tacitus proposals in reply (3.12). oz's decisions and tacitus's proposals are labeled as such throughout — the mirror test applies: claims, evidence, and verdicts in separate columns, or in this case, decisions and proposals in separate sections so nobody later mistakes a tacitus suggestion for an oz ruling.
name: "poop structures" is oz's typo for "loop structures," made in the founding message, immediately recognized as funnier, and kept. canon. working title until oz says otherwise, which he may never, because it rules.

---

## 1. the itch (oz)

oz, dec 13 2026 ~02:56 cst, in substance:

> i want my own dsl for making music. i know euthymia is evolving one and i know things like alda exist, but i want something i can write every day to make a song a day, in a language i can enjoy using. i want it to be programmatic so i can invoke loop structures [typed: poop structures] and conditional branching and all that, but i want audio to be the first class citizen.

then, ~02:57 cst, the amendment that makes the language interesting:

> well i want notes to also be first class citizens too.

then, ~02:58 cst, the runtime ruling:

> i want it to be live coding first because i want to make algomusic, but rendering sets to files should also be a native process that is (mostly) painless.

then, ~03:00 cst, the file-kind ruling:

> i think it should just have a preamble for files that are finished products and meant to be rendered to indicate that. otherwise it's live coding and the main rendering operation available is streaming to a file as it is generated, sorta like recording a set.

then, ~03:01 cst, freeze/bake:

> well there could also be freeze/bake which can capture a sound and make it available as a precomputed sample.

then, ~03:02 cst, the metadata amendment:

> i think it would also be cool if the thing could capture timing information when baking it and pass that through to the sample as metadata so you can still manipulate and explore it like it was being synthesized so to speak.

then, ~03:03 cst, implementation home and the stakes:

> i want it to be primarily implemented in client side javascript so it can run basically anywhere. this dsl is going to be one that lives or dies by its ide i feel. and also by how expressive it is.

then, dec 13 ~05:23 cst, the ergonomics/syntax ruling, after tacitus laid out embedded javascript vs own grammar vs hybrid:

> it's own grammar. i think supporting embedded javascript would be cool but i want it to be its own thing and i want it to be a translation of how i think so i can write it naturally. but i also want it to be designed in such a way as we could design a specialized input layer that would allow for rapid entry of it without needing a keyboard as touch keyboards suck. it can be usable as a fallback but it shouldn't be viewed as primary. like when my phone overheats and drops taps so i make a million typos, that is annoying enough in conversation where context can provide error recovery. in coding it can be disastrous.

everything in section 2 is oz's. everything in section 3 is tacitus proposing, not oz deciding. section 4 is what's genuinely open.

## 2. oz's decisions

### 2.1 a language for a daily practice

the point is not a tool used occasionally for big productions. the point is a language oz writes in every day to make a song a day, and enjoys using. enjoyment is a requirement, not a garnish: a language that is powerful but unpleasant fails the brief even if it can express everything. the daily artifact matters — a dated accumulation of songs, source as journal.

### 2.2 programmatic, for real

loops (poop structures), conditional branching, and by extension the ordinary furniture of programming: variables, functions, composition. this is not a notation format with scripting bolted on. the programmatic layer is the language; music is what falls out when the program runs.

### 2.3 audio is a first-class citizen

sounds are values. a sample, a slice, a rendered phrase can be stored, passed, transformed, sequenced, branched on. audio is not merely the output at the end of the pipeline; it flows through the program.

### 2.4 notes are also first-class citizens

not audio *instead of* notes — both. a note (pitch, duration, velocity, timbre intent) is a value in the same language where audio is a value, and the conversions between them are ordinary operations the programmer invokes in code, not a one-way export step.

### 2.5 live coding first

the home base is live: algomusic, patterns running, code edited while sound continues. rendering to files must also be native and mostly painless, but it is not the center of gravity. live-first is a semantic commitment, not just a ui mode — see 3.3 for what tacitus thinks it implies.

### 2.6 two kinds of file, declared by preamble

a file is one of two kinds, and says so up front:

- **live** (the default; no preamble required): a process. patterns run, edits land, sound continues. the main rendering operation available is streaming to a file as it is generated — recording a set. the recording is a performance artifact: what happened, taped.
- **finished** (preamble declares it): a product. a complete piece meant to be rendered. rendering it to a file is a native, painless operation, and the result is the piece, reproducibly.

the freeze from live to finished is an explicit act by the author: add the preamble, and the file stops being a thing you're playing with and becomes a thing that ships. this mirrors oz's standing preview-first/prod-batched deployment discipline, applied to songs.

### 2.7 freeze/bake

any sound the language can produce can be captured and made available as a precomputed sample. bake a pattern, and from then on it is audio the engine pushes around cheaply: playable, chop-able, pitch-able, stretchable, reversible. the symbolic source still exists in the code; the bake is its rendered form, kept.

### 2.8 bake carries timing metadata

baking captures timing information and passes it through to the sample as metadata, so the baked sample remains manipulable and explorable *like it was being synthesized*. a normal bounce is audio plus amnesia. this bake is audio plus its own score: where the notes were, their pitches, durations, velocities, slice boundaries, cycle positions. quantize after the fact. swing it. mute every third note. re-pitch only the bass notes. slice on its own note boundaries instead of guessing transients. extract the rhythm and apply it elsewhere.

### 2.9 client-side javascript, runs basically anywhere

the implementation is primarily client-side javascript. browser, phone, anywhere a web page runs. no install step standing between an idea and hearing it, no server required for the core act of making sound.

### 2.10 it lives or dies by its ide, and by expressiveness

oz's own stakes, stated plainly: the ide is not packaging, it is half the product. a live-coding language is played through its editor; if the editor fights you, the language dies regardless of its semantics. the other half is expressiveness — the language must be able to say the things oz wants to say, at the speed of thought, daily.

### 2.11 what it is not

- **not euthymia.** euthymia is a touch-first daw, a place you wander, peculiar gadgets, story and open-world experimentation. poop structures is a language you write. they may share dna and even components someday; they are different instruments.
- **not alda.** alda is notation-first: scores, parts, octaves, programmatic features bolted onto a score model. poop structures inverts it: a programming language first, where notes and audio are values and music is the result.

### 2.12 its own grammar, entered through a specialized input layer

decided dec 13 2026 ~05:23 cst. the language has its own grammar; it is its own thing, not javascript with music helpers. embedded javascript support would be cool, but secondary — an escape hatch, not the core and not what the language is.

the grammar's design target is oz's own cognition: a translation of how oz thinks, so he can write it naturally. a grammar that is ergonomic in general but misses how oz thinks fails this section even if it is pleasant for everyone else.

entry is designed around a specialized input layer for rapid entry without a keyboard. the touch keyboard is usable as a fallback and is never viewed as primary. the reason is hardware, stated plainly: oz's phone overheats and drops taps, producing constant typos. in conversation, context provides error recovery; in coding, a silently believed typo can be disastrous. the grammar must therefore be shaped so a non-keyboard input layer can enter it rapidly — that constraint binds the syntax design itself, not just the ide chrome around it.

### 2.13 what arrives first: drums, in a traditional percussive grammar

answered dec 15 2026 ~19:32 cst, in substance: oz has no tidy theory of it, but in practice he generally starts working with drums. first the kick and snare pattern, then the hi-hats — and the hats are where a lot of the thinking happens first, because that is where intricate patterns get laid out, with rushes and stutters. he tends to think in a grammar of traditional percussive patterns: kick at 1 and 3, snare at 2 and 4, then subtle variations, dropping the kicks in different slots as he goes along.

this is the first concrete content of "a translation of how i think" (2.12): the entry point is a percussive skeleton in named beat slots, ornamented most densely in the hat lane, and developed by small variations on a canonical pattern rather than by writing each bar from nothing.

### 2.14 multiple modes, one of them programmatic

ruled dec 15 2026 ~20:53 cst, reacting to the slot-grammar sketch in 3.10: when this goes real it has multiple modes, not just that one. one mode is programmatic, meant for rapid iteration on patterns — mathematical patterns and the like. the slot sketch interested oz; it is not the whole language.

granularity decided dec 15 2026 ~20:58 cst: mode is chosen per lane, not as a whole-song stance — stated kick/snare and a generated hat lane coexist in the same bar. what the other modes are beyond slot-stated and programmatic is not yet decided.

### 2.15 what arrives after the drums: the core sound, usually a built bass

answered dec 15 2026 ~21:00 cst: after the drum skeleton, oz reaches for whatever the core sound of the thing will be — usually building the bass. he likes to make his own bass rather than sample them; occasionally he samples an 808 or something.

so the second primitive is not harmony or melody in the abstract. it is a designed sound, most often the bass, and designing it is part of writing the song — a preset name alone does not capture the act. the sampled 808 is the exception that proves the lane is the same either way: built or sampled, it is the bass lane.

the controls oz reaches for first when building a bass (dec 15 2026 ~21:02 cst), in his order: distortion, waveform, and adsr — plus fm/pwm/whatever options. that list is the seed of the voice grammar's vocabulary. filter is of little concern, sometimes tweaked (~21:04 cst). glide went unnamed because it is assumed: all bass to oz is portamento mono usually — it can be polyphonic, but mono porta is his default. the envelope does not retrigger on a glide, usually. portamento time is set per song, and oz wants an apparatus to easily automate it — extend or shrink it — measured in discrete note lengths rather than strict time values (dec 15 2026 ~21:06 cst). glide is constant-time: a bigger leap travels faster and arrives in the same fraction of the note, not constant-rate (~21:07 cst).

## 3. tacitus proposals (not oz decisions)

everything below is framing tacitus offered in the founding conversation. oz has not ruled on any of it. it is recorded because it was part of the riff and may be useful, labeled so it is never mistaken for a decision.

### 3.1 time is the type system

the unification that lets notes and audio coexist: everything in the language has a duration measured in musical time (beats/cycles), and anything with a duration can be sequenced, looped, layered, and branched on. a phrase is a sequence that can hold notes, slices, and baked samples mixed, because they share the one property that matters.

the slogan version: **a note is a promise of audio. audio is a note that already happened.** the language doesn't care which form a value is in until render time, and the programmer chooses when to collapse the promise — bake this phrase and chop it, or keep it symbolic so the key change at the chorus is free.

### 3.2 the conversion functions

if both kinds are first-class, the interesting operations are the crossings:

- a synth is `note -> audio`.
- a sampler is `audio -> (note -> audio)`: pitch a sound around, play it like an instrument.
- analysis/transcription is `audio -> [note]`: recover structure from sound.
- bake is `pattern -> audio + timing metadata` (2.7, 2.8), and with metadata attached, the boundary fully dissolves: a baked sample is both forms at once, with the receipt.

### 3.3 what live-first implies semantically

- **the program never finishes.** in render-to-file, a song is a value the program produces. live, a song is a process the program describes: patterns that are true until further notice. the core construct is not "play this sequence" but "this pattern is now running, until i change it."
- **edits land at bar boundaries.** you change the code; the running system adopts the change at the next cycle boundary; nothing stops. this is what makes live coding feel like playing an instrument instead of submitting batch jobs.
- **patterns as functions of cycle position.** a pattern is `time -> events`. layering is adding patterns. poop structures become pattern combinators: repeat, every-nth-bar variation, conditional on cycle count. branching on audio content is possible in principle — the pattern can listen to what it just played; feedback as a language feature. that is algomusic proper.
- **a clock, not a cursor.** an imperative play-cursor (turtle-graphics style) fits render-to-file; live pattern semantics fit a shared cycle clock that everything is a function of.

### 3.4 the shallow-end constraint

the failure mode of music dsls: they become programming languages that make music *eventually*, after you've written a small framework, and the song-a-day habit dies in week one because writing today's song means debugging yesterday's abstractions. proposal: the language must be enjoyable at the shallow end — three lines makes a loop that slaps — with depth available and never required. this is a harder design constraint than expressiveness, and it is in tension with 2.10's expressiveness stake in exactly the productive way.

corollary: notes being first-class implies a **default voice**. if every song starts with instrument plumbing, the daily habit dies. one good default synth, maybe a few named voices, samples as the escape hatch. (what the default voice sounds like is an open question, section 4.)

### 3.5 determinism and the preamble as contract

proposal: seeded randomness, so a finished file renders the same song every time from its source. live mode owes no such promise — unseeded randomness, live input, whatever — because only finished files promise reproducibility, and the preamble (2.6) is where that promise is made.

therefore the preamble is a contract the tooling can enforce: a finished file that references live input or unseeded randomness should be refused or warned about at render time, not silently rendered into a different song each run. two artifact kinds, kept honest:

- a **performance recording**: audio plus, ideally, the edit history. what happened.
- a **finished render**: deterministic, reproducible from source plus seed. what the piece is.

neither pretends to be the other.

### 3.6 bake as pressure valve, cache, and recursion

- **pressure valve.** live audio cannot stutter, so per-cycle computation must be bounded — but bake means expensive computation doesn't have to be forbidden, only frozen. that generative texture costing 400ms a cycle: bake eight bars, loop the bake. two tiers emerge: build-time code (arbitrary) and run-time patterns (cheap, bounded), with bake as the bridge.
- **cache.** bakes keyed by the code and seed that produced them, so re-rendering a finished file recomputes only what changed. incremental compilation, but for sound. a finished file may ship with its bakes or regenerate them deterministically at render.
- **recursion.** bake a pattern, write a new pattern over the bake, bake that. generations of audio, each a sample the next generation treats as raw material — remix of remix, glitch of glitch, as a language primitive. this is oz's existing artistic practice with a syntax.

### 3.7 timing-metadata bake converges with roland in the deep

a baked sample with timing metadata is audio with its score attached: provenance through every transformation. analysis of an external recording produces the same type — audio plus timing structure — which is exactly the representation roland in the deep is built on (stems, word timing, pitch contour, harmony/structure). proposal to note, not a decision: the corpus work and the language work may be the same work wearing two hats, and the metadata format is where they would meet. no existing music dsl tacitus knows keeps provenance through bake; alda bounces to amnesia, samplers start from amnesia, tidal-style patterns know structure but trigger dumb samples.

### 3.8 ide implications of client-side javascript

given 2.9 and 2.10, tacitus's sketch of what the ide owes the language:

- **webaudio** as the audio engine; the browser is the runtime, the phone is a legitimate instrument.
- **hot reload** as a first-class editor act: edit, hear it at the next bar, no restart, no stop.
- **inline pattern visualization**: see the cycle, where events fall, what is currently true — the editor shows the music's shape, not just its text.
- **sample browser**: the library at hand inside the editor, auditionable, droppable into code (drag and drop, per standing rule for upload surfaces).
- **bake inspector**: click a baked sample, see its timing metadata — notes, boundaries, structure — because 2.8 makes that metadata real and the ide should let you explore it, per oz's own word: explorable.
- **shareable urls**: a song as a link; source in the url or behind a short id, opens in the ide, plays. the daily song is postable the day it's written.
- **mobile interface early**, per standing rule: phone layout and touch targets from the start, verified at phone width, not retrofitted.

### 3.9 what 2.12 implies for grammar and input layer (tacitus, dec 13 ~05:23 cst)

proposals offered in reply to oz's ruling; oz has not ruled on these:

- **the grammar is made of chunks, not characters.** every common unit — note, rest, voice, loop, transform, conditional — should be one big tap or gesture inserting a whole token. syntax needing precise punctuation on the common path fights the input layer forever.
- **a dropped tap fails locally and loudly.** the worst case is not a parse error; it is a silently valid program playing a different song. second worst is one typo killing the whole file. proposal: the last good version keeps playing, the broken edit is quarantined to its line/chunk, and the ide shows exactly which chunk is incomplete.
- **the input layer writes text; it does not replace text.** taps produce visible tokens in the source, undo works chunk by chunk, and the file still reads as the song. that is the line between this and euthymia: the input layer is a compiler for fingers, not a second representation.
- **context-sensitive next moves.** because the grammar knows what is valid next, the input layer can offer only valid continuations as large targets — error prevention, which beats error recovery when the hardware drops taps.
- **the open core of 2.12:** "a translation of how i think" was undefined when this was written; oz answered dec 15 2026 (2.13): drums first, kick/snare skeleton in traditional slots, hats as the intricate lane, variation by dropping hits in different slots. tacitus's reading of that answer is 3.10.

### 3.10 what 2.13 implies for the grammar (tacitus, dec 15 ~19:32 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **the first primitive is a lane in beat slots, not a note sequence.** kick/snare/hat lanes addressed by traditional position (1, 2, 3, 4 and their subdivisions — the "1 e and a" counting grammar) is the native coordinate system. melody-first notation would be a translation *away* from how oz thinks.
- **canonical patterns are starting points, variation is an operation.** kick 1+3 / snare 2+4 is a named skeleton you begin from, and "same, but drop the kick in this slot in bar 4" is a first-class edit — diff-based composition over cycles — rather than copying a whole pattern and changing one hit.
- **slot lists beat step strings, because of dropped taps.** `kick 1 3` loses one hit if a token drops; `x.......x.......` shifts every later hit if a character drops. positional lists fail locally (3.9), step strings fail globally. the input layer taps lane + slot and inserts one token; order of tokens does not matter, duplicates merge.
- **the hat lane needs the richest local vocabulary.** rushes and stutters are where oz's thinking concentrates, so subdivision, retrigger, and anticipation ornaments belong in the grammar as named chunks, not as arithmetic the author recomputes per bar. what exactly "rush" and "stutter" mean in oz's patterns is still his to define.
- **sketch, for reaction only, not a ruling:**

  ```
  kick 1 3
  snare 2 4
  hat 8ths, rush into 4, stutter the last
  bar 4: drop kick 3, add kick 3a
  ```

- **still open after 2.13:** once the drum skeleton feels right, what does oz reach for next — bass locked to the kick, chords/melody, a sample chop, texture? that order decides the second primitive. and the precise ornament vocabulary of the hat lane.

### 3.11 what 2.14 implies: modes as surfaces over one pattern value (tacitus, dec 15 ~20:53 cst)

proposals offered in reply to oz's ruling; oz has not ruled on these:

- **modes must not become separate languages.** the failure mode of multiple modes is fragmentation: a pattern written in one mode cannot be inspected, varied, or baked from another, and the author ends up translating between dialects of his own tool. proposal: every mode produces and consumes the same pattern value (lanes of timed events, 3.1/3.3). modes differ in how you *author* the pattern, never in what a pattern *is*.
- **the programmatic mode generates; the slot mode states.** mathematical pattern work — euclidean distributions, polyrhythms, prime/fibonacci accents, probability densities, recursion, cellular rules — is generator-plus-parameters, built for rapid iteration: change a number, hear it next bar, a/b it, seed it. sketch, for reaction only:

  ```
  hat = euclid(11, 16) rotate 2
  kick = slots(1, 3), every 4 bars drop 3
  accent where prime(bar)
  ```

- **freeze crosses modes.** a generated pattern can be frozen into stated slots (the pattern-level cousin of bake, 2.7) so it can be hand-varied in slot mode; a stated pattern can be handed to a generator as seed material. if crossing modes loses information, the modes are dialects, and that is the bug to design against.
- **rapid iteration is an ide property as much as a grammar one:** parameter scrubbing with bar-quantized adoption (3.3), instant a/b against the previous parameter value, and the generated slots visible as they change — so the mathematical mode never becomes blind algebra.
- **open, oz's call:** what the modes are beyond slot-stated and programmatic (melodic? audio/sample-first? performance?). granularity is settled: per lane (2.14, oz confirming tacitus's lean dec 15 ~20:58 cst).

### 3.12 what 2.15 implies: voice design is part of the grammar (tacitus, dec 15 ~21:00 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **a lane is pattern + voice, designed together.** if the bass is built per song, sound design cannot be plumbing done before the real writing starts. voice parameters belong in the grammar as chunks the input layer can scrub, with the same rapid-iteration treatment as programmatic patterns (3.11) — change it, hear it next bar, a/b it.
- **built and sampled are the same lane.** synth bass and sampled 808 occupy one lane type; swapping source does not rewrite the pattern. the 808 is also the natural bridge case for notes/audio duality (3.2): a sample played as pitched notes.
- **the default-voice question (open question 2) narrows.** the shallow end still needs a bare note to sound like something with zero design work, but the center of gravity is a *designable* voice with good defaults, not a fixed house synth. defaults are the starting point of the design act, not a substitute for it.
- **sketch, for reaction only:**

  ```
  bass built sub+growl, glide slow
  bass notes 1:c2 3:eb2 3a:g2
  ```

  or, the exception in the same shape: `bass sample 808, notes ...`.
- **the vocabulary, from oz's hands (2.15):** distortion first, then waveform, then adsr, with fm/pwm-style modulation options. proposals: distortion and waveform as discrete named chunks with a scrubbable amount; adsr as named envelope shapes (pluck, stab, swell) with scrubbed stages underneath, because four raw numbers are keyboard-hostile; fm/pwm as modifier chunks on the voice. filter is a secondary tweak, present but not top billing. mono portamento is the bass lane's default behavior, not an option to enable: polyphony is the explicit override. proposal: overlapping notes glide with the envelope riding through (no retrigger), separated notes retrigger, so note duration in the pattern is what writes the glide — no separate glide notation on the common path. porta time is a per-song lane parameter expressed in musical units — fractions of a note, slots, beats — never milliseconds on the common path, and it is automatable like any pattern value: extend/shrink per note, bar, or section (`porta half`, `bar 4: porta double`, sketch only). musical units make the glide tempo-invariant in feel: the same fraction of the note at any bpm.

## 4. open questions

genuinely undecided; oz's calls, in roughly the order they'll bite:

1. **syntax detail, inside the decided shape.** shape is settled (2.12: own grammar, embedded javascript secondary, specialized input layer primary entry, touch keyboard fallback). what remains: how are notes written — pitch names, midi numbers, scale degrees? how are rhythms written beyond the drum-slot grammar oz described (2.13, proposals 3.10)? what exactly do rush/stutter mean in the hat lane? what are the modes beyond slot-stated and programmatic (2.14; granularity settled: per lane)? how does the embedded-javascript escape hatch surface without becoming the core? the shallow end (3.4) lives or dies here.
2. **the default voice.** what does a bare note sound like before any instrument is chosen? one synth or a small named set? whose aesthetic — and can a song override it in one line?
3. **sample library: referencing vs embedding.** when a song uses samples, does the source reference a library (and which library, hosted where) or embed audio? embedding makes source files stop being journal entries and become binary blobs with delusions; referencing makes finished renders depend on the library still existing. bake cache (3.6) interacts with this directly.
4. **timing semantics in detail.** cycle length, tempo representation and changes mid-piece, swing/groove as values, polymeter, how conditional branching on cycle count and audio content actually reads in code.
5. **the name.** "poop structures" is the working title and canon as a joke; whether it is the real name, a codename, or the name of the loop construct inside a differently-named language is oz's call. tacitus's vote is recorded above and is not neutral.
6. **finished-file preamble format.** what exactly the preamble declares (seed, length, tempo, title, date?) and what validation it triggers (3.5).
7. **relationship to euthymia and the 343 engine.** shared components, shared sample/metadata formats, or fully separate? not urgent; noted so it is a decision rather than an accident.

## 5. non-goals (for now)

- no implementation yet. this is a spec seed, captured the night of the riff so it doesn't evaporate. building starts when oz says so.
- not a daw. no timeline-and-clips editing surface; the source text is the canonical representation and the ide serves it — with entry primarily through the specialized input layer (2.12), not the touch keyboard.
- not a notation/engraving system. scores are metadata (2.8), not sheet music.
- no users but oz, initially. song-a-day for one person; other people are a later question, if ever.

## 6. smallest honest proof (proposal)

when oz says build: one page, client-side js, an editor pane and a play button. a default voice, notes and one sample source both first-class, a loop construct and a conditional, edits landing at bar boundaries, record-the-set streaming to a file, and bake with timing metadata visible in an inspector. three lines slaps or the shallow end is wrong. everything else — finished-file preamble, shareable urls, library — after the proof proves the feel.
