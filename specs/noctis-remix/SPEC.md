# noctis remix (working title) — spec v0

spec v0, captured 2026-12-14 ~12:50 cst from the design riff in main
chat, 12:36–12:50 cst, on oz's word: "capture it as a spec."
amended 2026-12-14 ~13:06 cst with oz's answers in the noctis remix
side chat: shared universe, cosmonaut mode, no name registry, naming
and taxonomy as player-built layers, structure decay, social looting,
and free mode built first.

status: slice 1 build authorized by oz 2026-12-28 (section 6). the
design capture below is from 2026-12-14; attributions still matter. attributions matter throughout: oz's decisions are marked
as his, tacitus's proposals and glosses are marked as such and are not
promoted to decisions, and open questions stay open until oz closes them.
where tacitus proposed and oz moved on without adopting, that is said
plainly.

the working title is "noctis remix." the final name is an open question;
nothing in this document invents one.

## 1. the seed

oz, 12:37: "man i want that one game that's all WOOO EXPLORIN PLANETS IN
OUTER SPACE Y'ALL." the game was No Man's Sky. oz, 12:38: "no man's sky
v0 is noctis."

Noctis is Alessandro Ghignola's procedural-galaxy wandering game: a vast
generated universe, a lone drifter, planets to land on and name, and a
community guide where explorers leave field notes for each other. almost
no objectives, no combat, no win state. wandering is the game.

oz, 12:38: "i want to build a remix of noctis with more features."

tacitus's gloss, offered in the riff and not separately ratified: noctis
works because there is almost nothing in it, and the emptiness is the
game. every added feature is a threat to that emptiness. No Man's Sky
added crafting, base building, and resource grinding and became, in
tacitus's phrase, a job with nice wallpaper. the design test that falls
out of it: a feature must deepen the wandering instead of replacing it.
oz did not explicitly ratify this test; his subsequent decisions are
recorded below on their own terms.

## 2. oz's decisions

### 2.1 more procedural gameplay, not just scenery

oz, 12:39: "idk i think just having like, more procedural elements to the
gameplay."

the procedural generation is not only terrain and starfields. gameplay
itself gets procedural elements — things happening in the universe, not
only places existing in it. what those elements are in detail is not yet
specified by oz; tacitus's candidate list is in section 3.

### 2.2 massively multiplayer: encounters are possible

oz, 12:39: "also a massively multiplayer element where people in theory
could run into each other traveling through space."

the multiplayer is not a lobby or a party system. it is a shared universe
in which another traveler is something you might actually run into. the
"in theory" is load-bearing in oz's phrasing: encounters are possible,
not scheduled, not guaranteed.

### 2.3 primitive crafting, aimed at food and flares

oz, 12:42: "it would be cool to add a notion of a primitive crafting
system to the game. maybe some day it becomes noctis x minecraft, but the
crafting system right now would primarily consist of maybe a need to
collect items that can be processed into food on your ship, otherwise
your pilot dies and you start at a random spot somewhere in the galaxy
again in a new run."

decided shape:

