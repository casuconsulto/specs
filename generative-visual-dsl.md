# generative visual dsl — spec v0.1

provenance: `spec-provenance/generative-visual-dsl-provenance.md`.

status: draft for oz review, 2026-12-21. discussion graduated to spec on oz's "go".
no repo, no implementation authorized by this document alone.

provenance key, used in every section:

- **[ratified]** — oz decided or confirmed this.
- **[tentative]** — oz floated it, not locked.
- **[proposed]** — tacitus proposal, unratified. defaults chosen so the thing is
  buildable; each is overridable without restructuring the rest.
- **[open]** — undecided, with a recommended default in §14.

## 0. tl;dr

a live-coding environment for generative visual art. traditional programming
ergonomics: functions, names, composition. **[ratified]**

the shape oz settled on after the tasting-menu probes (2026-12-20): **combination
of both.** individual layers and nodes are defined as functions; whole-program
syntax composes them, referring to a layer by name, by function reference, as an
anonymous function inline, or through builder syntax. **[ratified]**

stacking is definitely in it — the Photoshop layer model oz already thinks in.
field and objects are layer kinds inside the stack, not rival centers.
**[ratified: stacking; proposed, oz leaning: field/objects as kinds]**

every state produces a visual. a broken definition renders a deterministic
checksum-seeded reactive pattern in its place; only a valid program that draws
nothing may be blank. **[ratified]**

live mode is prototyping; its export is recording a take (pixels + performance
log). composition is live mode run against a presupplied input stream; its export
is rendering that pairing to image/movie. **[ratified]**

the environment teaches the graphics model instead of assuming it: probe
readouts, neighbor sampling, previous-pass inspection are first-class surface,
because oz has no graphics-programming intuition yet and said so. **[ratified]**

## 1. principles

1. **every state produces a visual.** **[ratified]** there is no blank error
   screen, no frozen last-good frame pretending nothing happened, no modal.
   the only permitted blank is a valid program that draws nothing.
2. **layers are functions; programs compose functions.** **[ratified]** the
   stack is not a rival to code and code is not a rival to the stack. a layer
   definition is a function; the composition is a program that references
   functions four ways (§5.4).
3. **contract is structured, body is text.** **[ratified for the manifest;
   proposed as the general rule]** anything that must always be valid — input
   manifest, output spec, knob declarations — is edited through structured
   controls that cannot produce an invalid state. program bodies are text and
   may be broken; broken is a visual state, not a failure of the environment.
4. **live and composition are the same program.** **[ratified]** composition
   differs only in where the input stream comes from. anything that works live
   re-renders in composition; anything exportable was performable.
5. **errors are material, not interruptions.** **[ratified in spirit]** an error
   has a look, seeded by the broken text itself, reactive to time and input.
   fixing the error visibly removes its visual. different error classes may
   look different and compound. **[tentative]**
6. **the environment teaches the model.** **[ratified]** pixel identity, state
   between passes, and neighbors are inspectable at all times (§11), not
   documented-and-hoped.
7. **never color alone.** **[ratified, standing oz rule]** error state, layer
   kind, selection, and status always carry shape, label, or pattern alongside
   color. protanomaly-safe palettes are selectable.
8. **determinism is a feature, not a constraint.** **[proposed]** a frame is a
   function of (program, time, input, seed). this is what makes takes
   re-renderable, exports exact, and checksum visuals stable (§3).

## 2. vocabulary

- **definition** — a named function in the program: a layer, a node, or a plain
  helper. the unit of compilation and of breakage. **[proposed]**
- **layer** — a definition whose output is an image, plus compositing
  properties (blend, opacity, mask, visibility). **[proposed]**
- **node** — a definition with typed ports that transforms values: scalar,
  field, image, objects, signal. layers are the image-output special case.
  **[proposed]**
- **composition** — the whole-program expression that arranges definitions
  into a stack and returns the final image. **[ratified as concept]**
- **stack** — the ordered list of layers the composition produces for a frame,
  whether written literally or computed. **[proposed]**
- **input stream** — timestamped channels (audio bands, pointer, keys, midi,
  clock…) declared in the manifest. live, it comes from devices; in
  composition, from a recording or a paired file. **[ratified]**
