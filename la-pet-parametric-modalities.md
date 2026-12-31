# la.pet — parametric acts, chains, movement modalities, room mode

provenance: `spec-provenance/la-pet-parametric-modalities-provenance.md`.

status: spec, 2026-12-27. not built. extends
[la-pet.md](la-pet.md); the behavior registry
(`themes/pet-registry.json`, vendored into the module)
and act stack remain the base.

provenance: [provenance/la-pet-parametric-modalities.provenance.md](provenance/la-pet-parametric-modalities.provenance.md)

## shape

- acts are what the pet does; modalities are the physics
  he does them under. modalities compose with any act
  and with each other; no act hardcodes its own edge,
  depth, or gravity behavior.
- autonomy is the identity on every surface. user
  control (possess mode, user insert) is a guest mode,
  never the primary loop.
- the cat's whim is always a weight. an act or chain may
  declare a preference (wrap vs wall, target, strength);
  the preference biases the roll and never zeroes the
  alternatives. forced outcomes exist only in explicit
  preview/dispatch.
- terrarium first: new modalities are proven in room
  mode (own rect, own platforms) before graduating to
  the desktop, where furniture is real windows.

## parametric acts

registry acts gain declared parameters with types,
ranges, and defaults; sampling fills parameters,
preview/dispatch can set them, the behavior editor
exposes them. an act instance is (act, params).

first parametric acts:

- `bat-toy(strength, angle)`: paw bat against the toy.
  strength scales both the impulse into toy physics and
  the windup pose; a barely-touch and a full send do
  not animate the same. angle aims the rally. batting
  is physical contact: the impulse lands when the paw
  actually collides with the toy, never on a timer —
  whiffing is possible and reads as whiffing.
  `cat-knock-toy` is the unparameterized ancestor and
  is subsumed.
- `pounce(target, arc, miss-chance)`: stalk, crouch,
  butt-wiggle, launch. target is cursor, toy, insert,
  or a point. miss chance is load-bearing.
- `hide-peek(edge, peek-fraction)`: behind a window or
  room-platform edge, ears/eyes out.
- `mirror(lag, axis-flip)`: copies cursor movement at
  an offset; flipped axis is comedy, lagged is eerie.
- `chase-tail(radius, speed, catch?)`: circles,
  occasionally wins.
- `bonk(target, strength)`: headbutt, bat's sibling.
- `fall(bounces)`: gravity takes him, lands with
  dignity optional. mostly gravity-mode, usable as a
  performed bit outside it.
- existing acts parameterized in place: `cat-zoomies`
  (speed, path shape straight/zigzag/arc, direction
  changes), `explode` (scatter radius, reassembly
  target, glyph spin), `orbit-loop` (radius,
  revolutions, center self/cursor/toy), `barrel-roll`
  (direction, revolutions, travel distance),
  `echo-ghost`/`split-echo` (delay, count, offset),
  glyph/shape morphs (target character; chained morphs
  spell), follow/chase (kept distance, spring lag —
  temperament as numbers).

## chains

- a chain is a list of steps: (act, params,
  wait-condition). wait-conditions include act-complete,
  toy-at-intercept, cursor-near, timer, landed.
- chains are sampled like acts (weight, cooldown,
  battery affinity) and can also be dispatched.
  cooldowns gate *sampling entry*, never chain steps:
  a chain that bats, intercepts, and bats again is one
  sampled unit — step acts inside it do not check or
  consume their individual cooldowns. the chain's own
  cooldown applies after it completes. same for
  explicit dispatch/preview.
- user wins: grabbing the toy, poking, or dragging the
  pet cancels a chain cleanly at the next step boundary
  (immediately for toy grabs).
- reference chain, self-rally: bat-toy(hard) → predict
  toy trajectory (toy physics is deterministic) → wrap
  to intercept → stalk/wait → bat-toy back. exchange
  count capped; cooldown after.
- other named chains: hunt (stalk → pounce(toy) →
  bat → wrap → intercept), zoomie-lap (zoomies → wrap
  → zoomies), perch-knock (perch → knock toy off →
  dive-swoop → catch), ambush (hide-peek → cursor-near
  → pounce(cursor)), wind-down (knead → loaf →
  sleep-curl → ear-twitch, battery picks entry point),
  morph-spell (glyph morphs spelling a short word).

## visibility budget

behaviors exist to be seen. rarity comes from relative
weight in the pool, not from huge cooldowns stacking
on top of low weight and gated sampling — that
multiplies into invisibility. every act's expected
sightings per hour at defaults is computable and
reported when tuning changes; an act nobody sees in a
normal session is mistuned, not special. cooldowns
prevent immediate repeats, nothing more.

