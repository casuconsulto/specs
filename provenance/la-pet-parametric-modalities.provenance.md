# la.pet parametric modalities — provenance

- origin 2026-12-27 ~02:08 cst, la.pet chat. oz noticed
  he never sees la.pet batting at the mouse anymore.
  checked in code: `cat-bat-cursor` is idle-pool only,
  weight 0.9 against ~40 idle acts, 100s cooldown,
  idle sampling off in follow/wander, 20s since last
  interaction, reduced motion disables it. oz: batting
  is fine to happen more often, cats do that a lot.
  tacitus proposed fatter idle weight + cursor-reactive
  trigger; oz: "both rly".
- oz's two behaviors: wrap, imagined as Mortal Kombat
  Scorpion — flies off one side, comes in the other;
  and batting the toy with different strengths, barely
  hit to flying. chained: bat it, step off to the
  side, come around where the ball is about to be, bat
  it again, play with itself. chaining behaviors
  generally to make other interesting ones.
- oz on wrap rendering: he had asked for no clipping
  outside the pet's area, but wrap is the exception —
  walking into thin air on the left while reappearing
  on the right at the same time. split-body across
  both edges, one continuous step.
- tacitus's parametric candidates (pounce, hide-peek,
  mirror, chase-tail, bonk, fall; parameterizing
  zoomies/explode/orbit/echo/barrel-roll/morphs/follow)
  and chain examples were proposed in chat; oz
  2026-12-27: "also i like all of your proposed
  beaviors from earlier" — all ratified into the spec.
- oz: any act could compose with wrap; wrap should not
  be just a behavior (explicit wraps away from screen
  edges can be), it should be a movement modality.
- oz: edges can be walls too — zoomie up to them and
  parkour off them. walls are mostly suggestions
  depending on what the behavior wants; screen edges
  can be a wall or a path as needed. he can climb
  walls; most cats climb surfaces. side edge climbable
  in theory, sometimes the only way to get anything
  done.
- tacitus proposed act preference + whim roll for
  wrap-vs-wall; oz: that sounds right, but cat's whim
  should always be a weight.
- oz: third dimension — grow bigger/smaller within a
  limit to simulate moving in z. depth couplings
  (speed/y/glyph density) and soft floor are tacitus's
  framing, unratified in detail.
- oz: gravity mode toggle — pet bound to the bottom of
  the screen, ascend only by climbing perches etc.
  current floating behavior stays fine as the other
  mode.
- oz: this is slowly becoming a game; a game mode
  where the cat has its own actual space to explore
  more freely. autonomous like desktop; maybe a mode
  where you control him; someday a weird little open
  world "explore your computer as a glitch cat";
  primary mode autonomy, maybe with a user insert to
  interact embodied rather than using the mouse.
- terrarium-first slice order and tier list are
  tacitus's structuring of oz's pieces, unratified.
- open questions in the spec (toy wrap, vertical wrap,
  multi-monitor, room persistence, insert controls,
  z limits) were asked in chat and not yet answered;
  spec does not decide them.
- oz 2026-12-28 ~14:27 cst: "batting eg the toy
  should be a physical contact thing; like, the impulse
  to move the toy should occur after a collision
  occurs" — impulse on paw-toy collision, whiffs
  possible. same day: "i almost never see the cat
  batting anything lol" — slice 1 tuning insufficient
  in practice, retune folded into slice 2.
- oz 2026-12-28 ~14:27 cst: "keeping behaviors so
  rare and with such huge cooldowns makes it hard to
  see any of them i would think" — visibility budget
  section; audit at the time: top cooldowns 100-240s
  (sleep-curl 240, nap/loaf 180, stare 160, zoomies
  150) at weights 0.7-1.0 in a ~40-act idle pool.
- oz 2026-12-28 ~14:28 cst: "plus if bat-toy is
  something that could chain, how could it trigger
  again if it has a cooldown of 100s+?" — cooldowns
  gate sampling entry only; chain steps and dispatch
  bypass individual act cooldowns, chain cooldown
  applies after completion.
- oz 2026-12-28 ~15:41 cst: "also for the depth
  thing, it occurs to me that the pet toy should
  probably track z-index too" — toy z with same
  couplings; contact depth-plane rule and 3d intercept
  are tacitus elaboration.
- oz 2026-12-28 ~15:43 cst: cat goes freely, toy
  always under gravity — "just a thought". then
  ~15:52: "when gravity is off, the toy can float, but
  it has a tendency to come to the bottom. the bottom
  just may be at a different space out in z land? or,
  maybe, the toy can land on ouotlines and stuff like
  how the cat might choose to sit on" — soft gravity,
  resting surfaces at z depths, window outlines as
  landing surfaces.
- oz 2026-12-28 ~16:37 cst: "now what would also be
  interesting would be the cat and toy scrolling up
  with page surfaces if they move. eg: perched on a
  message, you send a message and the perch moves up
  so the cat etc does with it" — surface anchoring
  section; content-level tracking honesty/degradation
  is tacitus elaboration.
- oz 2026-12-28 ~16:38 cst, on slice 3 defaults:
  "y can be clamped I suppose" — horizontal-only wrap
  ratified, vertical wrap question closed.
- oz 2026-12-29 ~01:05 cst: "the cat needs a separate
  set of animations for moving in + and - z" — distinct
  approaching/receding gaits; pitch/paw/glyph-flow
  details are tacitus elaboration. likely explains why
  slice 5 z read as barely happening.
- oz 2026-12-29 ~01:05 cst: "and the capacity to
  interpolate between them and the other directions
  where possible" — gait blending by direction vector.
- oz 2026-12-29 ~01:10 cst: terrarium/window thing
  "should also be a web project/a living web game of
  some sort. the web version can be the more game
  oriented one... web seems an easier place to
  prototype" — web terrarium section.
- oz 2026-12-31 ~03:00 cst, la.pet chat (dictation
  partially cut out, reconstruction confirmed by oz
  in-thread): registry of emoji as parametric
  behavior — pet takes the shape of a random emoji;
  invoke the existing emoji-mosaic toy logic (emoji
  made of smaller versions of itself) inside la.pet,
  one mosaic layer, not all the way down.
- tacitus additions oz accepted in-thread: build mode
  (pet stays cat, glyphs assemble into emoji beside
  him) — oz had not thought of it, called it a cool
  idea; runtime alpha sampling instead of authored
  shapes; category-matched fill sets.
- oz on mosaic fill: "an emoji made of a bunch of
  smaller versions of that emoji. or it could be an
  emoji made of other emoji. or it could be an emoji
  made of glyphs... any of the above" — fill is a
  sampled parameter (self/other/glyphs), modes and
  fills compose. color per-fill (emoji full color,
  glyphs palette) was tacitus's dissolution of his
  own color question, unobjected.
- oz 2026-12-31 03:03 cst: "yeah, write that into
  slice six and then start on it" — emoji-form into
  slice 6, build authorized.