- **performance log** — the recorded take: input events, parameter tweaks, and
  code edits, all timestamped in stream time. **[ratified]**
- **checksum visual** — the deterministic reactive pattern an error state
  renders, seeded by a hash of the broken text. **[ratified]**

## 3. core model and determinism

**[proposed, unratified]** the whole system reduces to one function:

```
scene(program, t, input, seed) -> frame
```

- `t` is stream time in seconds, supplied by the environment, never read from
  a wall clock by user code.
- `input` is the manifest-declared channel values at time `t` (§7).
- `seed` is a project-level integer; all randomness derives from it.
- user code may not peek outside the stream: no wall clock, no unseeded
  random, no direct device reads. pointer position arrives as an input
  channel like everything else. this discipline is what makes live ≡
  composition-with-presupplied-stream true instead of aspirational.
- state between frames exists only as explicit feedback: a layer may sample
  its own previous output (or another layer's) through `previous(...)` (§12).
  there is no hidden mutable state in definitions. **[proposed]**
- consequence: scrubbing a composition with feedback means rendering from the
  start or from checkpoints; the exporter does this transparently. a static
  export at time `t` of a feedback piece is defined as the frame reached by
  rendering from `t=0` (or the nearest checkpoint) to `t`. **[proposed]**
- code edits during a live take land on frame boundaries and are recorded in
  the performance log with stream-time timestamps, so a take replays its own
  editing. **[proposed; recording edits at all is ratified]**

## 4. types

**[proposed]** a small closed type set. every value a definition produces or
consumes is one of these; ports are typed and mismatches are a named error
class (§8), not a crash.

| type | meaning | notes |
|---|---|---|
| `scalar` | one number | unclamped; clamping is explicit |
| `vec2` / `vec3` / `vec4` | small tuples | positions, colors; swizzles `.x .y .rgb` |
| `color` | vec4 with color semantics | rgba, unclamped until composite |
| `field<T>` | function of position (and ctx) returning `T` | `field<scalar>` is a mask/gain; `field<color>` shades |
| `image` | a rendered raster at canvas resolution | the layer output type |
| `objects` | a list of placed things (shape, transform, style) | identity and count first; rasterized by the compositor |
| `signal` | a function of time/input returning scalar | audio bands, lfo, envelope; sampled per frame |
| `layer` | image + blend/opacity/mask/visibility | §6 |
| `node<in..., out>` | typed-port function | §6 |
| `range` | `lo..hi` literal | for range mapping, §5.5 |
| `bool`, `string` | as usual | string mainly for text layers |

layer kinds **[proposed, oz leaning]**, distinguished by what the body thinks in:

- **field layer** — body is `fn(ctx, uv) -> color`; the system asks "at this
  position, this time, this input — what color?" a body is a predicate over
  coordinates: a circle is the set of points where `distance(p, center) < r`.
- **objects layer** — body returns `objects`; things with identity, count,
  orbit, text. rasterized in list order.
- **source layer** — image, video frame, camera, generated noise; no body or a
  trivial one.
- **adjustment layer** — body transforms the composite-so-far (or a named
  layer): displace, scanlines, grade. receives the image below as input.
- **group layer** — a sub-stack; may be written literally or emitted by a
  generator function (§5.6).

## 5. syntax sketch

traditional ergonomics: named functions, `let`, expressions, lambdas, pipes.
exact grammar is **[open]** (§14); the shapes below are the commitment, the
punctuation is negotiable.

### 5.1 definitions

```
layer halftone(ctx) {
  field |uv| {
    let d = distance(uv, ctx.pointer)
    let dots = grid(uv * 48.0)
    let r = 0.32 + 0.25 * ctx.bass - 0.18 * d
    return ink where dots < r else paper
  }
}

layer orbiters(ctx) {
  objects {
    for i in 0..170 {
      let a = i * golden + ctx.t * 0.4
      circle(center: polar(0.36, a), radius: 0.008 + 0.01 * ctx.treble)
    }
  }
}

node wobble(amount: signal) -> field<scalar> {
  |uv| sin(uv.y * 40.0 + ctx.t * 3.0) * amount(ctx)
}
```

- `layer name(ctx) { ... }` and `node name(ports) -> type { ... }` declare
  definitions. plain `fn` helpers are allowed and are definitions too.
  **[proposed]**
- the body kind keyword (`field`, `objects`, `adjust`, `source`) says how the
  body thinks; it can be inferred from the return type when unambiguous.
  **[proposed]**

### 5.2 ctx

every definition receives `ctx` (§6.2 for contents): time, declared inputs,
seed-derived random, canvas geometry, previous-pass sampling. nothing else is
ambient. **[proposed]**

### 5.3 composition

```
scene {
  stack {
    halftone
    orbiters.blend(screen).opacity(0.85)
    text("ozmos").blend(overlay)
    scanlines
  }
}
```

### 5.4 the four reference forms **[ratified]**

oz's verdict, verbatim in substance: define individual layers and nodes as
functions, then use whole-program syntax, referring to layers **by name, by
funcref, as an anonymous function, or via builder syntax**. all four are
first-class and interchangeable in any stack position:

```
scene {
  stack {
    halftone                                  // by name
    ref(orbiters).blend(screen)               // by funcref: value, passable, storable
    layer(ctx) { field |uv| vignette(uv) }    // anonymous, inline
    builder("grain")                          // builder syntax, §5.5
      .kind(field)
      .body(|uv| noise(uv * 300.0 + ctx.t) * 0.08)
      .blend(overlay)
      .opacity(0.5)
  }
}
```

- by-name is the common case; it resolves to the definition.
- funcref (`ref(name)` or bare `&name`, **[open]** punctuation) makes a layer
  a value: it can be stored in a list, chosen conditionally, passed to a node,
  mapped over. this is what lets composition be a real program.
- anonymous definitions are definitions without a name; they compile, break,
  and checksum exactly like named ones, seeded by their own text.
- builder syntax constructs the same layer value through chained calls; it is
  sugar over the definition, not a separate system. the stack ui writes back
  in builder form when it cannot write back literally (§10). **[proposed]**

### 5.5 builder syntax and range mapping

**[proposed]** builder chains configure; they never hide behavior that the
definition form cannot express.

```
builder("pulse-ring")
  .kind(field)
  .param(radius, range: 0.0..0.5, default: 0.2)   // becomes a knob, §6.3
  .body(|uv| ring(uv, center: ctx.pointer, radius: radius * (1.0 + ctx.bass)))
  .blend(add)
  .mask(|uv| smoothstep(0.9, 0.4, distance(uv, center)))
```

range mapping is a first-class operation because half of reactive visuals is
"this signal, but in that range":

```
let glow = map(ctx.bass, 0.0..1.0, 0.15..0.9)        // from-range -> to-range
let glow = ctx.bass.remap(0.0..1.0, 0.15..0.9)       // same, method form
let glow = ctx.bass.clamp(0.0..1.0).curve(ease_out)   // clamp, then shape
```

- `range` literals are `lo..hi`, inclusive, either order (reversed inverts).
- `map` does not clamp unless asked; overshoot is expressive and visible.
  **[proposed]**

### 5.6 computed stacks

because funcrefs are values, the stack can be computed:

```
scene {
  stack {
    halftone
    for i in 0..8 {
      ref(orbiters).rotate(i * tau / 8).opacity(0.9 - i * 0.1)
    }
    if ctx.bass > 0.8 { flash } else { calm }
  }
}
```

a computed stack is still a stack: the ui shows it grouped under its
generating expression (§10). **[proposed]**

### 5.7 worked example, all forms at once

```
manifest { bass: signal, treble: signal, pointer: vec2, pulse: event }

layer halftone(ctx) {
  field |uv| {
    let d = distance(uv, ctx.pointer)
    let r = map(ctx.bass, 0.0..1.0, 0.2..0.55) - 0.25 * d
    return ink where grid(uv * 48.0) < r else paper
  }
}

node bend(amount: scalar) -> adjust {
  |img, uv| sample(img, uv + vec2(sin(uv.y * 30.0 + ctx.t) * amount, 0.0))
}

scene {
  stack {
    halftone
    ref(orbiters).blend(screen).opacity(map(ctx.treble, 0.0..1.0, 0.4..1.0))
    layer(ctx) { adjust bend(0.01 + 0.03 * ctx.bass) }
    builder("title").kind(objects)
      .body(text("ozmos", at: vec2(0.5, 0.82), size: 0.09))
      .blend(overlay)
    scanlines.opacity(0.35)
  }
}
```


## 6. layers, nodes, ctx, knobs

### 6.1 layer as value **[proposed]**

a layer is an image-producing function plus compositing properties:

```
layer value = {
  body: fn(ctx) -> image,
  blend: normal | screen | overlay | add | multiply | difference | ...,
  opacity: scalar | signal | field<scalar>,
  mask: field<scalar> | none,
  visible: bool,
  name: string (definition name, builder name, or "anon @line")
}
```

blend/opacity/mask may be driven by signals or expressions, evaluated per
frame: `.opacity(map(ctx.bass, ...))` is ordinary. properties are structured
data even when the body is text, so the stack ui can always edit them (§10).

### 6.2 ctx contents **[proposed]**

| field | type | meaning |
|---|---|---|
| `ctx.t` | scalar | stream time, seconds |
| `ctx.frame` | int | frame index within the stream |
| `ctx.dt` | scalar | seconds since previous frame in stream time |
| `ctx.resolution` | vec2 | canvas size in pixels |
| `ctx.aspect` | scalar | width / height |
| `ctx.<channel>` | per manifest | declared input values at `t` |
| `ctx.rand(...)` | fn | seeded random; same seed + same call site = same value |
| `ctx.noise(...)` | fn | seeded value/gradient noise |
| `ctx.previous(layer?)` | image | previous frame's output of self or a named layer |
| `ctx.sample(image, uv)` | color | sample an image at a position (neighbors, §12) |
| `ctx.below` | image | composite-so-far, adjustment layers only |

uv convention: `(0,0)` bottom-left, `(1,1)` top-right, aspect-corrected
helpers provided (`uv_centered`, `p` in units of min-dimension). **[open]**
exact convention, §14; whatever it is, the inspector shows it live (§11).

### 6.3 knobs / parameters **[proposed]**

a definition may declare parameters with ranges; declarations are structured
(§1.3) and generate editor sliders, performance-log tweak events, and
autocomplete/docs from the one declaration:

```
layer halftone(ctx, density: scalar = 48.0 in 8.0..128.0) { ... }
```

knob values are part of the input stream for determinism: a tweak is an event
at time `t`, replayed exactly. **[ratified that tweaks are logged; proposed
that they are stream events rather than side state]**

## 7. input manifest

**[ratified]** a project declares the input types it intends to take. entries
are defined through a menu of structured input types, never a free text field,
so the manifest is always in a valid format. zero entries is valid. the error
visual samples from the declared types (§8).

**[proposed]** canonical serialized form, stored in the project file alongside
the program text; the visual editor is a view over this data, and manifest
edits during a take are performance-log events:

```json
{
  "manifest": [
    {"name": "bass",    "type": "signal", "source": "audio.band.low",
     "required": false, "default": 0.0},
    {"name": "pointer", "type": "vec2",   "source": "pointer.canvas",
     "required": false, "default": [0.5, 0.5]},
    {"name": "pulse",   "type": "event",  "source": "audio.onset",
     "required": false}
  ]
}
```

input types in the menu **[proposed]**: `signal` (scalar over time), `vec2`
(pointer, stick), `event` (discrete triggers), `image` (camera, file,
previous take), `midi` (note/cc stream), `keys` (held set), `text` (typed
line). each type has a sampler shape for the error visual (§8.3) and a
composition-time default.

**[proposed]** the manifest does quadruple duty:

1. live: device/permission setup — only declared inputs are requested.
2. recording: channel selection — only declared channels enter the log.
3. composition: input contract — a paired stream is checked against the
   manifest; `required` channels must be present, optional ones fall back to
   their declared default.
4. error state: the sampler menu the checksum visual draws from.

**[proposed]** valid user code must declare `pointer` to read it. the error
visual is exempt: all error states are mouse-reactive by default regardless of
manifest **[ratified]**. the asymmetry is deliberate — the error visual is the
environment talking, not the program. in composition, a stream without a
pointer channel gives the error visual (and only it) a deterministic
checksum-seeded virtual pointer, a "ghost hand," so exported error states
still move and still reproduce exactly. **[proposed]**

## 8. error model

### 8.1 the principle **[ratified]**

every state produces a visual. an error state renders a deterministic pattern
seeded by the checksum of the broken text — "the energy of a checksum":
random, unpredictable, unstructured. same broken text, same picture; any edit
avalanches it. the pattern is reactive to time and input, not a frozen
portrait, and mouse-reactive by default. the only blank allowed is a valid
program that draws nothing.

### 8.2 locality **[proposed]**

compilation is per-definition. a broken definition becomes a checksum layer
in place: same stack position, blend, opacity, and mask, while every other
layer keeps rendering. only a broken composition (the `scene` expression
itself) checksums the whole canvas, because then there is no stack to be
local in. a broken helper poisons the definitions that call it, and only
those; the diagnostic names the chain.

### 8.3 checksum seeding and sampling **[proposed mechanics, ratified feel]**

- seed = hash(definition text + manifest + error class). editing the manifest
  re-seeds, because the contract changed.
- the visual samples declared inputs by type: `signal` → wandering modulation
  of density/phase; `vec2` → a drifting point the pattern organizes around;
  `event` → sparse triggers that reshuffle a region; `image` → tiles of the
  image shuffled by the checksum. plus ambient time and pointer always.
- intensity is capped (anti-strobe): bounded luminance slew rate while typing
  through errors. the cap is a safety property, not a style knob.
  **[proposed]**
- error state is marked by shape and text, never color alone: dashed outline,
  ✕ badge, short checksum, plain-language diagnostic in the editor.
  **[proposed marking; ratified never-color-alone]**

### 8.4 error classes and compounding **[tentative: oz floated classes +
compounding; proposed: the specific looks]**

