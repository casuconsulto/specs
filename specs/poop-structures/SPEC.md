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

this is the first concrete content of "a translation of how i think" (2.12): the entry point is a percussive skeleton in named beat slots, ornamented most densely in the hat lane, and developed by small variations on a canonical pattern rather than by writing each bar from nothing. corrected dec 15 ~21:11 cst: before the drums, oz auditions and searches for the right drum sounds — auditioning (2.16) precedes the skeleton, it does not only follow the core sound.

### 2.14 multiple modes, one of them programmatic

ruled dec 15 2026 ~20:53 cst, reacting to the slot-grammar sketch in 3.10: when this goes real it has multiple modes, not just that one. one mode is programmatic, meant for rapid iteration on patterns — mathematical patterns and the like. the slot sketch interested oz; it is not the whole language.

granularity decided dec 15 2026 ~20:58 cst: mode is chosen per lane, not as a whole-song stance — stated kick/snare and a generated hat lane coexist in the same bar. clarified dec 15 ~21:21 cst: oz does not have other mode ideas; the point of the ruling is making sure a programmatic mode exists. the mode set is slot-stated + programmatic, open to extension, not an enumerated list waiting to be filled.

### 2.15 what arrives after the drums: the core sound, usually a built bass

answered dec 15 2026 ~21:00 cst: after the drum skeleton, oz reaches for whatever the core sound of the thing will be — usually building the bass. he likes to make his own bass rather than sample them; occasionally he samples an 808 or something.

so the second primitive is not harmony or melody in the abstract. it is a designed sound, most often the bass, and designing it is part of writing the song — a preset name alone does not capture the act. the sampled 808 is the exception that proves the lane is the same either way: built or sampled, it is the bass lane.

the controls oz reaches for first when building a bass (dec 15 2026 ~21:02 cst), in his order: distortion, waveform, and adsr — plus fm/pwm/whatever options. that list is the seed of the voice grammar's vocabulary. filter is of little concern, sometimes tweaked (~21:04 cst). glide went unnamed because it is assumed: all bass to oz is portamento mono usually — it can be polyphonic, but mono porta is his default. the envelope does not retrigger on a glide, usually. portamento time is set per song, and oz wants an apparatus to easily automate it — extend or shrink it — measured in discrete note lengths rather than strict time values (dec 15 2026 ~21:06 cst). glide is constant-time: a bigger leap travels faster and arrives in the same fraction of the note, not constant-rate (~21:07 cst).

### 2.16 auditioning brackets the construction

answered dec 15 2026 ~21:09 cst: oz does not really have a specific process he follows after drums and the core sound. usually he is auditioning samples, or experimenting with synthesizers and presets, to get an idea of a sound he might want to use. and ~21:11 cst, the correction that reorders everything: before the drums, he has to audition and search for the right drum sounds too.

so the real sequence is audition drum sounds → kick/snare skeleton → hats → core sound (usually built bass) → exploratory auditioning with no fixed layer order. auditioning is not a phase after construction; it brackets it. the language and ide must support auditioning as a first-class act from the first minute, not treat it as something that happens outside the tool before the real writing resumes.

audition context shifts with the track's maturity (~21:12 cst): drum sounds are usually found solo, same with synth sounds; as the track gets more developed, oz might audition things alongside the playing track. solo search early, in-context audition later — both are real, neither replaces the other.

### 2.17 where sounds come from: an amassed library, built-ins only

answered dec 15 2026 ~21:13 cst: whatever oz has available — usually a sample library he works on amassing over time. in FL Studio he typically only lets himself use built-in vsts, so projects stay portable and potential collaboration is easier.

two facts for the design: the sample library is personal and accumulated, a growing asset the language auditions from; and portability is a self-imposed discipline oz already practices — no third-party dependencies that would stop a project opening on someone else's machine.

referencing vs embedding ruled dec 15 2026 ~21:14 cst: reference the library while writing, bundle the used samples when finished/shared.

### 2.18 rush vocabulary

defined dec 15 2026 ~21:18 cst: a rush is typically subdivision of notes speeding up. oz's concrete moves:

- split, say, 4 quarter notes into 1/64th notes, remove every 4th one, and ramp velocity (and often pitch) up across the result.
- or set a velocity first, then slice, then remove every 4th — giving 3 repeated notes of one velocity, then 3 more of a different velocity, and so on. order of operations is audible: ramp-after-slice is smooth, set-then-slice is stepped in groups.
- fills, especially snare fills, where the note subdivision steadily ramps up over time.
- triplet divisions used inside a non-triplet song.

so rush is not one ornament; it is a family built from subdivision, thinning (remove every nth), and parameter ramps, applied in an order oz chooses deliberately.

### 2.19 stutter vocabulary