## bat-cursor frequency

- `cat-bat-cursor` happens more often: fatter idle
  weight and a cursor-reactive trigger (cursor near +
  moving gives a bat chance outside the idle pool).
- cursor-reactive batting must not fight the user:
  suppressed while a mouse button is down, during
  passkey ceremony, fullscreen-hide, and overlay-summon
  hide; rate-limited so working near the cat is not a
  slap fight. click pass-through behavior is unchanged.

## wrap / wall modality (topology)

- wrap is a movement modality, not an act: coordinates
  are toroidal on the wrap axis, so any travel crosses
  the edge and re-enters opposite with momentum kept.
  an explicit wrap act also exists as a performed bit,
  invocable away from edges.
- crossing renders split-body: tail still leaving one
  edge while the head enters the other, same height,
  one continuous step. this is a deliberate, scoped
  exception to the no-clipping rule; everywhere else
  the full body stays inside its field. implementation:
  mirror window on the opposite edge drawing the same
  glyphs offset by one work-area width, alive only for
  the crossing (particle-window pattern).
- edges are negotiable: each edge contact resolves as
  wrap, wall-bounce/parkour, wall-run (travel along
  the edge), or wall-cling. the act declares a
  preference (zoomies lean parkour, follow leans wrap);
  whim is always a weight in the roll.
- follow/chase use shortest toroidal path: cursor near
  one edge, cat near the other, he cuts through the
  wall. targets (home, perch, examine, toy) are
  unwrapped to the nearest copy by the movement layer.
- climbing needs a surface: window sides/frames and
  room platforms are climbable; the bare screen edge
  is topology (wrap/parkour/cling), climbable only
  reluctantly when it is the only way up.

## z modality (depth)

- position is (x, y, z); scale is how z renders.
  scale alone reads as growing, so depth couplings are
  part of the modality: screen-speed scales with z
  (same world-speed), y drifts toward a horizon as z
  recedes (soft floor; acts may override), glyph
  density shifts with z (near = larger/sparser glyphs,
  far = finer).
- min/max scale limits: readability floor, screen-
  eating ceiling. hit ellipse and click pass-through
  follow scale.
- moving in z has its own animation sets: approaching
  (+z) and receding (-z) gaits are distinct from
  lateral movement and from each other — body pitch,
  paw reach toward/away, glyph flow direction. scale
  change with a sideways walk cycle reads as growing,
  not approaching; the animation is what sells depth.
  gaits interpolate: movement direction is a vector,
  animation blends between lateral, +z, and -z sets by
  direction weights where the sets allow — diagonal
  approach reads as diagonal, not a hard cut between
  cycles.
- acts compose: zoomies toward viewer, pounce in z,
  bat toy away shrinking into distance, loaf at max
  near scale.
- the toy tracks z too: same depth couplings (scale,
  speed, y-horizon, glyph density), bat impulse has a
  z component, contact batting tests paw and toy in
  the same depth plane (a paw nearer than the toy
  whiffs past it), rally intercept solves in 3d.

## gravity modality

- toggleable mode. ground is the bottom of the work
  area (desktop) or room floor; gravity pulls, landing
  squashes, idle acts happen on the floor.
- ascent only by effort: jump impulse, climbing
  surfaces, pounce arcs as real parabolas. no flying
  in gravity mode.
- perches are platforms: window top edges standable,
  sides climbable. a window moving/closing under him
  drops him. acts reinterpret rather than disable:
  zoomies sprint the floor, bat-toy rally becomes
  juggling, loaf on a window top.
- flipping gravity on mid-air drops him from wherever
  he is. that is a feature.
- gravity off is not zero-g for the toy: it floats,
  but with a tendency to settle downward — soft
  gravity, slow drift to a resting place. the bottom
  is not one plane: resting surfaces exist at different
  depths in z, and the toy can land on outlines —
  window edges and perch surfaces, the same places the
  cat chooses to sit. batted, it travels; left alone,
  it comes to rest somewhere with a surface under it,
  at that surface's depth.

## surface anchoring

perches and resting places are surfaces, and surfaces
move. when the cat perches on something — a window
edge, a message, a content outline — he anchors to
that surface: if it scrolls, shifts, or is dragged, he
rides it, delta for delta. the toy at rest on an
outline anchors the same way. anchoring is to the
surface, not the screen coordinates where the surface
happened to be. if the surface vanishes (message
deleted, window closed, scrolled out of existence),
the anchor breaks and he falls/drops to the next
surface or the floor — gravity rules decide how.
window-level anchoring is the floor of the feature;
content-level (individual messages/elements) rides
whatever surface-tracking the host can honestly
provide, and degrades to window-level where it can't.

