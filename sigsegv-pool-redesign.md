# sigsegv pool redesign — triangle rack, opponent balls, trigger taxonomy

provenance: `spec-provenance/sigsegv-pool-redesign-provenance.md`.

status: spec formalized 2026-12-22 from oz direction in mockup-wording tally chat; build not started.
provenance: oz asked to check how Ultrapool plays, then ruled: round continues until shots out or all balls pocketed; opponent types become buyable ball types with their own effects, not randomly placed, reusing assets/concepts translated into new logic; opponent balls live in **your triangle**; borrow Ultrapool ball-effect and snack-passive shapes, especially rarer ones.
reference: Ultrapool (Icedrop Games) loop/effects as catalogued by ultrapool.wiki, ultrapoolguide.wiki, pocketgamer hands-on, pinkfuzzybunnies review (checked 2026-12-22). borrow shapes, not names/text/assets.

## 1. what changes, what stays

stays: 3 lives, score target per rack, fixed moves/shots, retry same rack on miss, surplus + unused-shot bonus, shop between racks (balls/snacks/buffs), cocktail combine, pocket multipliers, start with pebbles (oz 2026-12-22: probably just pebbles to start; element trio shape noted from ultrapool, pebble trio is the base), horde identity (glyphs, affixes, bosses), seeded runs, replay/resim, offline pwa, pachinko mode untouched.

changes:
1. **triangle rack** replaces free placement. 10 slots (4 rows: 1-2-3-4), cap falls out of geometry. swap positions in shop; no dragging balls anywhere on the table.
2. **round runs to exhaustion**: rack ends when shots run out or every rack ball is pocketed. hitting target does not end the rack. overshoot is the economy.
3. **opponent balls**: pachinko opponents treated as balls — visual style/glyphs borrowed for ball depiction, effects translated; can be curse-type or beneficial, no killing in this mode. occupy your triangle slots. nothing is randomly placed; barricades as weather are removed.
4. **sell + reserve**: balls can be sold in shop and held in reserve — 6 slots, stacked in a mini triangle (oz 2026-12-22); full rack is a choice, not a wall.
5. **trigger taxonomy** for ball/snack effects (§5), including stored per-ball value + buffs (§6).
6. **snacks become run-shape passives** (§7), not pachinko passives renamed.

## 2. rack geometry

- slots addressed row/col; front ball = apex (row 1), bottom row = row 4. effects may reference front, bottom, row, slot neighbors, adjacent slots.
- adjacency = slot neighbors in triangle (up to 6), read at rack start and frozen for the rack (balls move once broken; adjacency is a build decision, not a physics readout). replaces distance-based spatial adjacency and placement-validity code.
- shop: drag/tap-swap balls between slots, reserve, and sell. break geometry is the decision: corner balls pot off the break, apex takes first contact.
- rack cap 10. spawns during a rack may exceed 10 on table (spawned bodies are not rack slots); table body cap separate, named in tuning.
- empty slots allowed (small-rack builds are a shape, see rack-shape snacks).

## 3. round flow

1. shop (except rack 1): buy/sell/swap/reserve/cocktail, reroll. drag a ball onto a same-type ball to merge/level it up (oz 2026-12-22); drag between triangle slots, reserve mini-triangle, and sell zone.
2. rack spawns in triangle slots; cue at head spot.
3. shots until moves exhausted or all rack balls pocketed. spawned balls don't block rack end unless an effect says so. scratch (oz 2026-12-22): cue respots, shot spent, no further penalty.
4. target check at rack end: score >= target clears; below loses 1 life, retry same rack after shop. lives 0 = run ends.
5. payout on clear: base + surplus conversion + per-unused-shot. surplus conversion is convex (triangular-style: small overshoot pays ~nothing, large overshoot pays properly) so stopping at target is the expensive habit. exact curve is tuning, shape is spec.
6. fail payout (oz 2026-12-22, correcting tacitus): lose 1 life and that rack's earnings; banked money kept; shop before retry. same as Ultrapool.

run length (oz 2026-12-22): endless racks. score target and shot count both grow proportionally over time. endgame mirrors pachinko: play is endless, but special states can be reached/provoked that trigger an endgame — ultimates translated into pool mechanics, same grammar, different expression. boss racks every 5.

## 4. opponent balls

pachinko opponents/affixes/bosses translated to buyable balls in your triangle, depicted in opponent visual style. effects can be curse-type or beneficial; there is no killing in this mode. price reflects payout; card states effect before buying. examples (translation table, not final roster):

- armored ▦ — heavy, barely moves off break, high value.
- explosive ✸ — detonates on hard hit/pocket, scatters neighbors.
- phased ◐ — balls pass through until first hit.
- mirrored ⧉ — copies last effect that hit it.
- banner ⚑ — buffs adjacent slots while it remains on table.
- regenerating ↻ — pocket value regrows each shot it survives.
- thorned ✦ — pocketing it costs a shot or cue position.
- vampiric/leeching ♥ — drains value from adjacent balls each shot.
- warded ⛨ — first pocket attempt each rack fails (stays, ward breaks).
- swift » — light, launches far, low value, chain enabler.
- bosses — one bespoke ball on boss racks (captcha golem, fork bomb, kernel panic, memory leak, segfault prime), rule stated by its presence, discovered by playing it.