| class | example | visual treatment |
|---|---|---|
| syntax | unbalanced brace, bad token | glyph shards: fragments of the broken text scattered by checksum |
| unknown name | typo'd layer or channel | mismatched connector shapes reaching for a port that isn't there |
| type mismatch | image where scalar expected | two shapes that visibly don't fit, grinding |
| runtime | divide by zero, index out of range | partial render up to the failure, checksum eruption at the fault |
| missing input | required channel absent in composition | ghost channel outline, labeled, empty |
| resource | timeout, runaway loop, memory | frozen tiles; the layer stops advancing, badge says why |

multiple errors compound as layers: each error contributes its visual at its
own stack position (or, within one definition, blended order-independently),
seeded by checksum of code + that error. fixing one error visibly removes
exactly its layer. the diagnostic list and the visual stack stay in
one-to-one correspondence — what you see broken is what is broken.

### 8.5 what errors never do **[proposed]**

- never blank the canvas, never freeze the whole frame for a local fault,
  never show a modal, never lose the last valid text (undo always reaches it),
  never strobe. a definition that exceeds its frame budget degrades to the
  resource-class visual for that frame and recovers next frame if it can.

## 9. live, composition, export, performance log

### 9.1 modes **[ratified]**

- **live**: prototyping and performing. input from devices, code editable,
  knobs live. export from live = **recording a take**.
