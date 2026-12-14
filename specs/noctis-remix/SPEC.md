# noctis remix (working title) — spec v0

spec v0, captured 2026-12-14 ~12:50 cst from the design riff in main
chat, 12:36–12:50 cst, on oz's word: "capture it as a spec."

status: design capture only. no implementation was authorized or started.
oz wants to build this someday; today the design gets written down before
it evaporates. attributions matter throughout: oz's decisions are marked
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
- the mode's name is not settled ("hardcore" and "survival" both appear
  in oz's messages; see open questions).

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
both modes share one universe and one guide. oz did not answer that.
it is an open question (section 4), not a decision.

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
when its pilot dies. oz moved to the dead-pilots design; unanswered.
open question, section 4.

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
oz did not answer. open question, section 4.

### 3.11 tech shape (proposal only)

tacitus suggested, in passing: web, three.js, deterministic procedural
generation from seed, a guide API on the existing box, a space on
casuconsulto.click that can simply be linked to people. none of this was
discussed, let alone decided. it is recorded only so the suggestion is
not lost. platform, engine, and server shape are open questions.

## 4. open questions

- final name. "noctis remix" is a working title only.
- do survival mode and traditional mode share one universe and one
  guide, or are they separate? tacitus proposed shared; oz did not
  answer.
- survival mode's name: "hardcore," "survival," or something else.
- after death, can the new pilot claim the old name by proving the
  handshake, or is a name retired when its pilot dies?
- identity and handshake mechanics in detail: what a handshake is made
  of (phrase, shared memory, named planet), and what the game itself
  verifies versus what players judge socially.
- shrine repeater maintenance: do repeaters and other built nodes decay
  or need tending, or relay forever once built?
- body decay rate, and what exactly is lost at each stage of decay.
- looting rules: supplies, routing tables, guide contents. permitted,
  punished, or purely social?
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
