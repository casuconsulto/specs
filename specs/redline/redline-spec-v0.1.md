# redline — spec v0.1 (2026-12-21)

a continuous weapon-evolution runner. no fixed stage, no energy budget.
one session is theoretically endless if played right.

provenance: riff with oz, dec 12 2026 (chat "endless runner — no energy
budget"). oz's calls: weapon-runner family (not crowd arithmetic, not
classic dodge-or-die); load-bearing pleasure is in-run evolution and
seeing what abilities he rolls; no fixed stage, continuous, abilities
unlocking over time, single session theoretically endless; no energy
budget. oz said "go" dec 21 2026 ~20:11 cst with the heat-vs-adaptation
fork unanswered; tacitus made the call (below), reversible.

## the fork call (tacitus, dec 21)

**heat, not adaptation.** pressure is player-dialed greed: kills and
greed gates raise heat; heat multiplies scrap and roll quality and also
enemy speed, density, and hp; cooling gates and banking vent it.
rationale: "endless if played right" should be a skill statement about
riding a risk dial, not a treadmill the world imposes. adaptation
(enemies resisting your dominant damage type) is parked as a possible
later layer, not the core engine. if heat feels wrong in hand, this
flips — the rest of the system does not depend on it.

## what the stage was doing, and what replaces it

the fixed stage did three jobs. each gets a continuous replacement:

1. pacing (build → test → payout) → the **breathing cycle**: build
   stretch (stat gates, fodder, cash stacks) → ability roll → barricade
   test → payout/breath, repeating roughly every 50–70 seconds, hotter
   each cycle. no hard stop anywhere.
2. difficulty reset → **heat + cycle scaling**: enemy hp/speed/density
   scale with cycle count and current heat. numbers alone never wall
   the player; falling behind is recoverable by venting heat.
3. build reset → **devolution**: breaches strip the newest ability
   stack (or an integrity layer) instead of killing outright. death is
   a compounding spiral, not a single hit. evolution repeats because
   power can be lost, not because a stage ended.

## core loop

- auto-forward track, auto-fire always on. the player only steers
  left/right (drag, mouse, arrow keys). positioning is aiming.
- **stat gates** come in pairs: drive through one (fire rate vs power,
  range vs greed, cooling vs damage…). labeled with icon + text +
  chevron direction; never color alone (protanomaly rule).
- **cash stacks and enemies** carry visible hp numbers. shooting is
  resource conversion: dps in, scrap + evolution charge out.
- **evolution meter** fills from kills. when full, time slows and
  three rolled **ability gates** descend; steer through one to take it.
  abilities stack; **three copies of an ability fuse into its evolved
  form** (merge-3 moved inside the run). the roll decision is often
  "complete the fusion" vs "take the shiny new thing."
- **barricade** every cycle: a wall of segments with escalating hp.
  shoot a gap through a segment before the wall reaches you. plowing
  through pays out scrap and triggers the **bank-or-push** choice:
  bank (end the run, scrap goes to meta) or push (multiplier up,
  unbanked scrap at risk, next cycle hotter). failing to break through
  costs devolution/integrity, not instant death.
- **heat** 0–100, tiers at 25/50/75. each tier: scrap and roll rarity
  up, enemy speed/density/hp up. heat decays slowly, rises on kills
  and greed gates, drops hard on cooling gates and banking.
- **integrity**: 3 layers. contact/breach costs a layer and strips the
  newest ability stack if any. repair rolls/pickups restore a layer.
  zero layers = run over, summary, instant restart. no energy, ever.

## abilities (v1 pool)

split (+1 projectile), pierce (shots pass through), ricochet (shots
bounce to a nearby target), frost (hits slow enemies), explosive
(splash damage), chain (lightning arcs to a second target), rapid
(fire rate), heavy (damage). each has an evolved form at 3 copies
(stronger numbers + a behavior bump, e.g. split evolved = +2
projectiles and slight homing). rolls are weighted slightly toward
abilities the player already holds (fusion tension) but never
guaranteed. meta unlocks add abilities to the pool (chain and frost
start locked); meta never grants raw stats.

## meta (between runs)

banked scrap unlocks pool variety: new abilities, later new starting
weapon forms and zones. no +damage meta — raw stat meta trivializes
the endless run; variety meta makes every session's rolls different,
which is the load-bearing pleasure. v1 stores meta in localStorage.

## presentation rules

- mobile-first (390px core surface: canvas + hud), sensible desktop
  (side panel with build/legend). no horizontal overflow.
- nothing by color alone: every gate/enemy/ability carries icon, shape,
  pattern, or text label alongside color.
- preview badge visible (under-development pill, fixed bottom-right).
- no external fonts, no external requests. system font stack.

## v1 slice (this build)

playable single-file-ish static game: steering, auto-fire, stat gates,
cash stacks, three enemy types, evolution rolls with merge-3 fusion,
heat tiers, barricade + bank-or-push, devolution/integrity, meta pool
unlocks in localStorage, pause, restart, summary. preview only.

## open questions (answered by playing, not by asking)

- cycle length and barricade hp curve: does the plow-through land?
- heat decay rate: is riding high heat a decision or a default?
- roll weighting toward held abilities: fusion tension or rut?
- adaptation layer: needed, or does heat carry the endless engine?