- **composition**: live mode run against a presupplied input stream — a
  recorded take's log, or a specific input (audio file, video, midi file)
  paired with the program. export from composition = **rendering that
  pairing** to image or movie.
- there is no third mode. editing during composition playback is allowed and
  simply starts a new take from that point. **[proposed]**

### 9.2 recording **[ratified contents, proposed format]**

a take captures both pixels (a reference render, for proof and quick sharing)
and the performance log (for clean re-render). log sketch, json lines, stream
time throughout:

```json
{"kind":"take","version":1,"seed":343,"manifest":[...],"program":"<initial text>","fps":60}
{"t":0.000,"kind":"input","channel":"bass","value":0.42}
{"t":0.016,"kind":"input","channel":"pointer","value":[0.31,0.77]}
{"t":1.240,"kind":"knob","target":"halftone.density","value":64.0}
{"t":2.500,"kind":"edit","definition":"halftone","text":"<new definition text>"}
{"t":3.100,"kind":"manifest","manifest":[...]}
{"t":9.900,"kind":"end"}
```

- input channels are recorded at frame rate for continuous types, as events
  for `event`/`midi`/`keys`. **[proposed]**
- the log is editable **[proposed]**: trim head/tail, swap an input channel
  for another recording, delete a knob tweak, replay the code edits against a
  different stream. editing a log produces a new composition, never mutates
  the take.