## room mode, insert, possess, open world

tiers, in build order:

1. desktop autonomous (exists) + modalities above.
2. room mode: a dedicated window, the cat's own space —
   platforms, shelves, perches, toy, things to knock
   off shelves. autonomous, same acts/modalities.
   terrarium for proving modalities.
3. user insert: an embodied avatar in room mode (and
   later desktop) the user controls to interact —
   bat the toy back, get pounced on, get rubbed
   against — instead of being a disembodied cursor.
4. possess mode: direct control of the cat. optional,
   same physics.
5. open world: explore the computer as a glitch cat,
   windows/folders as terrain. someday tier, named so
   it does not haunt smaller slices.

## web terrarium

the room also lives on the web as a living game: the
web version is the game-oriented one — room, gravity,
z, toy, chains, insert/possess prototyping — and the
easier place to prototype new modalities before they
graduate to desktop. desktop stays the ambient
companion; web is where he has a place and things
happen. registry is shared, so acts/chains/params
authored once run in both; web-only game systems
(score, progression, visitors) stay web-side and never
leak into the desktop pet's autonomy.

## emoji-form

an emoji registry backs a parametric act,
`emoji-form(emoji, mode, fill, hold)`. the registry
is data, not code: codepoint, category, weight, and
exclusions per entry. silhouettes and density targets
are sampled at runtime from the rendered emoji's
alpha — no hand-authored shape per emoji, so the
registry can be large and cheap. an emoji the host
font cannot render is excluded at load, never faked.
the emoji parameter is sampled weighted from the
registry, or pinned through the editor/dispatch
surface like any other parameter.

modes:

- become: the pet morphs into the emoji — the density
  field re-targets from cat to emoji silhouette, holds,
  morphs back. generalizes the existing morph family
  from hardcoded shapes to the whole registry.
- build: the pet stays cat and sheds glyphs that
  assemble into the emoji beside him, hold as a small
  monument, then dissolve. the emoji is his work
  product, not his body.
- mosaic: the emoji silhouette filled one layer deep
  with smaller elements, clipped to the silhouette.
  one layer only, never fractal recursion.

fills, composing with every mode:

- self: smaller copies of the same emoji, full color.
- other: smaller copies of other emoji, full color,
  drawn from a category-matched set (food from food,
  faces from symbols) so the fill reads as related
  rather than noise.
- glyphs: the pet's own glyph palette and density
  language inside the silhouette.

mode and fill are sampled parameters with declared
weights (mosaic heaviest — it is the signature read),
each pinnable. color treatment is per-fill, not a
global choice: emoji fills render full color, glyph
fill renders in palette. hold duration and scale are
numeric parameters. visibility budget rules apply
unchanged: rarity by relative weight, cooldown gates
sampling entry only, expected sightings/hour reported
on tuning changes. reduced motion holds a static
form or skips, per the existing reduced-motion rule.
z, wrap, and gravity modalities compose as with any
act; a built emoji anchors to its surface like a
resting toy.

## slices

1. parametric act schema + bat-toy(strength, angle) +
   bat-cursor frequency (weight + cursor-reactive).
2. chains + self-rally reference chain.
3. wrap/wall modality on desktop (split-body mirror
   window, edge resolution roll, toroidal targets).
4. room mode terrarium with gravity + platforms;
   gravity graduates to desktop after.
5. z modality (couplings, limits), room first.
6. pounce + hide-peek + mirror + chase-tail + bonk +
   fall + parameterized zoomies/orbit/explode/echo/
   barrel-roll/morphs/follow + emoji-form (registry,
   become/build/mosaic modes, self/other/glyph fills)
   + ambush/perch-knock/morph-spell chains. desktop
   +z/-z gaits with direction-vector interpolation
   (web-prototyped) land here if capacity allows,
   else named deferred. if the slice must split,
   emoji-form + morph parameterization ship first.
7. user insert; possess mode; open world stays named,
   unsliced.

each slice: registry/editor/preview surfaces updated,
tests for sampling/chain/edge-resolution logic in
core, device check named before calling it done.

## open questions

- does the toy wrap too (rally through the wall), or
  is wrap cat-only?
- multi-monitor: wrap within one work area or across
  the virtual screen?
- room mode persistence: does the room keep state
  (knocked-off things stay knocked off) between opens?
- insert appearance and controls (keyboard-first).
- z limits and horizon strength, on device.