answered dec 15 2026 ~21:19 cst: stutter is usually one of these things — large groups of very finely subdivided notes, velocity ramps, etc. it lives in the same operation family as rush (2.18). working definition adopted ~21:21 cst (tacitus's phrasing, oz accepted it as working, unsure a real difference exists): a rush is directional, speeding up toward somewhere; a stutter is a dense group that sits and repeats as texture.

### 2.20 default voice: a default template with startup sounds

answered dec 15 2026 ~21:22 cst: there should be a default template, with default startup sounds, that can be replaced easily. oz always used to have one. the default template's name is **Little Chimpus** — provenance: dictation garbled "templates" into "little chimp," oz repeated it back as Little Chimpus, then confirmed ~22:00 cst that was the garble and he loves it. typos become infrastructure, again. contents of oz's old template: not remembered (~22:00 cst) — design from the mapped process instead of reconstructing it. tacitus proposal accepted by oz (~22:01 cst, "sure"): Little Chimpus opens with the skeleton already playing — eight bars, kick/snare/hat/bass lanes, placeholder startup sounds, default key/tempo — something to react against rather than silence. oz can save his own template as the default, replacing Little Chimpus (dec 16 23:59 cst).

so a new song does not start silent or with plumbing: it starts from a template whose sounds are present and playable immediately, and replacing them — by auditioning (2.16) or designing (2.15) — is the normal first move, not a setup chore.

### 2.21 pitch is scale degrees

answered dec 15 2026 ~21:24 cst: generally scale degrees, because in the piano roll oz usually has it laid out with the scale degrees highlighted for whatever scale he is using. pitch thinking is relative to a chosen scale, not absolute note names. (consistent with his scale-mode work elsewhere: trackist degree rows, euthymia scale keyboard.) and ~21:24 cst: oz also likes the idea of intervals — being able to do composition based off intervals too. degrees are how he thinks now; interval-based composition is an addition he wants, not a replacement. interval unit ruled ~21:26 cst: both — scale-step moves (still intervals, the ones that occur within a scale) and actual intervals (real semitone size, can leave the scale), with preference for scale steps. key/scale timing (~21:27 cst): whenever — more often than not picked up front, but it is a vibe, not a step in a procedure.

### 2.22 tempo is found by feel

answered dec 15 2026 ~21:27 cst: tempo is found by feel — usually picked up front, often modified after. like key/scale (2.21), it is a starting guess the song then argues with, not a fixed declaration.

### 2.23 constrained scales

ruled dec 15 2026 ~21:28 cst: for scales, poop structures must support constrained scales like what is in trackist and planned for euthymia. in those designs a scale is a constraint — the set of tones available, shown graphically as which of the 12 tones are present, with custom scales built by toggling degrees, root transposable, and playing surfaces that only offer scale tones (trackist degree rows/pads; euthymia all-white morphing keyboard, root indicated). the scale is not a label on the song; it bounds what notes can be entered. representation ruled ~21:29 cst, diverging from trackist's deferral: cents-native from the start, so microtonal scales are first-class citizens.

### 2.24 groove: manual jitter, quantization, some swing

answered dec 15 2026 ~21:29 cst: oz generally adds a bunch of manual jitter to his drum patterns so they are not perfectly on beat. quantization happens a lot. swing less so, but it is there.

so the grid is a reference, not a cage: hits sit near slots with deliberate offsets, quantization is a tool applied often (not a default state), and swing is an occasional seasoning rather than the groove's main mechanism. mechanism detail (~21:31 cst): in FL Studio oz alt-drags individual notes slightly off beat; here, a dial to adjust jitter would be cool. and layering is part of the groove: he will layer like six snares, each hitting at a different moment, never all at the exact same moment. groove is per-lane (~21:32 cst): hats generally stay quantized — very rarely heavily jittered, a little sometimes — because oz wants them to be the consistent rhythm of the track. the hats anchor; kick/snare smear around them. the layered snares are generally different snares, auditioned for how well they work together — sometimes deliberately weird ones that do not work together, sometimes pitched down.

### 2.25 the sample stack: one trigger, a family

proposed by oz dec 15 2026 ~21:33 cst: each layered sample is its own element, but it would be neat to have a notion of a stack of samples that can be triggered by controlling just one sample — with parameters jittered across all of them, not just timing offsets, certain parameters modulated across the family.

so the stack is a first-class voice: one pattern triggers it, members remain individual elements, and family-level parameters spread/jitter across members. spread parameters (~21:34 cst): pitch, pan, filter, and level most likely. distortion definitely not — oz rarely distorts drums, and when he does it is all the same amount for a consistent sound across them, though spreading it would be worth experimenting with in the future. envelope spread is unexplored: samples already have their own natural envelopes.

### 2.26 loop length: multiples of eight

answered dec 15 2026 ~21:33 cst: oz almost always works in multiples of eight — eight or sixteen bars, typically eight in normal time and sixteen in half time. smaller loops sometimes for a little looping idea; rarely four.

### 2.27 arrangement: the loop mostly stays the song; variations are the struggle

answered dec 15 2026 ~21:35 cst: the loop mostly stays the song; oz makes a couple of loops. in FL Studio he likes making the entire section in one big loop, then splitting the pattern apart into sub-patterns so each instrument has its own pattern, which he can swap around, move, drop and add easily. variations are something he has always struggled with, and making sections past a simple theme; if this system could make variations easy — programmatic generation as the way to make variations easy — that would be awesome. variation kinds (~21:58 cst): fills, mutations, dropping and adding — all of them. and the principle, oz's words: randomness isn't a quality of the tactic, it's a quality of the constituent decisions made within the tactic.

### 2.28 harmony: stacked degrees, played in; named chords for theory

answered dec 15 2026 ~22:03 cst: oz tends to play notes with the typing keyboard in FL Studio and record within a scale, so entry is constrained. stacked degrees is the closest description of his harmony thinking, spatially in terms of scale degrees. working with named chords would make it easier to do music theory and implement cadences.

### 2.29 recording and quantization: human timing kept, quantize as texture tool

answered dec 15 2026 ~22:08 cst: oz tends to keep human timing when recording played notes, and often re-records if timing is too far off; sometimes quantizes, snap-to-grid more than partial. he also likes quantization in weird ways to generate interesting textures — taking an extraordinarily chaotic, complex thing and quantizing it to 8th notes to see what harmonies it makes; 8th-note swing on a not-super-stable 16th-note-dominant pattern. beyond 32nd notes quantization loses its value for him, except quantizing on note entry to enter a rush — but rushes are usually built top-down, not bottom-up.

### 2.30 own audio: occasional, mood-dependent

answered dec 15 2026 ~22:10 cst: recording his own guitar/voice into a song happens occasionally, more rarely, depending on mood. samples and synths are the center; own-audio capture is a supported lane type, not the main road.

### 2.31 mixing and effects: shared spatial buses, sculpted in place, sidechain beyond ducking

answered dec 15 2026 ~22:14 cst: mixing/effects toward the end, sometimes as he goes. usually a delay bus and a reverb bus so all instruments share the same spatial lane — consistent reverb and delay across tracks. in FL Studio he often used Gross Beat on samples or eventually on the master bus, then recorded over the timeline doing automation on that master Gross Beat. eq gets added along the way; sounds sculpted in place. compressors heavily used. chorus/flanger not so much. distortion yes. experimental and weird effects liked; bit crush and waveshaping especially loved. sidechaining liked, and he has always wanted to explore sidechaining as an automation lane for more than just ducking volume — no particular targets in mind (~22:15 cst): just the signal from one channel controlling a parameter of another, in general. (rhymes with his dec 1 daw-as-api position: everything is signals with roles, control signals are still signals.) his imagination immediately goes to sidechain feedback (~22:15 cst): one channel drives another, and that channel sidechains back into the first.

### 2.32 automation: stated, mathematically defined; signal routing same system

answered dec 15 2026 ~22:17 cst: state it. drawing curves is cool and performing it is fine, but those tend to be messy, and oz keeps wanting them perfect, so he redraws/re-records over and over, each time often losing something from the last time and gaining something too. mathematically defined automation would be really useful. signal-based routing and automation as well (the sidechain thing, 2.31).

### 2.33 done = rendered and syndicated everywhere

answered dec 15 2026 ~22:19 cst: a day's song is done when the file is rendered and uploaded — SoundCloud, YouTube, Bandcamp, wherever; rendered and syndicated to all outlets. sharing is probably a step in it too (~22:19 cst): all three forms would be cool — one link that does all three, default is the song link, plus a /remix url that shares the session for remixing; all uploads should probably carry a link to that, and if the service supports it, the text source that generates the song.

### 2.34 syntax direction: lane-lines in plain words, as compositional syntax

answered dec 15 2026 ~22:33 cst: the lane-line plain-words sketch (kick 1 3 / snare 2 4 / hat 8ths, rush into 4 / bass built saw, distortion heavy, adsr pluck / bass notes 1:1 3:b2 3a:5) is okay *as a compositional syntax*. the qualifier matters: composition is one surface; programmatic mode (2.14) and performance entry may read differently. programmatic syntax (~22:35 cst): oz imagines it more inspired by programming syntax. and a beat-construction syntax could literally be a spatial grid in text form — his sketch: a `#div=1/16` declaration, then per-lane rows like `kick:oxxxxxxxxxoxxxxx`, `snr:` — but in a more sensible manner. so the mode set (2.14) grows a third named surface: compositional (plain words), programmatic (programming-inspired), grid (spatial text).

### 2.35 grid cell alphabet: velocity digits, repeat letters

answered dec 15 2026 ~22:38 cst: in grid mode, 0-9 are velocity landmarks, 9 = 127/max and the others scaled accordingly. repeats get their own notation: o for a single hit, a for two hits in that subdivision, b for three, and so on up to whatever is a sensible amount. specialized types like rushes and shuffles may get their own notation too. scope (~22:40 cst): grid is for defining single parts for one-shot samples quickly, to iterate on them; more control means switching to another mode — e.g. just the kick pattern in its own grid line, then back into a different mode. subdivision detection from dot-count was considered and rejected by oz as too complicated / layout gets wonky; keep the 4-cell grouping structure. velocity detail (dec 16 00:59 cst): 0 = softest audible, linear scaling (oz: "i think" — tentative). repeat cap (tacitus's call at oz's delegation, dec 16 23:58 cst): a–h, two through nine hits; denser than that is a rush cell or another mode.

### 2.36 ide surface: lane grid + source; audition slides in

answered dec 15 2026 ~22:42 cst: the phone surface is lane grid and source together; the audition browser slides in over it rather than dominating. cell editing (~22:43 cst): tap always places — a mode/brush decides what tap places, no tap-cycling through states. deletion is the eraser brush as a mode; otherwise single-note deletion is hard, by design. programmatic mode must be accessible by phone (~22:44 cst) — not keyboard territory with phone value-tweaking. expression depth on phone: as deep as the operator is willing to go. naming (~22:45 cst): chunk-picked names by default, with freedom to change at will — naming never forces the touch keyboard.

### 2.37 conditionals and loops: basic, and load-bearing for variation

answered dec 15 2026 ~22:47 cst: the conditions (every-n-bars, bar/section conditions, conditions on other lanes) plus basic conditionals generally — with variables and other typical programmatic things, plain conditionals too. conditionals and loops are pretty important for making variation. probability per hit is cool but in practice oz never uses it in environments that have it; maybe he will here if he uses it enough. (his question whether every-n-subdivision is just euclidean sequencing: related, not identical — every-n is fixed stride, euclid distributes k hits as evenly as possible over n steps; they coincide only when the stride divides the cycle evenly.) loop forms (~22:49 cst): repeat-with-mutation sounds cool; while conditionals; for/for-each. and an object interface exposed for manipulating things at a deeper level than the base syntax allows — embedded javascript probably (~22:50 cst), though oz would like to develop their own notion for it, in the direction of smalltalk (the language objective-c's messaging was based on). what oz likes (~22:51 cst): the message syntax where you don't worry about typing, you worry about what the thing can do; live objects everything is cool; and it should be conducive to a repl-type environment. repl vs source (~22:52 cst): the repl is scratch, like lisp — you can start from a preexisting thing you're developing, but oz imagines it starting blank and promoting things directly into the workspace from the repl, sorta like dyalog's apl workspace. reconciliation with Little Chimpus (tacitus proposal, accepted by oz ~22:53 cst): workspace is the song — starts from Little Chimpus by default, blank only if explicitly started blank, or an existing song under development; repl is scratch starting empty each session, can see/send messages to workspace objects, promotion writes a definition into workspace source, unpromoted repl state evaporates.

### 2.38 degree notation: both registers, accidentals as arithmetic

answered dec 15 2026 ~22:55 cst: both register forms — counting degrees (8 = next root up, numbers keep counting) and octave marks (1'). accidentals as sketched (b2/#4) look fine. or 2-/2+ form, so a variable amount can be added to a note degree rather than just simple accidentals; a simple accidental can just be an unornamented plus or minus. units (~22:56 cst): semitones there, c suffix for cents; or b and # if you want.

### 2.39 composition mode rhythm: note values, validated against time signature

answered dec 15 2026 ~23:03 cst, correcting tacitus's slot-address sketch: grid mode is for beat sequencing; composition mode should be based on note-division notations and note values, with the option of validating within the piece's time signature — e.g. a pattern with only 3 quarter notes in 4/4 registers as an invalid pattern unless it carries a time-signature shift. what falls out: the actual notes can be separate from this notation. alda is a possible inspiration here. streams (~23:07 cst): both combined and separate, but separate streams are the primitive, and rhythm is the validator. more notes than the rhythm suggests: map what's provided into it as best as possible, discard what remains — or carry it into the next one if possible (oz's open question). specific notation needed for chords and dyads, and octave number; note names with octave attached permissible despite degrees/intervals being preferred. octave motion preferred as a glyph saying the lane is moving up/down an octave going forward, so focus stays on degree and interval identities. chord forms: stacking degrees with colons (1:3:5), intervals (1min3p5), names (1maj). overflow (tacitus proposal, accepted by oz ~23:08 cst): carry by default — pitch stream is a stream, unconsumed notes are next; discard only on explicit reset/restart. glyph reuse across modes is fine because grid and composition are different modalities. underflow (~23:11 cst): cycle the pitch stream, never hold/stretch the last note — duration is determined by the rhythm/timing, not by how many notes are in the phrase; fits the polymetric behavior above. rhythm notation register (~23:11 cst): both alda-ish compact and plain words. validation strictness (~23:12 cst): plays with a visible warning, not hard-invalid. time-signature scope (~23:38 cst): typically a global move (traditional: signature belongs to the timeline, changes at a barline for every part); a pattern carrying its own signature is the escape hatch. tuplets (~23:39 cst): both ratio and named forms, compact suffix too (8t = triplet eighth). dyads (dec 16 00:54 cst): 1:5 — colon stacking consistent with chords; + is for accidentals going up. octave motion (dec 16 00:58 cst): ^ up, v down.

### 2.40 modern compositional techniques stay relevant

answered dec 15 2026 ~23:38 cst: modern compositional techniques should still have relevance and apply — all of phasing/process music, serial rows, aleatoric/chance operations, spectral/microtonal harmony, extended techniques, graphic-score-ish instructions (oz: "yes" to the list). priority (~23:40 cst): extended and graphic are not super important; the yes was erring on the side of too much rather than caring deeply about each. arrangement syntax (~23:40 cst): all of section list, counts (chorus x2), and timeline placement, plus named sections composed by assignment, e.g. body = verse chorus. lyrics (~23:41 cst): aligned stream, not just comments. velocity (~23:43 cst, oz delegated: "whatever makes the most sense"; tacitus call): separate stream primitive like pitch/lyrics, note-attached velocity as override. generalized (~23:43 cst): any parameter can be a stream zipped against rhythm. sample chopping (~23:44 cst): both slice-index streams and named waveform regions. reuse (~23:44 cst): a library of own functions/tactics importable across songs. live errors (~23:45 cst): last good version keeps playing, visible warning. undo (~23:46 cst): full version history to scrub/audition, maybe. collaboration (~23:47 cst): simultaneous eventually, maybe with the condition two people can't simultaneously edit the same pattern; stacking patterns means two people can edit the same stretch of time, different parts. performance (~23:48 cst): editing is performance; macro/scene things maybe eventually, e.g. orchestrating several sets as discrete clips. midi in/out (~23:48 cst): later, but definitely a thing — controlling live instruments would be cool. exports (~23:49 cst): as many as possible. imports (~23:49 cst): midi core because cheap, audio analysis later. visuals (~23:50 cst): generated from the music, with a separate dialect for vj programming — same primitives, different dialect. learning (~23:50 cst): example songs to remix, tutorials, template, and docs — all of the above. governing contrast (~23:50 cst): euthymia is minimal, this is maximal. name (~23:52 cst): poop structures is definitely maybe not forever. input values (~23:53 cst): both drag-scrub and tap-for-dial, to support coarse and fine movement. programmatic shape (~23:54 cst): message-passing style, not pipes or nested calls; each send returns the object so sends follow each other (hat rotateBy: 2 thinEvery: 3). parsing model (~23:57 cst, oz): five tokens — first the sink receives hat, which consumes all arguments sent to it (no colon); then rotateBy, which wants one argument; then 2, which wants none; then thinEvery, which wants one; etc. arity is known per token, so no separator needed. oz notes this is slowly becoming forth, but + is infix, not prefix. seed (dec 16 00:05 cst): every song has a global seed, defined internally when the song is first started, overridable by the operator; declaring a seed is liked.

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

### 3.13 what 2.16 implies: auditioning inside the loop (tacitus, dec 15 ~21:09 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **two audition contexts, by track maturity (2.16).** solo search is the early default: flip through drum sounds and synth sounds on their own, fast, no pattern required. in-context audition is the later mode: a candidate is tried *in a lane, over the track already playing*, adopted at a bar boundary (3.3), kept or rejected without stopping. the ide owes both surfaces and an easy flip between them; forcing in-context audition early would slow the search, and solo-only audition late answers the wrong question.
- **candidates are cheap and reversible.** flipping through samples/presets is browsing, not editing: nothing is written into the source until oz keeps one, and keeping one writes the chunk (sample reference or voice design) into the lane. rejected candidates leave no trace in the file.
- **presets are starting points for experiment, not destinations** — consistent with building his own bass (2.15): a preset that gets kept becomes voice parameters he can then distort, reshape, and automate, not a black box name. same for samples: kept, then chop/bake/manipulate (2.7–2.8).
- **this makes the sample/preset library a load-bearing ide surface** (3.8's sample browser, promoted): fast flipping with big targets for the input layer, favorites/history, and the referencing-vs-embedding question (open question 3) gets sharper, because auditioning implies a library exists to audition from.

### 3.14 what 2.17 implies: portability as a language property (tacitus, dec 15 ~21:13 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **built-ins only, by construction.** the language's instruments and effects are part of the language, versioned with it, so a song file never depends on a third-party plugin existing on the other machine. oz's FL Studio discipline becomes a guarantee instead of a habit he has to enforce on himself.
- **the library is referenced while writing, bundled when finished.** day to day, source references samples in oz's amassed library by name/id — the file stays a readable journal entry. a finished file (2.6) or a shared song bundles the samples it actually uses, so it opens anywhere. that is the referencing-vs-embedding answer this points to: reference in live mode, embed at the finished/share boundary, never embed everything always.
- **the library itself is an asset with provenance.** amassed over time means it has history: where a sample came from, when it entered, what songs used it. auditioning (3.13) gets better with that metadata — favorites, recent, used-in — and bake metadata (2.8) is the same idea at the sample level.
- **collaboration is a design case, not an afterthought:** another person opens the song, hears the same thing, can edit lanes in their modes. that constrains sample identity (stable ids, content hashes) so a collaborator's library and oz's library can disagree about paths without breaking the song.

### 3.15 what 2.18 implies: pattern operations, not ornaments (tacitus, dec 15 ~21:18 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **the hat lane's vocabulary is operations over spans**: `slice` a span into a subdivision, `thin` it (remove every nth), `ramp` a parameter (velocity, pitch) across it. rush is a composition of these, and composition order is part of the meaning — set-then-slice (stepped groups of 3) and slice-then-ramp (smooth) must both be sayable and visibly different in the source.
- **grouping survives thinning.** removing every 4th 64th leaves groups of 3; the group is a real unit (it carries the stepped velocity). operations should know about groups, not just individual hits.
- **subdivision itself can ramp**: a fill whose subdivision steadily increases is `slice` with a time-varying density, not a list of ever-shorter notes. density as a curve over a span.
- **tuplets are local**: triplet division inside a non-triplet song means subdivision basis is a per-span choice, not a song-level grid. the slot grammar (3.10) has to let a span re-grid itself without disturbing the lanes around it.
- sketch only:
  ```text
  hat bar 4: slice 64ths, thin every 4, ramp velocity up, ramp pitch up slight
  hat bar 4: velocity steps, slice 64ths, thin every 4
  snare fill bar 8: subdivision ramp 8ths -> 64ths
  hat beat 3: triplets
  ```

### 3.16 what 2.21 implies: key/scale as song state (tacitus, dec 15 ~21:24 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **the song declares root + scale; notes are degrees** (with register/octave), so transposing is changing the root and mode-shifting is changing the scale — the written pattern does not change. a bassline written as degrees is portable across keys by construction, same portability instinct as 2.17.
- **out-of-scale notes are explicit chromatic alterations** of a degree (flat/sharp), visibly marked, never silent absolute notes sneaking in.
- **the ide highlights the scale** the way his piano roll does: degree lanes lit, root marked, chromatic rows present but dimmed.
- **input layer loves degrees**: a degree is a small integer chunk — large tap targets, no note-name spelling, no enharmonic traps. this is the non-keyboard grammar (2.12) and the pitch system agreeing with each other.
- **intervals as a second pitch view** (oz wants interval-based composition, 2.21): a melodic pattern can be written as moves from the previous note, making contour the authored thing and absolute position derived. degree view and interval view are two readings of the same pattern value (like modes, 3.11) — write in one, inspect in the other, convert losslessly. interval patterns are transposition-invariant by construction and compose well with the programmatic mode (mathematical patterns over interval sequences). both interval units exist (2.21): scale-step moves stay in key, actual intervals are semitone-exact — the two must be visibly distinct in the source, since `+2` meaning different things in different lanes is exactly the kind of silent ambiguity the grammar exists to kill.
- sketch only:
  ```text
  key f# phrygian
  bass notes 1:1 3:b2 3a:5   (slot:degree)
  bass moves +0 +2 -1 +4      (intervals from previous)
  ```

### 3.17 what 2.23 implies: one scale representation across projects (tacitus, dec 15 ~21:28 cst)

proposals offered in reply to oz's ruling; oz has not ruled on these:

- **scale as data, shared shape**: root + set of available tones (degree toggles), custom scales first-class and named, graphical selector showing which tones are present — the same representation trackist uses and euthymia plans, so a scale defined in one tool means the same thing in the others.
- **constraint applies at entry**: the input layer only offers scale tones by default; leaving the scale is the explicit chromatic alteration (3.16), not an accident. actual intervals (2.21) are the deliberate escape hatch.
- **changing the constraint reinterprets degrees** (2.21): swap scale mid-song and degree lanes follow, which makes scale itself an automatable/variable song parameter, not just setup.
- **cents-native** (ruled 2.23): a scale is a list of cents offsets from the root; 12-tone scales are the special case where offsets are multiples of 100. degree = index into that list. actual intervals can be stated in cents or semitones. just intonation, maqam, edo, gamelan are data, not features.

### 3.18 what 2.24 implies: offsets are data (tacitus, dec 15 ~21:29 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **a hit is slot + offset**: timing offset is a first-class, visible, editable value per hit (in musical units — fraction of a beat — like porta in 2.15), not hidden humanization. manual jitter means oz places the offset; the source shows it.
- **jitter as an operation too**: `jitter amount` over a lane/span for the bunch-at-once move, seeded (3.5) so finished renders are deterministic, with per-hit offsets remaining editable after. manual and generated jitter compose; neither erases the other silently.
- **quantize as an operation with strength**: pull hits toward the grid by a fraction, applied when oz asks, never a silent cleanup pass. partial quantize preserves the feel he placed.
- **swing as a lane/song parameter**, present but not top-billed, matching its place in his practice.
- **layers are a lane concept**: one pattern, several voices stacked, each layer with its own microtiming offset (and presumably level/pan/pitch) — six snares never landing together is one lane with six layers, not six lanes kept in sync by hand. the jitter dial oz wants could drive layer spread as well as per-hit offsets.

### 3.19 what 2.25 implies: family modulation (tacitus, dec 15 ~21:33 cst)

proposals offered in reply to oz's proposal; oz has not ruled on these:

- **stack = voice**: a lane's voice can be a stack; the pattern triggers the stack once, members sound with their own offsets/parameters. members are added/removed/auditioned individually (2.16 per-layer audition), the stack is controlled as one.
- **spread parameters**: for a chosen parameter, the stack holds a center value plus a spread; members take values distributed across the spread (seeded, 3.5). one dial moves the family, another widens/narrows it. timing offset is just the first spread parameter, not the only one.
- **stacks bake** (2.8): a stack frozen to one sample with timing metadata keeps the family manipulable after baking.
- sketch only:
  ```text
  snare stack [snare_a, snare_b pitch down, weird_one, ...]
  snare spread timing slight, pitch slight
  snare slots 2 4
  ```

### 3.20 what 2.27 implies: split, recombine, generate variations (tacitus, dec 15 ~21:35 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **split is native**: a section authored as one loop splits into per-lane patterns without ceremony — in lane terms (3.10) it already is that; a section is a combination of lane patterns, and arrangement is recombining combinations (swap/drop/add lanes per section).
- **variation generators**: programmatic mode (2.14) aimed at the theme: generate candidate variations of a lane/section (mutate slots, thin/densify, rotate, re-voice, transpose degrees, jitter dial moves), auditioned in context (2.16) against the playing loop, kept ones become named patterns. the struggle oz named is generating options, not judging them — so the system generates, oz judges.
- **theme stays canonical**: variations are diffs/derivations of the theme pattern (3.10 variation-as-operation), so a section past the theme is still visibly *of* the theme in the source.
- **tactics are structured, randomness is scoped** (oz's principle, 2.27): a variation tactic — fill, mutation, drop/add — is a deterministic shape with named decision points; randomness lives inside those decisions (which slots mutate, how far, which lane drops), each with its own range/seed. that is what makes generated variations musical instead of random: the tactic carries the musicality, the dice only pick among its options. (correction dec 16 00:05 cst: "never as a global randomize button" was tacitus's invention, not oz's — oz never said no global randomize.)
- sketch only:
  ```text
  section a: kick snare hat bass
  section b: kick snare hat bass, hat vary denser, bass vary degrees +2
  vary hat: candidates 8, audition
  ```

### 3.21 what 2.28 implies: chord as stacked degrees with a name view (tacitus, dec 15 ~22:03 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **chord = set of degrees** (spatial stack), entered by playing (typing-keyboard degree rows like trackist, or the touch input layer) and recorded into the lane as degree chunks — performance in, text out.
- **named-chord view is derived and enterable**: the stack shows its name/function (ii, V7, borrowed iv) when it has one; typing/tapping a name produces the stack. theory becomes a lens over the spatial thing oz already does, not a replacement grammar.
- **cadences as operations**: named degree-movement tactics (2.27's tactic shape) that transform one stack into the next; randomness, if any, in constituent voicing decisions.
- sketch only:
  ```text
  pad stack 1 3 5 -> stack 6 1 3 (vi)
  pad cadence ii V i
  ```

### 3.22 what 2.29 implies: quantize is an operation, not cleanup (tacitus, dec 15 ~22:08 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **recorded lanes keep offsets** (3.18 slot+offset): human timing is data in the source, re-record is the fix for a bad take, not silent correction.
- **quantize(grid, swing, strength) as a named operation** over a lane/span, auditionable before keeping (2.16 in-context audition): snap is the common case, partial available, and the weird cases — chaotic material crushed to 8ths, swung 8ths over unstable 16ths — are the same operation with different parameters, which is exactly why it belongs in the language instead of a menu.
- **grid vocabulary stops where oz's value stops**: 8ths/16ths/32nds first-class; finer grids exist for rush entry but rushes are authored top-down as span operations (3.15), not quantized into existence bottom-up.

### 3.23 what 2.31 implies: buses are lanes, sidechain is a control signal (tacitus, dec 15 ~22:14 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **buses as lanes**: delay/reverb are shared spatial lanes; each instrument lane has send amounts into them, so consistency across tracks is structural, and the bus itself is patternable/automatable like any lane.
- **master performance automation**: a gross-beat-style time/volume shaper on the master (or a sample lane) whose automation is *recorded by performing over the timeline*, landing in the source as an automation lane — performance in, text out, same as played notes (3.21).
- **effect vocabulary by oz's actual reach**: eq and compression as sculpting defaults, distortion/bit-crush/waveshaping as first-class character effects, chorus/flanger available but not top-billed.
- **sidechain generalized**: any lane's envelope/level is a control signal routable to any parameter — filter, distortion amount, bit depth, porta time, jitter amount — with ducking volume as just the default routing. this is the exploration oz named, made ordinary.
- sketch only:
  ```text
  send snare -> verb slight, hat -> delay dotted
  master shape: perform automation
  sidechain kick -> bass filter, amount deep
  ```
- **feedback routing is legal** (oz's image, 2.31): mutual sidechains form a control loop; semantics need a defined delay (one audio block minimum, musical units — a beat, a bar — as the expressive choice) plus damping/amount per leg, so the loop can settle into self-regulating pumping, oscillate, or run away on purpose with a limiter as the floor. cycles in control routing are a feature to bound, not an error to reject.

### 3.24 what 2.32 implies: automation as stated functions, takes kept (tacitus, dec 15 ~22:17 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **automation stated as functions of musical time**: ramps, curves, lfo shapes, stepped patterns, and signal routings (2.31) are one system — a parameter's value over time is an expression, editable as chunks, scrubbable, exact. perfection is available without redrawing because the statement *is* the curve.
- **performed/drawn automation keeps takes**: when oz does perform or draw, each pass is a kept candidate (audition/a-b, 3.11), so the lose-something/gain-something cycle stops being destructive — comping automation takes like audio takes.
- sketch only:
  ```text
  bass filter: ramp 200 -> 1200 over 4 bars, ease in
  hat level: lfo triangle, period 2 bars, depth slight
  ```

### 3.25 what 2.33 implies: one render, many outlets (tacitus, dec 15 ~22:19 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **finishing is a pipeline, not a chore list**: finished preamble (2.x) renders deterministically, bundles samples (2.17), and syndicates — audio outlets take the file, video outlets take file + generated visual, metadata (title/tags/description) authored once in the source and adapted per outlet.
- **syndication status is visible state**: which outlets landed, which failed, retry without re-rendering; the day's song isn't done until the board is green or oz waives an outlet.
- **one canonical link, three depths** (oz, 2.33): the song link is the default face; /remix opens the session (source + bundled samples, 2.17) forkable in the ide; live join hangs off the same link. every syndicated upload carries the canonical link, and the generating text source itself where the service allows it — the song advertises its own recipe.

### 3.26 what 2.34 implies: three surfaces, one pattern value; grid made sensible (tacitus, dec 15 ~22:35 cst)

proposals offered in reply to oz's answer; oz has not ruled on these:

- **surfaces keep their registers**: compositional plain words, programmatic programming-inspired expressions, grid spatial text — all authoring the same pattern value (3.11), convertible, per-lane choice (2.14).
- **grid sensible-ification**: rows grouped by beat (spaces every 4 cells at 1/16) so position reads at a glance; a small cell alphabet — hit, empty, accent, ghost, tie/continue — with velocity steps as distinct glyphs if wanted; row length validated against div × bars, wrong length fails locally and loudly (3.9) instead of shifting hits; the input layer renders the grid as tappable cells and writes the text row, so grid mode is the most touch-native surface of the three.
- sketch only:
  ```text
  #div=1/16
  kick: o... .... ..o. ....
  snr:  .... o... .... o...
  hat:  o.o. o.o. o.o. o.oO
  ```

### 3.27 grid mode proposals: scoped, one-shot, escape hatches (tacitus, dec 15 ~22:40 cst, at oz's request; accepted by oz ~22:41 cst, "yeah")

- **grid is a scoped block, not a file mode**: a `#div` header opens grid for the lanes under it; compositional/programmatic lines resume after. one lane can be grid while the rest of the song is words — mode granularity per lane (2.14) made literal.
- **repeat velocity**: repeat letters take the lane's default velocity with an optional ramp modifier on the row (`ramp up` / `ramp down` after the row), matching rush practice (2.18) without a combined glyph. uppercase repeat letter = accent velocity.
- **specialized glyphs, small set**: `>` rush cell (subdivision accelerates across the cell), `~` shuffle cell (hits displaced by swing), `-` tie/continue for pitched one-shots. anything more complex exits grid mode — that boundary is the feature.
- **convert, don't trap**: any grid row can freeze into compositional slots or seed a programmatic generator (3.11); grid is the rapid-iteration surface, not a commitment.
- sketch only:
  ```text
  #div=1/16
  kick: 9... .... ..7. ....
  hat:  o.o. o.o. o.oa o.o>   ramp up
  snare 2 4
  bass notes 1:1 3:b2 3a:5
  ```

### 3.28 programmatic section, whole scheme (tacitus, dec 15 ~23:59 cst, at oz's request; kept by oz dec 16 00:46 cst)

oz asked tacitus to propose an ideal scheme for the whole programmatic section for him to consider, and said "keep" after the seed correction below. spine is oz's arity-driven sink model (2.40); the rest is tacitus's scheme, accepted by oz.

- **core parse**: a line is a token stream; first token names the sink; keyword messages (`rotateBy:`) want exactly one argument, unary messages (`reverse`) and literals want none; no separators; each send returns the receiver, so sends follow each other (`hat rotateBy: 2 thinEvery: 3 reverse`). multi-argument selectors don't exist — `spread: #timing amount: 0.1` is two sends. the registry declares every message's arity, so the parser never guesses and the phone chunk bar can always compute valid next tokens. exception: query messages return a value instead of the receiver, spelled with `?` so the break in the chain is visible (`hat count?`, `bass degreeAt: 3?`). commands chain, queries answer.
- **expressions**: inside an argument slot, infix arithmetic/comparison with normal precedence, parentheses for grouping (`hat rotateBy: (bar + 1) thinEvery: 3`, `kick dropWhen: bar % 4 == 0`). `bar`, `beat`, `section`, `self`, `song` are context objects (`bar isPrime?`); conditions on other lanes are queries (`snare hitsAt: beat?`).
- **blocks, conditionals, loops**: square brackets are blocks/closures, parameters with colons; conditionals and loops are messages to booleans, numbers, collections, and blocks — no special statement syntax, every construct chunk-buildable. sketch: `(bar % 4 == 0) ifTrue: [ hat rushInto: 4 ]`, `4 timesRepeat: [ :i | bass transposeBy: i ]`, `lanes each: [ :lane | lane jitter: slight ]`, `[ energy < 0.8 ] whileTrue: [ hat densify ]`, `hat repeat: 4 mutate: [ :p :i | p thinEvery: (i + 2) ]`.
- **definitions and variables**: assignment with `:=`; named tactics are blocks bound to names with declared parameters, becoming messages any lane understands; user-defined messages declare arity by parameter count so the token stream stays parseable; chunk-picked names by default, rename freely (2.36). sketch: `density := 11`, `hat := Pattern euclid: density of: 16 rotateBy: 2`, `rushFill := [ :lane :bars | lane slice: 64 thinEvery: 4 ramp: #velocity ]`.
- **immutability and adoption**: patterns are values; a send produces a new pattern rather than mutating the playing one, and sending to a workspace lane adopts at the next bar boundary — a/b audition, variation candidates, and last-good-keeps-playing fall out of this. sketch: `candidates := hat vary: 8`, `hat adopt: (candidates at: 3)`.
- **randomness with an address**: a tactic declares decision points, each with its own range, drawing from the song's global seed by default (2.40: seed defined internally at song start, operator-overridable); local `seed:` pins a decision independently (`hat vary: [ choose: (2 3 5) seed: 7 ]`). same seed, same song, finished render deterministic. probability per hit exists as a message (`hat chance: 0.8`), demoted, present (2.37). ("no global randomize" in the original proposal was tacitus's invention; oz corrected it dec 16 00:05 cst.)
- **javascript hatch**: marked and bounded, objects bridge both ways (`hat js: [ hits.filter(h => h.velocity > 90) ]`); inside the block is real javascript with the lane's data in scope, the result must come back as a pattern or it errors locally. escape hatch, not the house.
- **errors and repl**: unknown message gets a teaching error naming nearest known messages for that receiver; arity mismatch quarantines the line, not the song; last good version keeps playing (2.40). repl is the same grammar against live objects, scratch state, promotion writes the definition into workspace source (2.37).
- tacitus's own cut list if forced: query `?` spelling (could infer from registry) and `whileTrue:` (repeat-with-mutation plus conditionals cover most of it). not cuttable, per tacitus: arity-known tokens and immutability — those two make phone input and live adoption work.

## 4. open questions

genuinely undecided; oz's calls, in roughly the order they'll bite:

1. **syntax detail, inside the decided shape.** shape is settled (2.12: own grammar, embedded javascript secondary, specialized input layer primary entry, touch keyboard fallback). settled dec 15 evening: pitch is scale degrees, with interval composition in both scale steps (preferred) and actual semitones (2.21); rush/stutter have working definitions (2.18/2.19); three modalities per lane — compositional plain words, programmatic programming-inspired, grid spatial text (2.34–2.35, proposals 3.26–3.27 accepted); phone surface is lane grid + source with tap-always-places brush editing (2.36); conditionals/loops/variables are the variation engine, object interface is embedded javascript probably but own smalltalk-message notion preferred, repl is scratch promoting into the workspace (2.37); degree notation both counting and octave marks, accidentals as arithmetic in semitones with c suffix for cents (2.38); composition rhythm is note values as a separate stream, rhythm validates against the time signature and plays with a visible warning, overflow carries and underflow cycles (2.39). what remains: time-signature shift scope, tuplets inside the rhythm stream, exact programmatic expression grammar, how the embedded-javascript escape hatch surfaces without becoming the core, velocity digit scaling formula (0 = ?), repeat letter cap. the shallow end (3.4) lives or dies here.
2. **the default template's contents.** default voice is answered in shape (2.20: template with startup sounds, easily replaced). remaining: which lanes/sounds the template ships with, whose aesthetic, and whether oz can save his own template as the default.
3. **sample library: where it lives, sample identity.** referencing vs embedding is ruled (2.17: reference while writing, bundle when finished). remaining: where the library lives, and how sample identity survives collaboration (stable ids, content hashes — 3.14). bake cache (3.6) interacts with this directly.
4. **timing semantics in detail.** settled dec 15 evening: loop length is multiples of eight bars, eight home base (2.26); tempo found by feel, usually up front, often modified (2.22); groove is manual jitter plus quantization, swing present but lesser, hats the quantized anchor (2.24). what remains: tempo changes mid-piece as representation, polymeter beyond stream cycling (2.39), how conditional branching on cycle count and audio content actually reads in code.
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