- re-render guarantee: same program + same log + same seed = same frames,
  bit-exact at the same resolution. resolution may differ; field/objects
  layers re-render at the new size rather than upscaling. **[proposed]**

### 9.3 export **[ratified kinds, proposed mechanics]**

- still image: png at chosen resolution and stream time `t` (feedback pieces
  render from start/checkpoint, §3).
- movie: mp4/webm at chosen fps/resolution over a time range of a
  composition. audio, if the paired input has any, muxes through.
- a take's reference pixels export directly without re-render, labeled as a
  recording rather than a render. **[proposed]**
- embed identity (title, description, og image) is declared in project
  metadata at creation, per standing project rules; exports carry it.
  **[proposed, from oz's standing convention]**

## 10. stack ui and sync rules

**[proposed throughout; the stack being editable visually is implied by
ratified stacking + structured contract]**

the stack ui is a view over the composition, not a second source of truth.
the program text is truth; the ui writes back into it where it honestly can.

- **literal stack** (written as a list of references/builders): fully
  editable in the ui — reorder, toggle, blend, opacity, mask, delete,
  duplicate. every ui action rewrites the corresponding text span; the diff
  is visible in the editor. round-trip is lossless.
- **computed stack** (loops, conditionals, funcref lists): shown grouped
  under its generating expression, layers badged "computed." properties can
  be overridden per generated layer; an override is recorded as a delta
  keyed by (expression, index-path), applied after generation, and shown in
  text as an `.override(...)` the user can read and delete. structure
  (order/count) is edited in code, not by dragging.
- **freeze**: any computed group can be frozen into a literal stack at the
  current frame's values — the escape hatch from program to list, explicit
  and reversible via undo.
- **broken definitions** appear in the stack ui in place, checksum thumbnail,
  ✕ badge, diagnostic on selection. the stack never hides a broken layer.
- **selection is bidirectional**: selecting a layer highlights its definition
  text (or its builder chain / generating expression); placing the cursor in
  a definition highlights its stack entries. anonymous layers select their
  inline span.
- manifest editor, knob sliders, and output spec are structured controls
  (§1.3) sitting beside the text, writing the canonical serialized forms.

## 11. teaching / inspector surface

**[ratified need; proposed contents]** oz: never really done graphics
programming; pixel identity, state between passes, neighbors, and "a color
associated with a pixel" are the confusing parts. the environment answers
those questions with instruments, not docs:

- **probe**: a draggable point on the canvas with live readouts — uv,
  the value of the selected layer there, intermediate values the body opts to
  expose (`probe(name, value)` in code), distance/predicate results for
  field bodies. crossing a shape's edge flips the predicate readout under
  your finger: a body is a predicate over coordinates, felt directly.
- **neighbor view**: sample values at `p + offset` in the four (or eight)
  directions, shown as a small grid around the probe. neighbors are asked
  about by offset; there is no pixel object to hold.
- **pass thumbnails**: every layer's output as a thumbnail strip, updating
  live; selecting one shows it full-canvas. state between passes is the
  previous image, visible.
- **previous-frame view**: toggle showing `previous(layer)` beside current,
  with the feedback sample at the probe read out numerically.
- **identity explainer, in situ**: objects layers list their things (count,
  selected thing highlighted); field layers show "no things — every point
  answers for itself" as a labeled state, not an absence. the two models are
  named where they occur.
- **audio analogy in help text** **[proposed]**: field ≈ waveshaper (every
  sample/point transformed by a function), objects ≈ notes/events, stacking
  ≈ tracks + bus effects, feedback layer ≈ delay line. oz's intuition is
  audio-first; the environment meets it there.
- inspector readouts are part of the deterministic surface: probing never
  changes the render.

## 12. rendering model

**[proposed]**

- each layer renders to its own pass (image at canvas resolution); the
  compositor blends passes in stack order with blend/opacity/mask. pass
  thumbnails (§11) are these images, not re-renders.
- field bodies compile to per-pixel evaluation (shader where available,
  cpu fallback with identical semantics); objects bodies rasterize in list
  order into their pass; adjustment bodies receive `ctx.below` (and may
  sample named layers) and produce a new pass.
- **neighbor sampling**: `ctx.sample(image, uv + offset)` on any completed
  pass — below, named, or previous. sampling the layer currently being
  written is the resource/cycle error class, except through `previous()`.
- **feedback**: `ctx.previous()` returns the layer's own last-frame pass;
  `ctx.previous(name)` another layer's. first frame: transparent black, or a
  declared initial image. feedback is the only cross-frame state (§3).
- references are acyclic within a frame: a layer may sample earlier layers
  and the composite-so-far; forward references are a named error with a
  teaching diagnostic ("sample `previous(x)` if you meant last frame").
- frame budget: each definition has a soft budget; exceeding it yields the
  resource-class checksum visual for that layer that frame (§8.4), never a
  hung environment. budget is generous live, exact in composition export
  (export waits; live degrades). **[proposed]**
- resolution independence: field/objects layers are resolution-independent
  by construction; source layers resample; text re-rasterizes. export at
  4k is a re-render, not an upscale.


## 13. project file

**[proposed]** one canonical file per project, text, diffable:

```
project = {
  metadata: {title, description, og, created, seed},
  manifest: [...],            // §7, structured
  program: "<text>",          // definitions + scene
  knobs: {definition.param: value, ...},
  output: {width, height, fps, duration?}
}
```

takes and compositions are separate files referencing a project by content
hash, so a take always knows exactly which program it performed. **[proposed]**

## 14. open questions, with recommended defaults

each is **[open]**; the default is what slices (§15) build unless oz says
otherwise. none blocks slice 1.

1. **language name.** default: none yet; "the visual dsl" until it earns one.
   naming early freezes metaphors.
2. **funcref punctuation**: `ref(name)` vs `&name` vs bare name-as-value.
   default: `ref(name)` — explicit, greppable, teachable; revisit after use.
3. **uv convention**: origin corner, y direction, aspect handling.
   default: `(0,0)` bottom-left, y up (math/audio-graph intuition), plus
   `p` = aspect-corrected centered coords for shape work. inspector shows
   both, so the convention is always visible, never memorized.
4. **color model**: rgb tuples vs named palette/ink-paper theme values.
   default: rgb vec4 underneath, named theme colors (`ink`, `paper`, accents)
   as built-ins, selectable colorblind-safe palettes. never color alone
   still binds ui, not artwork.
5. **how much general programming**: loops, recursion, data structures in
   bodies. default: bounded pure core — `let`, `if`, bounded `for` over
   ranges/lists, lambdas, map/filter/fold; no unbounded recursion, no io.
   fuel-limited so resource errors are graceful (§8.4).
6. **objects identity across frames**: do things persist/track, or is each
   frame's list fresh? default: fresh list per frame, identity by index +
   seeded random per index; persistent particles are a later explicit
   mechanism (state through feedback-style declaration), not a default.
7. **text layer depth**: shaping, fonts, per-glyph control. default: system
   font stack only (standing space rule), whole-string placement first;
   glyph-level objects later if wanted.
8. **audio analysis ownership**: built-in band/onset extraction vs raw
   spectrum handed to user code. default: built-in `bass/mid/treble/onset`
   channels plus optional raw spectrum channel; analysis parameters are
   manifest-structured, not code.
9. **multi-canvas / projection mapping**: default: non-goal for v0.1 (§16),
   but nothing in the model forbids it later; `ctx.resolution` is per-scene.
10. **collaboration / sharing format**: default: project file + take file are
    the share unit; a rendered movie/image is the public unit. no live
    multi-user editing in v0.1.
11. **where it runs first**: browser space (consistent with probes) vs
    desktop app. default: browser, phone-first layout, system fonts, no
    external assets; the model is host-independent on purpose.
12. **checksum visual authorship**: fixed environment look vs per-project
    style parameters. default: fixed look, seeded variation only — the error
    visual is the environment's voice; projects don't get to brand their
    own breakage. revisit if it chafes.

## 15. implementation slices

smallest first; each slice is usable and probe-able by oz before the next
starts. **[proposed ordering]**

### slice 1 — interpreter + canvas + checksum + literal stack

- parser/interpreter for definitions, field/objects bodies, literal `scene`
  stack, by-name references, `let/if/for`, ranges + `map`.
- canvas renderer, per-layer passes, blend/opacity, pass thumbnails.
- manifest chips (structured menu, zero valid) + simulated input stream
  (tempo/intensity/bands/pointer), no devices yet.
- per-definition compilation; broken definition = checksum layer in place,
  broken scene = whole-canvas checksum; badge + diagnostic; anti-strobe cap.
- probe + neighbor + previous-frame inspector (§11 core).
- stack ui: reorder/toggle/blend/opacity with text write-back.
- success test: oz breaks one layer of three and the other two keep
  rendering; drags the probe across a circle edge and the predicate flips.

### slice 2 — builder / computed / funcref / anon

- anonymous definitions, `ref(...)` values, builder chains, computed stacks
  (loops/conditionals), grouped ui + overrides + freeze.
- knobs from parameter declarations; sliders generated.
- error classes differentiated + compounding (§8.4 full table).
- adjustment + source + group layers; `ctx.below`, named sampling, feedback.
- success test: the §5.7 worked example runs as written; a computed stack
  freezes to literal and back via undo.

### slice 3 — recording / composition / export

- real input devices behind the manifest (mic bands/onset, pointer, keys;
  midi if cheap).
- take recording: reference pixels + performance log (§9.2); log playback in
  composition; log trimming/channel swap.
- export: png still at time `t`; movie render of a composition; ghost-hand
  pointer for pointer-less streams.
- input-contract checking on pairing; missing-input error class live.
- success test: perform a take live, re-render it from the log at a
  different resolution, frames match the reference modulo resolution.

### later, explicitly unscheduled

persistent particles, glyph-level text, projection mapping, multi-canvas,
live collaboration, plugin nodes, per-project error styling.

## 16. non-goals

- not a general-purpose language; no io, no unbounded computation, no
  package ecosystem. **[proposed]**
- not a Photoshop replacement: no destructive raster editing, no brushes,
  no selections-as-workflow. the layer model is borrowed, the job is not.
- not a node-graph editor as primary surface. nodes exist as functions;
  wiring is code. a graph view may come later as a view, never as truth.
  **[proposed]**
- not TouchDesigner with syntax: if a feature only makes sense as a big
  patch, it waits until a small piece asks for it.
- no blank states, no modal errors, no last-good-frame fakery. **[ratified]**
- no external font/asset loading in the environment shell; system stacks
  only. **[ratified standing rule]**

## 17. decision ledger

ratified by oz:

- live-coding generative visual environment; reactive + compositional;
  image/movie export; traditional programming ergonomics.
- live = prototyping, export = recording a take; composition = presupplied
  stream, export = rendering the pairing.
- recording captures pixels + performance log (input, tweaks, code edits).
- every state produces a visual; checksum-seeded reactive error pattern;
  only valid draws-nothing may be blank; mouse-reactive by default.
- structured/visual input manifest from a type menu; zero entries valid;
  error visual samples declared inputs.
- stacking definitely in; Photoshop layer model.
- layers/nodes as functions + whole-program composition; reference by name,
  funcref, anonymous function, or builder syntax. (2026-12-20)
- environment must teach the graphics model; oz has no intuition for it yet.

tentative (oz floated):

- error classes with distinct visuals, compounding.

proposed by tacitus, unratified (defaults chosen, all overridable):

- `scene(program, t, input, seed) -> frame`; no peeking outside the stream.
- layer = image function + blend/opacity/mask; node = typed-port function;
  field/objects/source/adjustment/group as layer kinds.
- per-definition compilation; broken definition checksums in place; only a
  broken composition checksums the whole canvas.
- stack ui as view; literal write-back, computed grouping/overrides/freeze.
- manifest quadruple duty; ghost-hand pointer in composition.
- anti-strobe cap; shape+text error marking; specific error-class looks.
- performance log format; log editability; bit-exact re-render guarantee.
- inspector contents; audio-analogy help; rendering/pass/feedback model.
- project file shape; slice ordering; open-question defaults in §14.
