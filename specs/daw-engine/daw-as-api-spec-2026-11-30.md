# daw as an api — spec draft v0.1

date: 2026-11-30
status: draft, specifying only — no prototype yet
author: oz, with tacitus taking notes

## thesis

a daw, but as an api.

every daw is two things welded together: a machine that knows what music is, and a face that lets you touch it. fl studio, ableton, renoise — same machine underneath, different face on top, and the face is where all the lock-in lives. this project splits them. the engine is the product. the interface is a client.

the engine is an underlying virtual / abstract machine that represents the daw itself. clients connect to it and put their own interface on top of it, however they want.

## the split

- **the engine (server)** owns the state and the rendering. it knows what the song is and it turns that into audio.
- **the interface (client)** owns a perspective on that state. it shows the song one way and sends operations back.
- no interface owns data. if an interface holds state the engine doesn't have, the split has leaked and the interface is becoming a second daw.

consequences of the split:

- the same song can have many faces at once: a web ui, a tui, a cli, an fl-style skin, a tracker skin.
- the engine can run somewhere else from the interface: on the laptop while the phone drives it, on a box while a script drives it, headless while a cron bounces stems.
- anything that speaks the api can drive the daw: a script, an agent, another program. the daw stops being an app and starts being infrastructure.

## what the engine owns

the common core across all daws, abstracted into one system — and after the session's decisions, all of it in signal terms:

- signals. everything is signals: tracks, clips, patterns, arrangement, mixer channels, instruments, effects, notes, automation. the things below are groupings and roles over signals, not separate kinds of thing.
- a timeline: tracks as groupings of patterns with timing offsets; patterns as self-delimiting chunks of signals.
- a mixer graph: nodes (instruments and effects as roles, not types), routing as connections, groups as groupings, sends and returns as connections to a bus with a level.
- a clock: layered — musical time, grid time, micro time — with transport, playhead, tempo, time signature.
- a project: serializable state, loadable and saveable as a whole.
- plugins: instruments and effects as nodes in the graph, user-definable, first-class.

## primitives: signals over time

the core primitive is a **time series of multi-dimensional control data**.

a note, a velocity, an automation point — these are all the same thing once you look at it that way. a piano roll is one view of it: pitch on one axis, time on the other, velocity as a third dimension riding along. an automation lane is the same shape with a different parameter on the axis. an lfo is the same shape generated instead of drawn. sequencing, automation, and modulation stop being three features and become one thing with three faces.

**events versus curves — decided.** a note is a discrete event and automation is a continuous curve, and they are both "signals over time" — but events vs curves is an interpretation (a constraint layer), not a property of the signal. the core stays untyped; the layers say whether a given signal is read as events or as a curve. (decided in the 2026-11-30 session.)

## instruments and effects as first-class citizens

an instrument is dsp plus a ui schema plus state, and it is user-definable. you patch your own instruments into the engine and they display in the ui. same for effects. make your own instruments, your own effects.

the stock / built-in set exists only as example references. nothing built-in is privileged — the stock instruments are just the first implementations of the same interface everything else uses. you don't have to use any of them. you can build something entirely bespoke. the engine hands you the primitives to do it.

this implies a plugin model where:

- an instrument/effect declares its dsp, its parameters, and its ui schema.
- the engine runs the dsp and exposes the parameters as signals (see above — parameters are just more control data over time).
- any client can render the instrument's ui from its schema.

## interfaces (skins)

the engine is primarily web-based so it can be used from anywhere. on top of that, any number of skins:

- **web ui (primary):** the main way in, reachable from anywhere.
- **user-defined interfaces via schema:** a user connects and provides their own schema, and the system scaffolds up an interface for them, however they want it, in whatever manner is most comfortable for them.
- **provided interfaces:** defaults for people who don't want to design their own.
- **tui:** a text-based interface, same engine underneath.
- **cli:** for driving the engine programmatically. this is the load-bearing skin: if the engine is drivable from a cli, it is drivable from a script, and if it is drivable from a script it is drivable by an agent. a cron could bounce stems overnight; the queue could file a render job to it; markus could drive a session.

every skin is a projection of the same state. fl's step sequencer, ableton's session view, renoise's tracker — different projections, same machine. if the primitives are right, a skin is thin. if they are wrong, every skin re-implements half the engine.

## the api shape

the api surface **is** the minimum instruction set. the design question "what is the instruction set?" becomes the concrete question "what operations exist?".