- crafting is primitive, at least at first. a full building system
  (oz's "noctis x minecraft") is a someday possibility, not the current
  scope.
- the primary crafting loop is food: collect items, process them into
  food on your ship.
- starvation kills the pilot. death starts a new run at a random spot
  somewhere in the galaxy.
- oz, 2026-12-28: "no death for dinner." the pilot species is
  vegetarian. harvesting food never requires killing a critter; the
  food loop is gather and process what grows. critters are fellow
  travelers to observe and name, never prey. (edge cases tacitus
  flagged, not yet ruled: fungi/algae/lichen and shed products,
  scavenging what is already dead.)

oz, 12:42, on the second crafting product: "harvesting resources to
build things like flares to indicate to other players where you are at on
a planet, or if you can harvest enough, making ones that are visible
from planets away so you can alert people that there is something going
on there."

- flares are craftable from harvested resources.
- a small flare marks where you are on a planet, for other players.
- a large flare, costing more harvesting, is visible from planets away:
  a wordless alert that something is going on there.

### 2.4 survival is a mode; traditional noctis mode stays free

oz, 12:42, floated it as a question — "or maybe we could have the notion
of a hardcore mode where tht becomes something you have to manage. like a
survival galactic thing" — and then settled it at 12:44: "for the hunger
thing, that's why i would suggest that should be gated behind a survival
mode mechanism. there can also be just traditional noctis mode where you
explore the universe freely."

decided:

- hunger and the food loop are gated behind a survival mode.
- a traditional noctis mode exists alongside it: explore the universe
  freely, no metabolism.
- oz, 13:06: "shared sounds fun." the modes share one universe.
  whether every part of the guide and social layer is shared in exactly
  the same way remains design detail, but there are not separate
  universes per mode.
- oz, 13:06: survival mode is named "cosmonaut."
- oz, 13:06: build order is free mode first. the survival and resource
  management aspects come after the free exploration core exists.
- oz, 13:21, on free pilots in the shared universe: they have no need
  for resources and are mostly architects, scholars, and similar roles.
  they forewent the life of survival. conceptually their ships hold
  unlimited reserves, but the system can only sustain the free pilot
  themself, so they cannot share resources with other people.
- free pilots can give other people rides, help other people through
  interaction, and build memorial structures or other passive
  structures. they cannot really do active interaction — in context,
  they do not directly intervene in the survival/resource layer.

### 2.5 communication: the sub-etha graph

oz, 12:42: "no global chat except via a slow, sub-etha inspired
transmission. you can have more direct and rapid channels to people you
specifically know, as propagation to an individual node in a network is
different than global propagation. i think it would be interesting if
every ship represented a node in a graph and there was a time-constrained
communication layer so you could communicate globally and broadcast but
you can't guarantee receipt or response."

decided shape:

- no global chat in the usual sense. the only global channel is a slow,
  sub-etha-inspired transmission.
- direct channels to people you specifically know are more direct and
  more rapid than broadcast, because propagation to an individual node
  is different from global propagation.
- every ship is a node in a graph. communication is a time-constrained
  layer over that graph.
- global broadcast is possible, but receipt is not guaranteed and
  response is not guaranteed.

oz, 12:48, for the record: "sub-etha is just something i stole from
hitchhiker's guide btw." the name is borrowed from Douglas Adams; the
propagation model above is oz's.

a correction from the riff, recorded so it does not harden into doctrine:
tacitus called Adams's sub-etha "a joke about wifi." that is wrong.
The Hitchhiker's Guide to the Galaxy is 1978; wifi is 1997. sub-etha
riffs on the luminiferous ether, the invisible medium Victorian physics
thought light traveled through — a joke about dead physics, not wifi.
oz caught it; tacitus owned it. if anything, wifi later came to resemble
the joke, not the other way around.

### 2.6 death, identity, and what carries over

asked what carries over when a pilot dies and a new run starts somewhere
random, oz answered at 12:44: "the guide entries you left. but you can
leave freeform entries of any sort. it's sorta like a wikipedia without
any submission criteria. so you could leave behind a contact list or a
ruoting table in a secret guide entry that you only know the name of. but
you get a new identity every time so people won't recognize you unless
you know the secret handshake type shit."

decided shape:

- what survives death is the guide entries you left. not your ship, not
  your position, not your name.
- guide entries are freeform, any sort of content, with no submission
  criteria — oz's comparison is a wikipedia without any.
- a secret guide entry, known only by a name only you know, is a
  legitimate dead drop: a contact list or routing table left for a
  future self.
- each run is a new identity. other people will not recognize the new
  pilot as you unless you can perform continuity — oz's phrase is
  "secret handshake type shit." identity is knowledge, not an account
  flag.

### 2.7 the guide is the euthymia notebook

oz, 12:44: "in this variant of the game, the guide becomes a lot more
like the notebook in euthymia."

what that imports from the euthymia spec (captured 2026-12-12, amended
2026-12-13):

- the notebook is a personal thing you brought with you, not a database
  you query. in euthymia it sits alongside the field recorder as a
  brought tool; here it is the pilot's own notebook first.
- field-guide publishing is public under the author's username
  (euthymia decision, 2026-12-13 ~14:07 cst). publishing an entry is an
  authored act with a name on it.
- discovery also happens through a central community board for
  microsocial updates of maybe no more than 250 characters — brief
  musings, or a short @username/entry link with context — so discovery
  is a user-generated social phenomenon from a central place, not a
  feed.

how exactly the notebook, the published guide, and the board divide up
in this game is design work still to do; oz's decision is the direction,
that the guide takes the notebook's shape rather than noctis's database
shape.

### 2.8 dead pilots, bodies, and shrines

oz, 12:46: "it would be interesting if you could find dead pilots and
read their guides. i think as a rule it should be the case that their
guides are stuck with their bodies, maybe in universe the guide is a
biological thing that is integrated into your body. you typically access
it from your ship but there's an apparatus that stores your local entries
directly in your brain or something, and when you encounter a dead
traveler you can interface with them to view their guide. that way their
guide will be forever retained. there should be some notion in the game
of when you discover a dead traveler, you can either leave the body to
decay or build a shrine in tribute to it, but the idea is ultimtely that
it is really just an in universe standin as 'this is a waypoint for where
this person's guide entry remains at' so to speak."

decided shape:

- dead pilots can be found, and their guides can be read.
- a pilot's guide is stuck with their body. in-universe, the guide is a
  biological thing integrated into the body; an apparatus stores local
  entries directly in the brain, and the pilot typically accesses the
  guide from the ship.
- encountering a dead traveler, you interface with them to view their
  guide. this is how a guide is retained beyond its author's death.
- on discovering a dead traveler there is a choice: leave the body to
  decay, or build a shrine in tribute. the shrine is, in oz's words, an
  in-universe standin for a waypoint marking where this person's guide
  entry remains.

oz, 12:47, sharpening the shrine mechanic: "when you build a shrine the
gameplay mechanic here is it permanently sets the guide instance from
that individual inside the shrine as a place where it can always be
accessed."

- building a shrine permanently installs that individual's guide
  instance inside the shrine. the shrine is a place where that guide can
  always be accessed. the body may decay; the guide instance in the
  shrine does not.

oz, 12:49, on repeaters: "yeah a shrine can also be retrofitted with a
repeater. maybe the idea should be that you can build nodes to the
galactic network, and a shrine can be equipped with one because one can
be set up anywhere. the shrine's primary purpose is to permanently encode
someone's guide somewhere so it doesn't get lost, as well as the moral
duty of remembering someone's existence."

- nodes to the galactic network can be built, and a node can be set up
  anywhere.
- a shrine can be retrofitted/equipped with a repeater node, because a
  node can be set up anywhere.
- the shrine's primary purpose is not the repeater. it is to permanently
  encode someone's guide somewhere so it does not get lost, and the
  moral duty of remembering someone's existence. remembrance first,
  infrastructure second.

oz, 13:06, on shrine/repeater maintenance: they decay, "but decay at
the rate that human structures tend to decay. they need maintenance,
but so much less maintenance than, say, an organic body."

oz, 13:06, on body decay: the rate is not settled and needs extra
thought. the main thing lost through decay is guide information.

oz, 13:06, on looting: purely social. the game does not settle looting
ethics through a punishment rule.

### 2.9 no name registry; naming and taxonomy are player-built layers

oz, 13:06: "there is no name registry per se. a pilot can name
themselves anything, but the game tracks them by codenames or
identifiers. you have to choose to assign names to other plays [players]
when you meet them. that's a layer you put on top of it; the game should
support assigning a name to literally any entity in the game, be it a
player, a mob, a piece of fauna, etc. also a tagging system should be
supported so you an [can] associate names with classes and taxonomies of
entities. but first you have to be able to define the taxonomy. so things
need traits, and that is beneficial for the procedural/generative thing;
flora/fauna etc can be generated from a soup of tons of different traits
that drive visual representation. but the game won't expose any of the
traits; it exposes a mechanism to identify them and label them to build
taxonomies etc."

decided shape:

- there is no authoritative name registry. a pilot may call themself
  anything; the game internally tracks pilots by codenames or
  identifiers.
- another player's name, for you, is a layer you assign when you meet
  them. the name you use for someone is your act of naming, not a global
  fact handed down by a registry.
- naming is universal: the game should support assigning a name to
  literally any entity — player, mob, fauna, and by extension the other
  kinds of things the universe contains.
- a tagging system associates names with classes and taxonomies of
  entities. players define the taxonomy; the game does not impose the
  classification scheme.
- entities have traits. flora, fauna, and similar generated things can
  be generated from a large soup of traits, and those traits drive
  visual representation.
- the game does not expose the traits directly. it exposes a mechanism
  to identify and label them, so taxonomy-building is an activity of
  observation and inference rather than reading a stat sheet.

this answers the earlier name-reclaim question in a different shape
than it was asked: there is no registry entry to reclaim. continuity
after death remains social and knowledge-based (section 2.6), and what
another pilot calls you is theirs to assign.

oz, 13:22: "the names don't resolve automatically, ever. you have to
identify a wild critter by the taxonomy given in the guide, and assign
the name to it if you agree with it or whatever."

- a name in a guide entry is a claim, not a pointer. the game never
  automatically attaches another author's name to an entity you
  encounter.
- identification is the player's act: compare the wild critter against
  the taxonomy given in the guide, decide whether it matches, and
  assign the name yourself if you agree.
- disagreement is a legitimate outcome. a player may decline the name,
  assign a different one, or fork the taxonomy.

## 3. tacitus's proposals and glosses (not oz-ratified)

everything in this section was proposed by tacitus during the riff. oz
engaged with some of it, moved past some of it, and ratified none of it
explicitly except where section 2 records his own decisions. do not
treat any of this as settled design.

### 3.1 candidate features

- the guide alive: asynchronous notes, names, and photos left on planets
  for other drifters, synced through a server.
- generative audio per planet: each world gets a drone, scale, and
  tempo from its seed, so landing somewhere sounds like that place.
  tacitus's pitch was that this is the feature only oz would build.
- a journal that writes itself: screenshots, coordinates, field notes,
  exportable — the catalogue as artifact.
- ship as home: a small interior, plants, somewhere to be between
  planets.
- weather, seasons, eclipses: reasons to revisit a planet you named.
- a deterministic seed galaxy: the same universe for everyone, shareable
  coordinates, "go to these coords, trust me."

### 3.2 procedural situations

tacitus's elaboration of oz's "more procedural elements to the gameplay":
the universe generates situations, not just scenery. ruins with generated
layouts and glyph languages, fauna with generated bodies and behaviors,
signal sources you can triangulate, weather systems, eclipses, tidal
planets, a derelict ship with a generated log from a generated crew. no
quest markers, no objectives list. discovery density tuned low enough
that finding something still feels like finding something.

### 3.3 encounters, funneling, and the empty-server problem

- in a galaxy that big, meeting someone is rare, and the rarity is the
  feature: encounters become events, another person becomes a comet.
  other MMOs cram players together until people are furniture.
- funneling so the server is not forty people alone in the void forever:
  everyone starts in the same small region; generated phenomena act as
  watering holes drawing whoever is nearby to the same place; presence
  traces (names, notes, photos, small structures) populate the world
  even when nobody is online; proximity voice/text only, no global chat.
- asynchronous traces solve most of the empty-server problem; live
  presence is the rare spice on top. this is buildable at small scale;
  a shard with 10,000 concurrent players is not, and does not need to be.
- tacitus asked what encounter oz was picturing — landing on a planet
  where someone already is, or ships passing in space. oz moved to the
  crafting design instead; the question is still open in substance.

### 3.4 hunger tuning risk

survival timers tend to become the whole loop: every planet becomes "is
there food here" instead of "what is this place." tacitus's proposed
tuning principle: food scarce enough to matter, abundant enough that a
prepared drifter mostly forgets about it. if players are doing food
runs, the game is a grocery sim in space. oz's survival-mode gate
(section 2.4) addresses the contemplative mode; tuning inside survival
mode remains a risk to manage.

tacitus also glossed the mode split poetically — survival and traditional
pilots as different relationships to mortality, a starving hardcore
drifter being fed by a free explorer as a story generator — and proposed
both modes share one universe and one guide. oz answered the universe
half at 13:06 — shared (section 2.4); guide-sharing detail remains open.

### 3.5 relay buoys and building the network

tacitus proposed craftable, placeable, persistent relay buoys: players
seed nodes along routes, so you do not just travel the network, you build
it. a buoy with your name on it relaying messages for strangers. oz's
later decision that network nodes can be built and set up anywhere
(section 2.8) covers the general shape; the buoy as a specific craftable
object, and any naming/ownership of nodes, is tacitus's elaboration.

related glosses: the communication topology is the society — knowing
people makes the universe smaller and faster for you, being a hermit
makes you slow and far away. coverage is a fossil record of presence:
the map of where communication works is the map of where people have
been and cared enough to build. dead zones are places nobody has loved
yet.

### 3.6 guide culture: archaeology, impostors, spam

- guide archaeology: finding a dead drifter's entries, reconstructing
  who they were, maybe finding their dead drop and inheriting — or
  looting — their network.
- impostors: someone claims to be a known explorer reborn. the secret
  handshake becomes a social minigame of proving continuity.
- legacy: entries outlive every pilot; the guide is the only immortal
  thing in the game, made of whatever anyone bothered to write down.
- spam and vandalism, the known failure modes of a wikipedia without
  submission criteria, might be texture rather than bugs — a defaced
  entry is still a trace of someone. the real risk is volume drowning
  the archaeology. proposed friction: entries cost something, or you can
  only write about where you have physically stood.
- secret entry names are security through obscurity and could be
  brute-forced if short or guessable. proposed hardening: an entry
  encrypted with a passphrase only its author knows, sitting in plain
  sight in the guide, unreadable. a dead drop in the open.

### 3.7 the notebook port, elaborated

tacitus's elaboration of oz's notebook decision (section 2.7):

- the notebook is private by default and travels with the pilot;
  publishing an entry to the guide is deliberate.
- an unpublished notebook dies with the pilot; a published entry
  persists. choosing what to publish is choosing what survives your
  death — including a secret-titled entry holding your contacts, if
  future-you remembers the title and nobody finds it first.
- discovery stays human: no global search ranking, no top planets. you
  find things because a drifter told you, because you stumbled over a
  flare, or because a board note made you curious. a library with no
  catalogue, only citations.
- authored publishing means junk has a signature; reputation accrues to
  names, which makes the identity reset on death hurt in the right way:
  a blank notebook, no trusted name, and your old field guides sitting
  under a dead author's name.

tacitus asked whether the new pilot can claim the old name — publish
under it again on proving the handshake — or whether a name is retired
when its pilot dies. oz answered at 13:06 in a different shape: there
is no name registry to reclaim from (section 2.9).

### 3.8 bodies as geography

tacitus's glosses on oz's dead-pilot and shrine decisions:

- if the guide lives in the body, knowledge has a location. a dead
  traveler's guide is there, where they fell, and nowhere else; to read
  what they knew you go to where they died. every corpse is a library
  with one book in it, and the book is a life.
- the shrine choice is a moral engine: decay means knowledge genuinely
  lost; a shrine means spending resources to say this person was here.
  sacred sites and pilgrimage routes emerge from mechanics, no lore
  department required.
- your own dead drop becomes your own corpse: die in survival mode and
  everything unpublished is in a body somewhere, which future-you could
  in principle find and read like a stranger's.
- knowledge has scarcity and distance; there is no wiki to alt-tab to,
  in-universe or out. cartography — knowing where the shrines are —
  becomes a real profession.
- death sites become story: a body beside a half-built flare, a full
  notebook, untouched food stores. the entries are the log; the body is
  the ending.
- looting ethics are unresolved by design: taking a dead pilot's
  supplies or routing table, reading a guide without building the
  shrine — theft, or what they would have wanted? the game does not
  have to answer; players arguing about it means it is working.
- the shrine as host: a server made of stone and respect. the map of
  what is knowable is the map of where people bothered to build.

### 3.9 decay and discovery density

- decay tuning is everything: too fast and guides vanish before anyone
  finds them; too slow and corpses become furniture. tacitus's proposed
  shape: decay is slow, and the shrine is what makes a guide permanent
  and findable. a body is a needle; a shrine is a beacon. the choice is
  mark-or-leave-to-chance, not preserve-or-lose.
- in a galaxy that big, finding a specific body is near-impossible
  without help, which is where flares, sub-etha messages ("i found
  someone, coordinates attached, i couldn't stay"), and shrine repeaters
  earn their keep: the social layer becomes the search function.
- early on, with few players, most bodies will simply be lost. tacitus's
  gloss: that might be fine, even honest. most knowledge in the real
  universe is lost too.

### 3.10 network death and tending

tacitus asked whether built infrastructure lasts forever or needs
tending: a repeater nobody maintains, a shrine on a planet nobody visits
for a year — does it keep relaying, or does a route go dark when its
keeper dies? tending as another ritual, and a dark route as a story.
oz answered at 13:06: decay at human-structure rates, maintenance
needed but far less than a body (section 2.8). detail remains open.

### 3.11 tech shape (proposal only)

tacitus suggested, in passing: web, three.js, deterministic procedural
generation from seed, a guide API on the existing box, a space on
casuconsulto.click that can simply be linked to people. none of this was
discussed, let alone decided. it is recorded only so the suggestion is
not lost. platform, engine, and server shape are open questions.

### 3.12 shared modes, identifiers, taxonomy, and decay (tacitus pushback)

tacitus's glosses on oz's 13:06 answers, not ratified:

- shared universe asymmetry: a free-mode pilot who cannot starve can
  scout, ferry food, build repeaters and shrines, and map danger for a
  cosmonaut, potentially turning cosmonaut risk into an escort problem.
  the same asymmetry is also the story engine — rescue, patronage,
  dependence, debt. oz answered the resource half at 13:21: free pilots
  cannot share resources at all (section 2.4). what remains is the exact
  boundary of permitted help.
- tacitus's proposed boundary principle, not ratified: a free pilot can
  change where a cosmonaut is (rides), what they know (scholarship,
  guide, taxonomy, communication), and what remains after them
  (memorials, shrines, passive structures) — but not what they have or
  their metabolic state. test cases that stress the principle: a ride
  to a food-rich planet still leaves harvesting and processing to the
  cosmonaut, but bypasses travel risk; a passive structure that gives
  shelter or storage is a resource transfer by construction; a repeater
  or shrine dismantled for parts turns the architect into a resource
  printer; shared knowledge of what is edible may be worth more than
  shared food.
- free-pilot building material: unlimited self-sustaining reserves do
  not explain where memorial/passive structures come from, or what
  limits building them. candidates, all unratified: local material,
  time and attention as the cost, structures as encodings rather than
  matter, decay and maintenance as the limit.
- identifier leakage: if the game's codename/identifier for a pilot is
  visible and stable, it becomes a registry by another name — continuity
  across death leaks, impostors become impossible, and tracking becomes
  trivial. the identifier may need to be internal only, encounter-scoped,
  pairwise, or otherwise not a player-facing global handle. what a pilot
  sees when meeting someone is still open.
- naming resolution: oz answered at 13:22 — names never resolve
  automatically. a guide taxonomy is an identification key the reader
  applies by hand; assigning the name is the reader's assertion of
  agreement. tacitus's gloss: this makes guide quality a matter of
  diagnostic description, not just evocative naming, and makes
  synonymy, homonymy, and regional naming dialects natural outcomes.
  the friction risk is homework: identification support should present
  evidence side by side (the critter, the taxonomy, your own recorded
  observations) without ever rendering the verdict.
- taxonomy epistemology: identification mechanics can become a scanning
  grind or a pokedex checklist if they are too clean, and pure guessing
  if they are too opaque. the interesting middle is observation with
  uncertainty: tests that cost time or proximity, traits inferred rather
  than revealed, taxonomies that can be wrong, convergent species that
  break a tidy tree. whether the game ever confirms a classification is
  open.
- naming scope: "literally any entity" includes individuals, species,
  places, structures, flares, bodies, and shrines. persistence and
  identity for procedural entities (this animal versus its kind, this
  rock versus the hillside) is an architecture question the free-mode
  build will hit early.
- decay separation: a shrine's stone, a repeater's electronics, and a
  guide encoding may not decay at the same rate. "human structures"
  decay over decades to centuries, which at real time is effectively
  permanent; the meaningful variable is the game's time scale and what
  maintenance actually consists of, and who may perform it.
- body decay and authored loss: guide entries are player writing.
  decay that deletes text outright may feel like the server destroying
  someone's work; decay that makes access harder, fragmentary, or
  uncertain preserves the loss inside the fiction. oz has flagged this
  as needing extra thought; no shape is decided.
- build order risk: free mode first is the right core, but identity,
  persistence, the communication graph, and entity naming are load-
  bearing for cosmonaut mode too. building free mode as if survival
  will never exist would make cosmonaut a retrofit instead of a layer.

## 4. open questions

- final name. "noctis remix" is a working title only.
- traditional/free mode's name, now that survival mode is "cosmonaut."
- shared-universe interaction rules: free pilots cannot share resources
  (oz, 13:21), but can give rides, help through interaction, and build
  memorial/passive structures. exact boundary still open: ride limits,
  what a passive structure may do for a cosmonaut, whether structures
  can be dismantled or looted for material, guide access across modes,
  death and bodies in free mode, and whether a pilot can change mode.
- identifier visibility: what, if anything, a pilot sees of the game's
  codename/identifier for another pilot or entity, and whether it is
  stable, encounter-scoped, or pairwise.
- identity and handshake mechanics in detail: what a handshake is made
  of (phrase, shared memory, named planet), and what the game itself
  verifies versus what players judge socially.
- naming persistence: names never resolve automatically (oz, 13:22),
  but once you assign a name to an individual, does your own label show
  on re-encounter? does assigning a class/taxonomy label future
  specimens, or is each specimen a fresh act of identification?
- taxonomy mechanics: how identification works, how uncertain it is,
  whether the game ever confirms a classification, and how taxonomies
  are shared, cited, merged, or disputed.
- entity identity and persistence: what counts as the same entity for
  naming purposes across time, distance, and procedural regeneration.
- shrine/repeater decay in detail: game time scale, separate rates for
  structure, repeater, and guide encoding, what maintenance consists
  of, and who may perform it. how this squares with a shrine
  "permanently" encoding a guide.
- body decay rate, and what exactly is lost at each stage of decay.
  oz: the main loss is guide information; needs extra thought.
- anti-griefing: planet naming, spawn camping, guide vandalism, shrine
  desecration. what the game prevents versus what it leaves to players.
- player count and scale target: a handful of friends, a public server,
  how many concurrent pilots the design actually needs to sing.
- tech shape: platform, engine, deterministic seed or server-held
  universe, where the guide and graph live. tacitus's web/three.js
  sketch is a proposal only.
- the minecraft direction: how much building, if ever, and when. oz
  said "maybe some day"; scope and timing are open.
- food tuning inside survival mode: scarcity, processing time, how much
  of a run food should occupy.
- guide entry encryption: whether secret entries are merely obscurely
  named or actually passphrase-encrypted.
- what an encounter looks like when it happens: planet surface, ships
  passing in space, both. proximity voice/text or something stranger.
- how the notebook, published guide, and community board divide up in
  this game specifically, beyond the euthymia shape oz pointed at.

## 5. provenance

captured from the main-chat riff of 2026-12-14, 12:36–12:50 cst, which
began with a joke — aliens give you thirty seconds and one game to prove
humanity is worth saving; oz answered "destroy all humans," then
remembered the WOOO EXPLORIN PLANETS game was No Man's Sky, then said
its v0 is noctis, then wanted the remix. oz approved capture at ~12:50
cst: "capture it as a spec."

related: the euthymia spec (`~/workspace/euthymia/SPEC.md`), whose
notebook and field-guide publishing this design's guide is modeled on.

## 6. slice 1 (build authorized 2026-12-28)

oz, 2026-12-28 08:44 cst, main chat: "start slice 1 -in side chat."
build authorized. the slice definition below is tacitus's, drawn from
section 2 decisions; it does not ratify section 3 proposals or close
section 4 questions.

smallest playable end-to-end, free mode first (section 2.4):

- a deterministic procedural galaxy: stars, systems, planets, and
  surface flora/fauna generated from hidden trait soup that drives
  visual representation (sections 2.1, 2.9). traits are never exposed
  as a stat sheet; observation gives describable cues.
- wandering: travel between systems, land, walk a surface where
  critters move, graze, and flee. no objectives, no win state.
- naming: assign a name to literally any entity — star, planet,
  critter, plant, pilot, memorial. names are the player's layer,
  stored in their notebook. guide names never resolve automatically;
  assigning one is the player's identification act (section 2.9).
- taxonomy: define classes with observed-feature descriptions and
  tags, assign specimens to them by hand.
- notebook and guide: personal notebook first; publishing a guide
  entry is a deliberate act, public under the author's broadcast name
  (section 2.7). entries persist server-side.
- shared universe traces: pilot presence in a system or on a planet is
  visible to others who are there; encounters are possible, never
  scheduled (section 2.2). a pilot broadcasts a self-chosen name;
  what you call them is yours to assign.
- sub-etha: broadcast transmission with propagation delay, no
  guarantee of receipt or response (section 2.5). direct channels are
  a later slice.
- memorials: free pilots build passive memorial structures that
  persist for other travelers (sections 2.4, 2.8 shape).

explicitly not slice 1: cosmonaut mode, hunger, crafting, food,
flares, death and bodies, shrines proper, repeaters, direct sub-etha
channels, rides. identity, persistence, naming, and the guide are
built so cosmonaut mode is a layer later, not a retrofit.

tech shape for slice 1 (tacitus choice under build authorization, not
a design ruling): web, one go standard-library service serving the
game and a small json api, file-backed store, deterministic client
generation from seed. preview deploy first.

## 7. direction after slice 1 (oz, 2026-12-28)

oz played slice 1: "it feels like a menu." the systems exist but are
operated from panels instead of inhabited. oz's direction: build a
variant that uses noctis core engine features — embodiment and galaxy
— with his additions on top (sections 2.2–2.9), rather than deepening
the menu version. slice 1 stands as the systems prototype.

base evaluation (tacitus, 2026-12-28) is recorded in the side chat;
the shape under consideration is an existing modern noctis engine
with oz's layer as overlay + api. license posture: noctis iv source
is public under the WTOF Public License (redistribute free, changes
reserved to copyright-holder authorization); community ports operate
on credit-and-welcome practice, ce and nice try obtained ghignola's
blessing by asking. oz, on the license: "lol license" — facts kept,
not treated as a blocker; practical rules are no charging, credit,
no violence (section 2.3, no death for dinner), stay inside the
ideology.

oz, same day: browser-native is the right lane; the variant is a
browser-native thing ultimately. base evaluation (tacitus, three
lanes, 2026-12-28):

- noctis iv om (c++20 → wasm): only viable browser base today.
  complete embodiment loop, deterministic feltyrion galaxy, modular
  seams, static wasm hosting beside the slice-1 go api. oz's layer
  grafts as js/dom overlay + api; naming stays in the overlay store
  keyed by body id, never written into the canonical starmap.
  caveats: no touch layer (mobile work owed), critter identity and
  in-world memorials need engine-side exposure, 320×200 indexed
  framebuffer aesthetic is inherited as-is.
- nice try (typescript ce reimplementation): ideal graft surface,
  source unpublished. one email to its author asking about source
  release is the highest-leverage parallel move.
- system reset (godot): real embodiment, desktop-first
  (double-precision forward+); web export is a research spike.
  ruled out by browser-native direction.
- noctis-iv-lr (c++/raylib): feltyrion-compatible, emscripten path
  exists but web is not maintainer's goal and surface embodiment is
  the unfinished part. om already builds on this lineage.
- noctis iv plus / drifter: reference only / experiment, not bases.

recommended shape (tacitus, unratified until oz picks): om engine +
overlay/api layer, slice 2 = embodiment with presence, naming,
notebook/guide, sub-etha carried over; taxonomy critter identity and
touch layer as named work inside the slice. email to nice try's
author in parallel; if source releases, re-evaluate before deep
grafting.

## 8. slice 2: embodied rebuild from scratch (spec, 2026-12-28)

oz, 2026-12-28: rebuilding from scratch started slightly joking,
then decided for real later the same morning. deciding factor:
having a touch layer is important, and the browser bases either
lack one (om) or are unpublished (nice try). browser-native stands.
the original noctis source is available and is used as a reference
implementation — read for algorithms, generation shape, and
behavior — while the engine itself is written from scratch. the
om-base variant (section 7) is superseded. the modern-port bases evaluated
in section 7 are reference material only; no fork, no inherited
engine, no feltyrion galaxy. what carries over from slice 1 is the
systems layer and its data shapes (naming, taxonomy, notebook,
guide, sub-etha, presence, memorials) and the go api. what is new is
embodiment: the player is somewhere, in a ship, then in a capsule,
then standing on terrain, and every system is reached from inside
that. this section is tacitus's spec draft under oz's direction;
choices marked "ratify" need oz's word before build, everything else
is buildable as written once oz says go.

### 8.1 the loop, minute to minute

1. wake in the ship. first-person, small cabin: a window, a
   terminal, a chart. you can look around and walk the few steps the
   cabin allows. the terminal is where notebook, guide, and sub-etha
   live — diegetic, walked up to, not a tab bar.
2. chart: the galaxy as a place, not a list. stars around you in
   three dimensions, your position marked, nearby systems reachable.
   selecting a star is pointing at it, in the chart or through the
   window. travel is a drive sequence: alignment, the long bright
   tunnel, arrival. seconds, not minutes — the emptiness is in the
   distances between decisions, not in waiting bars.
3. in-system: fly the ship. planets are bodies you approach, orbit,
   and read from outside — color, weather bands, rings, moons.
   landing is choosing a spot on the surface you can see, then the
   capsule ride down through the sky.
4. surface: first-person walking on generated terrain. flora,
   critters moving and grazing and fleeing, weather, day cycle,
   other pilots if any are there, memorials standing where someone
   built them. observe by looking: center a critter, hold focus,
   cues accumulate. name it from the notebook. build a memorial
   where you stand.
5. return: capsule up, ship, chart, onward. the guide entry you
   publish about the place is written at the terminal, after.

no objectives, no quest markers, no minimap with icons. the chart
shows stars; the notebook shows what you have named; the guide shows
what others chose to publish. nothing resolves automatically
(section 2.9), including navigation: a guide entry naming a star
does not put a marker on it unless you put one there.

### 8.2 galaxy and generation

- deterministic from seed, generated on demand, identical for every
  pilot. no server-side galaxy state; the server holds only what
  players made (guide, memorials, transmissions, presence).
- sector grid: space divided into cubic sectors; each sector's stars
  derive from a hash of seed + sector coordinates. the galaxy is
  effectively unbounded in extent but sparse — most sectors empty,
  star density falling off from a galactic plane and core so there
  is a shape to be lost in. (ratify: unbounded sectors vs slice 1's
  fixed 260-star disc. tacitus recommendation: sectors, with a
  shared start region so early encounters are possible, section
  3.3.)
- every entity has a stable deterministic identity: star id from
  sector + index, planet id from star + index, critter specimen id
  from planet + species signature + spawn index, flora likewise.
  identity is what naming keys on; it survives regeneration, reload,
  and another pilot arriving years later.
- systems: 1–9 planets, kinds spanning rocky, verdant, ocean,
  desert, frozen, giant, plus moons and rings as decoration with
  identity (nameable, not landable in slice 2).
- planets: radius, gravity, day length, atmosphere, temperature
  band, weather pattern, palette, terrain seed, flora/fauna trait
  soup (section 2.9). traits drive visuals and behavior; the player
  sees cues, never trait fields.
- surface: heightfield terrain generated in chunks around the
  landing point, deterministic per planet + coordinates, so two
  pilots landing at the same spot stand on the same ground and a
  memorial's coordinates mean the same place for everyone.
  landing anywhere is allowed; terrain difficulty is the only gate.

### 8.3 rendering and feel

- webgl, one canvas, full-window. low-poly flat-shaded geometry,
  vertex color, fog, a big sky. noctis's look is the reference, not
  the spec: our own palette, our own silhouettes.
- render at reduced internal resolution and upscale with nearest
  neighbor, adjustable. (ratify: default internal height. tacitus
  recommendation: 270p default, settings for 180/360/native. the
  chunk is the aesthetic; it also buys mobile performance.)
- no texture assets. everything procedural: terrain, flora shapes,
  critter bodies from trait soup (legs, covering pattern drawn as
  stripes/spots/bands/crests — pattern, never color alone, per
  oz's colorblindness), ship interior, memorials, sky, weather
  particles.
- critters are low-poly bodies with procedural gait: leg count and
  body plan from traits, hop/walk/slither cycles, graze/wander/flee
  /approach by temperament. birds or fliers where the soup says so.
- audio: ship hum, wind by planet, capsule and drive sounds,
  generated or synthesized, no audio files. generative planet
  ambience from seed is a later slice; slice 2 ships hum + wind +
  interface ticks, mutable, off until first interaction.
- performance budget: 60fps desktop, 30fps floor on a mid phone at
  390px, terrain chunk generation off the main thread or amortized
  so landing never hitches visibly. if a device cannot hold it, the
  internal resolution drops before anything else does.

### 8.4 controls

- desktop: mouse look (pointer lock in ship and on surface), wasd
  move, shift hurry, e interact/observe-focus, tab or n notebook,
  m chart, esc releases pointer. flight: mouse steers, w/s thrust,
  approach prompts are diegetic (terminal readouts), landing is
  initiated at the terminal or by descending into atmosphere.
- mobile: drag to look, virtual stick to move, tap to interact,
  on-screen buttons for notebook/chart/land/return. touch is a
  first-class input path in the spec, not a port: every verb in
  8.1 must be reachable one-handed at 390px.
- gamepad: nice-to-have, only if it falls out of the input layer
  cheaply. not a slice-2 gate.

### 8.5 systems graft (from slice 1, inhabited)

- naming: observe-focus on any entity — critter, plant, planet,
  star through the window, memorial, pilot — opens its notebook
  card: cues observed so far, your name for it if any, class
  assertions, note field. assign/edit inline. names render in-world
  only for entities you have named, as small labels at close range;
  unnamed things stay unnamed. no floating labels over everything.
- taxonomy: classes defined in the notebook from observed features,
  as slice 1. asserting a specimen is per-specimen, by hand, every
  time (section 2.9). guide taxonomies are read at the terminal;
  identifying a wild critter against one is the player's act, with
  cues and the guide text side by side, no match percentage, no
  verdict from the game.
- notebook/guide: terminal screens in the cabin; notebook also
  reachable on surface (a carried thing, section 2.7). publishing
  is deliberate, public under broadcast name, persists server-side.
  slice-1 guide entries and local notebooks migrate: same api, same
  localstorage keys where shapes match, importer where they do not.
- presence: heartbeat carries mode (ship/system/surface), star id,
  planet id, surface coordinates, heading. other pilots render as
  ships in space and suited figures on surface, broadcast name
  shown only if you have named them or they are broadcasting it —
  what you call them is yours (section 2.9). encounters possible,
  never scheduled. polling first (existing api shape); websocket
  only if polling visibly fails the encounter feel.
- sub-etha: transmit and receive at the terminal. 45s propagation
  floor from slice 1, receipt never guaranteed (section 2.5).
  received transmissions arrive as terminal mail, timestamped,
  no push notification outside the game.
- memorials: built where you stand on surface, inscription chosen
  at build, rendered as a standing structure (shape variants),
  persisted server-side with planet + coordinates. visible to every
  later traveler at that spot. slice 2 memorials are passive
  structures (section 2.4); shrine mechanics are later.
- identity: pilot id + broadcast name as slice 1. identifier
  visibility questions (section 4) stay open; slice 2 does not
  expose a stable codename in-world.

### 8.6 cosmonaut seams (built in, not built)

free mode first stands (section 2.4). slice 2 does not ship hunger,
crafting, food, flares, death, bodies, or shrines. it must not make
them a retrofit:

- flora trait soup includes edibility-relevant traits from day one
  (fruiting, toxicity cues, processing needs), unexposed, so the
  vegetarian food loop (section 2.3, no death for dinner) reads
  existing generation instead of regenerating the galaxy.
- entity identity and coordinates are stable enough for bodies,
  shrines, repeaters, and gardens to persist at places.
- metabolism, inventory, and crafting state have a reserved shape
  in the save/notebook store, empty in free mode.
- free-pilot boundary (section 2.4) is representable in presence
  and api payloads: mode is a field now, even with one value.

### 8.7 tech shape

- client: plain javascript modules, webgl2, no build step, no
  framework. (ratify: three.js vs hand-rolled. tacitus
  recommendation: hand-rolled thin renderer — the scene is
  low-poly flat-shaded procedural geometry, three.js buys little
  and costs a dependency that outlives the aesthetic; revisit if
  the spike says otherwise.)
- generation in a shared module, unit-tested in node like slice 1's
  gen.js: determinism, identity stability, cue non-leakage.
- server: existing go service and api, extended presence payload,
  memorial coordinates. same preview host, same deploy driver,
  socket-activated. slice 1 stays reachable until slice 2 replaces
  it on preview; replacement is a deploy, canonical flip remains
  oz's call.
- offline: api unreachable degrades to solo wandering with local
  notebook, as slice 1. the galaxy never depends on the server.

### 8.8 sub-slices and proof

built in order, each preview-deployed and eyeballed before the next
starts; a sub-slice that does not feel right stops the line.

- 2a engine spike: cabin, window, chart, drive travel, in-system
  flight, planet approach. proof: fly from start region to a chosen
  star and orbit a planet, desktop + 390px, screenshots, fps noted.
  this is where flight feel lives or dies.
- 2b surface: landing anywhere, terrain chunks, flora, critters
  with gait and temperament, weather, day cycle, return capsule.
  proof: land on three planet kinds, walk, critters flee/graze,
  same coordinates = same ground across reloads and pilots.
- 2c systems graft: observe/naming/taxonomy, terminal notebook/
  guide/sub-etha, presence figures, memorials in-world. proof: two
  pilots (two browsers) meet on a surface, name each other
  differently, one builds a memorial the other finds; guide entry
  published and read; sub-etha arrives after delay.
- 2d touch + polish: full one-handed mobile pass, audio, settings
  (resolution, mute, look sensitivity), slice-1 data migration,
  readme/spec updates. proof: whole loop on phone form factor,
  no horizontal overflow, no dead verbs.

tests throughout: generation determinism and identity stability in
node, api tests in go, headless screenshot checks where the browser
route allows, manual eyeball named as owed where it does not.

### 8.9 explicitly not slice 2

cosmonaut mode and everything metabolic, crafting, flares, death
and bodies, shrines and repeaters, direct sub-etha channels, rides,
building beyond memorials, combat of any kind (ever, section 2.3),
canonical flip, final game name, free-mode name. open questions in
section 4 stay open unless this spec closes them by name; it closes
none.

### 8.10 oz eyeball of 2a, 2026-12-28

oz flew 2a and called it a solid first pass. directives:

- mouse locked, the bottom verb buttons are unclickable — every verb
  needs a keyboard bind, discoverable in the hint text.
- direct ship control is a deviation from noctis and he appreciates
  it; keep it.
- travel should replicate the look and feel of noctis itself
  (drive sequence, streaks, ceremony), direct control notwithstanding.
- drive timing is the vastness: wind-up, travel, wind-down, duration
  scaled by distance (oz, same day) — crossing a galaxy should feel
  like crossing a galaxy even with a drive that zooms.
- the cabin has the right feel but is too polished — reads as a room
  in a house, not a ship. de-polish toward a drifter cabin:
  cramped, utilitarian, worn.

### 8.11 cabin styles / visual themes, oz 2026-12-28

- cabin is redecoratable: selectable styles, persisted. changing
  style changes the cabin and the game's overall visual language
  (hud, sky/render tints), presentation only — generation unchanged.
- default: recreation of the original drifter ship style. the
  original was not cramped; spacious, warm, utilitarian, low-res
  pixelated feel kept where possible.
- house room (the polished domestic cabin from first 2a) survives as
  an opt-in style, not the default.
- further styles: clean, video-game-y/arcade, more later. themes are
  data (palette, furniture variant, hud vars, render tints).

standing rule (oz, 2026-12-28): when in doubt, check the original
source and see how it handles it; that is the baseline. deviations
are deliberate and named, not accidental.

### 8.12 interiors, transparency, diegetic settings, source study (oz 2026-12-28)

- cabin styles as shipped are reskins; oz wants actual different
  interior types (layout/furniture/stations differ), not palette swaps.
- transparent walls: an option, as it may be in noctis itself —
  deliberate toggle, not culling accident. walls solid by default.
- settings and everything in noctis are diegetic in-universe
  interactions; direction: move settings into the ship (terminal/
  stations), hud settings panel is scaffolding.
- source study: full pass over original source, findings document
  in docs/ as reference for design alignment going forward.

architecture note (oz, 2026-12-28): original uses loops instead of
states under dos constraints we don't have. contract not mechanism:
include explicit state, things retain state; loops still usable
where they fit. elegance/power from state, not loop-emulation.

### 8.13 ship os / terminal (oz, 2026-12-28)

oz: "it would be cool if eventually we embedded a whole operating system in the game with a terminal you can interface with and control all the elements via a text based interface. that can be the system that can programmatically interface with the guide, allow you to build scripts and stuff on top of it, etc."

direction captured, not slice-2 scope: goesnet terminal grows into a ship os — text interface controlling ship elements (navigation, devices, preferences), programmatic guide access (query/write entries, taxonomy, notebook), user scripts on top. diegetic computing as gameplay: the ship is a computer you live inside. design questions open: language (shell-like? forth-ish? js subset?), persistence of scripts (guide entries? shrine-encoded?), sharing scripts between pilots (dead drops), sandbox limits.

carryable compute (oz, 2026-12-28, much later): portable compute that interfaces with the guide at a distance — notebook/terminal you carry on surface, scriptable like ship os, syncs when back aboard. formalize notion later; seams: identity, guide access scope away from ship, sub-etha relay through carryable.

diegetic everything (oz, 2026-12-28): no pop-in menus. chart navigable from interface it presents (wall panel), not popup chart. shortcut access = holographic projector in place in front of you, or wrist display replicating existing display. work out meaning over time; direction: every ui surface exists in world or on body, shortcuts summon replicas not overlays.