opponent balls count toward rack cap, can be sold/reserved/cocktailed like any ball. shop offers them in the same pool as effect balls; rarity weights unchanged in shape.

## 5. trigger taxonomy

every ball/snack effect declares trigger(s); systems read triggers, content is data. trigger set:

- `spawn` (rack start / spawned mid-rack), `pocket-self`, `pocket-any`, `hit-wall`, `hit-ball`, `hit-cue`, `receive-buff`, `round-start`, `round-end`, `enter-shop`, `sell`, `shot-start`, `threshold` (pocket N in a rack / N in one shot).

rarity buys weirder triggers, not bigger numbers. card copy states trigger + effect in one line; no future-level lists, no audit notes (standing copy rules, oz 2026-12-22).

effect families to build from (shapes borrowed, names ours):
- **pocket manipulation**: pocket-mult up/down on specific/random/all pockets, pocket score transfer between pockets, pocket block (opponent/snack-negative).
- **copiers/spawners**: copy front ball at spawn, pocket → spawn self one level lower, spawn blueprint balls that become first ball hit, pocket a leveled ball → spawn level-1 copy.
- **buff converters/amplifiers**: receive-buff → score; all buffs +1 bigger; receive-buff → enlarge/pass on. requires §6.
- **transform-on-contact**: hit ball → become copy; hit weaker ball → convert it; repeat last pocket effect.
- **physics/launch**: launch all toward center, random launch on pocket, wall-hit self-pocket at ×2, gains per collision then self-pockets at threshold.
- **economy**: money per pocket, grow-then-sell value, gains entering shop.
- **shot economy**: pocket → +1 shot (capped), round-end self-pocket ×2 + shot.

## 6. stored ball value + buffs

new state: each owned ball instance has stored score value; buffs increment it permanently (run-scoped), debuffs decrement. pocket payout = stored value × pocket mult × adjacency, replacing computed-only pocket value. buff events are first-class (trigger `receive-buff`) so converters/amplifiers chain. sell price derives from stored value + rarity + level. level-ups (duplicate merge) raise base value and effect tier; buffs persist through merge (sum or max: tuning, named in code).

## 7. snacks

snacks are run-shape passives bought in shop, active rest of run, sellable (sell-trigger snacks exist). shapes:

- **rack-shape**: spawn reserve balls as extra row; suppress a row and double remaining rows; apex ball counts double.
- **threshold**: pocket 8 in a rack → trigger every ball's pocket effect; pockets −1 mult until 8 pocketed, then +2; 3 pockets one shot → all pockets +2.
- **round-end**: launch every ball; pocket highest-value ball.
- **sell-trigger**: sell → heal 1 life; sell → gain upgrade ball; sell → reroll shop sets.
- **permanent growth**: first ball pocketed each rack +1 value forever; first ball hit each shot +1.
- **trade**: −1 shot, +money each rack; pockets −1 mult, +score each.
- **build-locked**: only fires inside one family/element build; blank otherwise. allowed, card says so plainly by its trigger text.

snack slots (oz 2026-12-22): capped, cap grows through the run — same grammar as pachinko passive slots.

## 8. migration / code shape

- pool mode only; pachinko untouched. shared defs keep working via mode translations, but translation notes never render (done 2026-12-22).
- remove: free-placement drag/validity, spatial adjacency, barricade layout/spawn, rack-end-on-target timer.
- add: slot model + shop swap/sell/reserve UI, stored value/buff state, trigger dispatch, opponent ball defs, snack defs.
- replay/resim: shop actions (buy/sell/swap/reserve/cocktail) are recorded inputs like shots.
- tests: rack geometry/adjacency, round-end conditions, payout curve, sell/reserve, trigger dispatch per family, opponent ball behaviors, save/resume mid-shop.
- copy: cards one trigger line; no level lists ahead; banners state events, not mechanics.

## 9. open questions — all ruled 2026-12-22


## build amendments (2026-12-22, as built)

- boss ball: on boss racks it occupies an empty triangle slot for
  that rack only (not owned, pocketing pays its value); if the
  triangle is full it is offered in the preceding shop instead.
- trial pegs removed with barricades: nothing on the table that
  wasn't racked, spawned by an effect, or the boss ball.
- level-up passive picks remain a separate pachinko-grammar track;
  "snack" now names only the shop run-shape passives (§7).
- drag-merge requires same type AND same level (tap-tap equivalent
  included for mobile); merged value = max + 35% of new-level base.
- mid-rack save/resume restarts the current rack with owned balls;
  mid-shop resume restores the shop exactly.