grain matters most here. too fine — set one sample at a time — and clients drown in round trips. too coarse — render the whole song — and no client can build a real interface. the mechanism is **batch operations plus subscriptions**: clients send batches of operations ("do these ten things") and subscribe to state changes ("tell me when the state changes") instead of polling. the grain itself is the conversation: the grain is whatever the user puts in per interaction (coarse or fine), and the engine meets the message at whatever level it arrives. (decided in the 2026-11-30 session.)

api concerns that follow from the shape: versioning (clients depend on the surface), auth (it is a server), and operation granularity per call.

## the instruction set (first draft)

the api surface is the minimum instruction set. first draft, from the 2026-11-30 session — every op follows from a decision made that night:

**lifecycle**
- create (kind, definition) → id. one op, kind-parameterized; kinds come from the schema. convenience methods (create_track, create_signal, ...) are constructed automatically as syntactic sugar — the schema defines kinds, the engine generates the conveniences.
- destroy (id)
- duplicate (id) → id. sugar, maybe.

**signals**
- write (signal, values at times) — events or curve points, interpretation per schema.
- read (signal, range) → values.
- connect (source, destination) — binds a signal to a node input or a group to a bus. agnostic at the core; the role (drive / modulate / audio) comes from the destination input, not the op. schema-specific connection types (connect control → parameter, connect parameter → live value) are optional conveniences the schema defines — scoped connections are sugar; under the surface connect doesn't see types, type enforcement happens downstream in the validation layer.
- disconnect (source, destination)

**nodes**
- no set_param op — parameters are signals, you write to them.
- the dsp definition rides in create: a faust source, a wasm module, or a schema node-type reference.

**groupings**
- group (ids) → id. ungroup.
- place (item, grouping, offset) — the track primitive: patterns placed in a track with timing offsets.

**transport / clock**
- play, stop, pause, seek (position, musical time by default), set_tempo, set_resolution (lpb/tpl).

**project**
- save, load, snapshot, export (render a range — mix or stems).
- rewind (transaction id) — anarchy mode's safety net. every applied batch gets an id; rewind reverts to before it.

**subscriptions**
- subscribe (scope, rate, form) → id. unsubscribe. scope / rate / form per the read-grain decision; the clock subscription carries the playhead in all layers at once.

**schema**
- load_schema (schema) — provide the contract the engine validates against. get_schema for what's active.

delegation is not an op — it's schema policy, routing rules in the contract. recording is not an op either — an audio input is a signal source; capturing is writing to a signal from that source.

open on the list: batch atomicity (if one op in a batch fails validation, does the whole batch roll back?); rewind granularity (batch-level or op-level?); ids and addressing (names vs uuids, stable across save/load?).

## latency stance

correctness first, latency second. latency is one problem per channel, not one problem: control latency, monitoring latency, render latency — different things with different budgets, and an offline bounce doesn't care about any of them.

the first build does not have to be real-time. a correct engine that renders the right audio, plus one client that can drive it, is already a working thing. the web client can be the laggy channel and a native client can be tight, and neither forces a redesign of the other. a channel with a ton of latency just needs more love later. in oz's words: "i just want to get the thing working. if we can get the thing working the way it's supposed to and there's one channel that happens to have a ton of latency, if the other ones are fine then that's cool, we still have a working thing."

note: native local audio is usually fine if coded right. web is where the extra work lives — anything web-focused has to do a lot of extra work to deal with latency. that work is deferred, not denied.

## open questions

decided in the 2026-11-30 session: events vs curves (interpretation layer), grain (the conversation; batch + subscribe as the mechanism), multi-client sync (all modes, anarchy flagship), where the engine runs (just a server), the clock (layered), validation (parameterized). still open:

1. **the minimum instruction set / api surface.** first draft exists (see above). the remaining test: what does a daw have to do that this list can't? (this is the same question as the model-native primitives work: what is the smallest set that composes into everything?)
2. **the schema language.** a schema has to say layout, controls, and bindings to engine primitives. it is a small dsl for interfaces, and it has to be expressive enough that scaffolded interfaces aren't second-class next to hand-built ones. it must also express routing rules (conditions, capacity thresholds, fallbacks) — see the declarative/routing resolution in the session notes. the meta-question: what can a schema express? types, constraints, roles, groupings, defaults?
3. **dsp execution model.** first cut: lua (control) → engine api → faust (dsp) → wasm (sandboxed, portable). open: how a faust program declares parameters so the engine can expose them as signals and the schema can render controls — and whether faust's own ui primitives are the instrument's schema (one source of truth) or a separate schema duplicates them (two that can drift). what is the safety story when arbitrary dsp runs inside the engine — a bad instrument must not take the session down. and how does the engine know which signals are audio-rate for scheduling, when rate isn't an intrinsic property of a signal?
4. **project format.** the serializable form of a song. (trackist already proved the pattern: the .xrns data is the machine, the web tracker is one face.) container shape decided (text manifest + audio blobs; content-addressed audio; instruments serialize as references when schema-defined, embedded faust source when bespoke). still open: **snapshot, log, or both?** and log growth vs rewind depth — if the log is compacted, you can't rewind past the truncation.
5. **input.** nothing in this spec says how sound gets into the engine: audio input, midi input, monitoring path, arming. the engine renders; the input story is unwritten.
6. **audio delivery.** how does rendered audio get back to a client? the mechanism (stream, webrtc, worklets) is unnamed — for a web-first engine, this is the hard problem.
7. **auth and api versioning.** the engine is a server; anarchy mode plus no auth means anyone on the network can destroy a song. federation makes this load-bearing. clients depend on the api surface, but there's no versioning story for it.
8. **tempo and time signature as signals.** can tempo change mid-song? if tempo is a signal, beats-to-samples conversion is time-dependent. same for time signature changes.
9. **batch atomicity.** if one op in a batch fails validation, does the whole batch roll back or do the good ops apply?
10. **anarchy mode's floor.** what can't be destroyed — the transport, the schema, the master bus? who can rewind, and can anyone rewind anyone else's work? rewind granularity: batch-level or op-level?
11. **programmatic schema sandbox.** what can a lua schema program do? same question as dsp safety, applied to schemas.

## non-goals for v0.1

- no prototype. this document is the work.
- no ui built yet. skins come after the engine's shape is settled.
- no real-time requirement for v1.
- not a device clone, not an fl/ableton skin pack. those are clients, not the project.

## relation to other work

- **model-native primitives (language / primitives / repl):** same instinct, different domain — a small set of composable primitives from which everything else is built. oz wants to keep working on those three tracks too; this spec is a separate track, not a replacement.
- **trackist:** already proved the split in miniature — the .xrns data is the machine, the web tracker is one face.
- **queue / federation:** same shape — services with apis, nodes that advertise capacity and talk to each other. the daw engine is a node that happens to make sound.
- **remote access (zellij over web, phone driving the laptop):** same dream — one machine doing the work, driven from anywhere.

## inspiration

[device daw](https://devicedaw.github.io/) — free and open source (agpl), native rust, pre-alpha v0.5. full daw: piano roll, takes and comping, 44 built-in instruments and effects, vst3/clap/au, stem export, ableton live set export. the pitch is ableton without the rent. the gap: it is a desktop workstation with one ui, not an engine with an api. this project takes the "free forever, no subscription" stance and applies it to the engine layer instead of the app layer.

## session notes — 2026-11-30, late night (chewing on the minimum instruction set)

- **structure shrinks into signals — decided.** tracks, mixer channels, instruments, effects, notes, automation are all signals with different jobs. a mixer channel is a group of signals routed to one bus. an instrument is a signal source with parameters (parameters are control signals). an effect is a signal processor — audio in, audio out, control riding on top. (the "track is a grouping plus a start signal" wording from this bullet was corrected by the refined track definition below — a track needs no start signal; the start comes from transport.)
- **instrument vs effect is a role, not a type — decided.** structurally identical nodes. the difference is how control relates: an instrument is *driven* — a control surface applied directly to it is its primary input, what makes it produce. an effect is *modulated* — automation is downstream, shaping how it processes the audio passing through. clean form: an instrument's output is a function of its drive input (no drive, no output); an effect's output is a function of its audio input (no automation, still processes at defaults). inputs have roles: drive / modulate / audio. a node is an instrument when its drive input is what's playing it.
- **a signal is just a signal — decided.** rate (audio vs control), roles, and groupings are not intrinsic properties of a signal — they are sugar layered on top. the core is raw signals; on top of that, progressively more abstract groupings with more and more constraints, constraining how signals can be interpreted and what roles they can fall into. consequences: events vs curves becomes an interpretation (a constraint layer), not a property of the signal; the core stays tiny and untyped; validation and performance hints live in the layers, not the core. lineage: eurorack proved it — audio and cv are both voltages; rate and meaning come from what you plug into, not from the signal itself.
- **track, refined — decided.** a track is a group of patterns with timing offsets (fl studio's pattern sequencer is the model; trackist's patterns are the same shape). each pattern is a discrete chunk of signals with its own demarcation — a signal that marks "this chunk is its own thing versus another thing." a track does NOT need a start signal to be a track — the start comes from transport, from pressing play. (corrects the earlier "grouping plus a start signal" wording.)
- **an opinionated variant, on top of the agnostic core — noted.** the abstract engine is cool, but it needs a variant that makes the decisions ahead of time and doesn't take a schema: the core plus the basic fundamentals implemented as the standard language most DAW users already know, exposed as the default. this is the same engine with the built-in "standard DAW" schema pre-loaded — not a separate product. it also gives the schema language its first real test case: if the schema language can't express the standard DAW, it isn't expressive enough.
- **the engine meets the user halfway — the governing principle.** it can be opinionated or hands-off; it depends what you put into it. inverted from the usual saying: put in very little and you get a lot out, because the engine has to make a lot more decisions; put in a lot and you get very little out, because you leave no space for it to give back. the opinionated variant and the agnostic core are two ends of one slider, not two products: no schema = the engine decides everything; full custom schema = the engine does exactly that; everything in between is a partial schema. this may also be the grain framing: the grain is whatever the user puts in per interaction (coarse or fine), and the engine meets the message at whatever level it arrives.
- **two kinds of schema — decided.** the default / basic / normal schema is declarative. alongside it, a programmatic schema: embed a programming language (hyprland + lua is the model) or devise one. the unification: the whole thing is an abstract machine anyway, so a declarative schema is just a list of instructions for that machine, or a list of register values — declarative and programmatic are two front-ends for the same machine. the programmatic schema can set up relations within the machine and create very complex schemas, and thus very complex user interfaces and elegant things. this is where the language track (from the model-native primitives work) lands: a language for programming the abstract machine. open: embed an existing language (lua?) or devise one; sandbox story for programmatic schemas (same question as dsp).
- **programmatic schema language: lua by default, any language by interface — decided.** everyone embeds lua when they need something like this; lua is the first approach because it's made to be embedded. but the engine exposes an interface, and any language can drive it as long as it can wire up to the api as it presents itself and speak the machine's language. lua is the bundled default, not a privileged one — same pattern as everything else tonight. long-term: build their own language (the language track, now with a destination). the language-agnostic interface itself is a spec item: the api needs a stable shape any language can target (in-process embedding for lua; the client protocol for anything else).
- **dsp execution model — first cut.** split the question: control path vs audio path. lua drives the dsp engine but doesn't do dsp — lua is the control language (orchestration: connect this, set that parameter, modulate this), and the dsp engine exposes an interface lua talks to. the dsp itself is a dsl: **faust** is the candidate — a functional language for writing signal processors, block-diagram algebra, compiles to c++ / rust / wasm. layering: lua (control) → engine api (the interface the dsp engine exposes) → faust (the dsp implementation). faust compiling to wasm means a faust node can run sandboxed and portably — faust + wasm is one coherent answer. open: how a faust program declares parameters so the engine can expose them as signals and the schema can render controls (faust already has ui primitives — hslider/vslider/button — which are basically a ui schema embedded in the dsp code).
- **where it runs: neither — it's just a server — decided.** the engine doesn't care if it's local or remote; location is deployment, not architecture. there can be optimized variants for each, but at the end of the day it's a service that receives input following a given protocol and produces output according to some protocol. the deeper point: the engine can simultaneously serve its own clients AND act as a client of another more specialized or customized server. engines chain and compose — hand off heavy dsp to a specialized server, pull from a sample server, sit behind another engine. this is the federation shape applied to audio: nodes that serve and consume. open: what happens when a downstream server is slow or down (timeout, fallback, degraded mode — the queue's stalled form, applied here); and the routing decision — when does the engine do the work itself vs hand it downstream (capacity, per the federation design).
- **routing: the schema's contract decides — decided.** when the engine does the work itself vs hands it downstream is up to the contract enforced in the schema it is fulfilling. routing is declarative policy in the schema — the schema says what the engine promises, including when to delegate. implications: the schema language must express routing rules (conditions, capacity thresholds, fallbacks); the engine needs a notion of its own load and downstream load to route well (federation capacity); and the schema has to say what happens when its routing rule can't be satisfied (no downstream available — degraded mode, or fall back to local).
- **sync: all of the above, as modes — decided, with anarchy mode as the flagship.** single-writer, last-writer-wins, crdt, engine-authority — all available as sync modes, not one true way. oz's personal pick is anarchy mode: whoever makes the change gets to make it; if it fucks everything up that's part of the process. getting a machine into a broken state and repairing it collaboratively is educational and creative — the journey matters, not just the destination. the boundary: destruction is allowed within a parameter of fucked-upness — let them take it apart to the maximum degree, to a state it probably shouldn't ever get, as long as the thing is still standing after. the safety net isn't prevention, it's reversibility: the engine must keep a facility to rewind/revert any state. encourage breaking, experimenting, bad choices — that encourages creative usage. mechanism: the transaction log is the history; every transaction recorded, any state rewindable. the sync mode itself is a schema choice — part of the contract.
- **project format: instruments and effects serialize too — noted.** their control data and automation are signals, so they serialize as signals like everything else. their definitions depend on where they live: if the instrument/effect is part of the schema the project uses, store a reference (name + version, pinned so old projects keep sounding the same); if it's bespoke / outside the schema, embed the definition in the project — the faust source (text, recompilable, the truth) rather than the compiled wasm. rule: the project stores references for anything defined in the schema, definitions for anything defined outside it. consequence: a project with only references is small but depends on the schema being available; a project with embedded definitions is self-contained.
- **the clock is layered — decided.** from renoise/trackers (bpm + lines-per-beat + ticks-per-line): time is layered, not flat — musical time (bars/beats), grid time (lines/steps), micro time (ticks/samples). speed and resolution are independent (tempo is a rate, resolution is a quantum); the quantum is explicit and configurable, a user choice not an engine constant; different signals live at different resolutions. groupings all the way down (patterns → lines → ticks). the engine's clock keeps all three layers with conversion between them; the api speaks musical time by default. the clock subscription carries the playhead position in all layers at once, and each client reads the layer it needs (tracker skin: line/tick; piano-roll skin: beat/sample).
- **instruction set: one kind-parameterized create + auto-generated conveniences; connect is agnostic — decided.** `create` is one op, kind-parameterized; convenience methods (create_track, create_signal, ...) are constructed automatically as syntactic sugar — the schema defines kinds, the engine generates the conveniences. `connect` is agnostic at the core; schema-specific connection types are optional conveniences the user/schema defines (e.g. connect control → parameter, connect parameter → live value). scoped connections are sugar; under the surface connect doesn't see types — type enforcement happens downstream, in the validation layer. consequence: the api surface is derived from the schema, not hand-written.
- **validation is parameterized, not absent — decided.** the core only sees signals, but it can validate against a schema / type system provided to it — yours, or one of its own. the core is agnostic to the language you speak; you teach it the language by providing a specification, or using one it provides. built-in schemas act as guardrails for beginners (the core enforces the standard boundaries for them); advanced users bring their own schema or none. consequence: one schema does two jobs — it validates signals AND scaffolds the interface. the schema is the contract between intent, validation, and rendering. this creates a meta-question: the schema language itself — what can a schema express? types, constraints, roles, groupings, defaults?
- **the declarative/routing tension — resolved (tacitus's proposal, 2026-12-01, needs oz's confirmation).** the stress test found a contradiction: routing rules need conditions and fallbacks, but the standard daw schema is declarative, and "a list of register values" can't express conditions. resolution: the declarative language gains conditional rules — a routing rule is itself an instruction ("if load > x, delegate to y, else local"), and declarative systems routinely express conditional policy (css media queries, load-balancer configs). declarative stays declarative (it describes what, not how) while expressing policy. so routing lives in both schema kinds: declarative expresses it as rules, programmatic as code. the standard-daw test holds: the declarative schema can express the standard daw, routing included. if oz disagrees, the alternative is routing lives only in programmatic schemas — and then the declarative standard daw fails its own test.

## stress test — 2026-12-01

oz asked tacitus to stress-test the spec as written. findings: the session notes had outrun the body in three places (events vs curves, the open questions list, the "what the engine owns" ontology); the instruction set draft lived only in chat; the declarative/routing tension (above); input and audio delivery entirely missing; anarchy mode's floor undefined; snapshot-vs-log fork open; tempo-as-signal, auth/versioning, batch atomicity, programmatic-schema sandbox, faust-ui-vs-schema, performance scheduling all unexamined. fixes applied same night: body rewritten to match the notes, instruction set written in, open questions updated with the new gaps, declarative/routing tension resolved as proposed above (needs oz's confirmation).
