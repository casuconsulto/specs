# casu-deck core extraction — provenance

- origin 2026-12-27 ~13:59 cst, la.pet chat. la.pet
  parametric slice 1 landed its schema in
  `Laplaya.Core/Pet` (existing pet domain home) and
  snapshot-published (512) instead of module-channel.
  oz: "Why is the schema in the core", then "Scan the
  core for anything else that's a part of anything else
  that needs to be moved out into its individual
  modules as well".
- oz ruling, same chat: "it definitely isn't
  acceptable rent you know I've stressed time and time
  again that we gotta move the things out of the core
  and the fact that they're still stuff in the core I
  mean like honestly at this point the shell core is a
  lot more lightweight anyway because we don't ship the
  whole dot net framework with it. But like yeah still
  separation of concerns. If something is required for
  a specific module then the module should be the
  thing that has ownership of that not anything else.
  If there's something shared between two modules then
  there should probably be a third module that brokers
  it." recorded in AGENTS.md same day.
- audit (read-only, casu-deck main 5e40d38): mechanism
  and inventory in the spec body. partly by design
  historically — dec 20 extractions moved module
  windows out and deliberately kept pure logic in core;
  the audit line is where shared logic became one
  module's brain.
- oz 2026-12-27 ~14:02 cst: "Oh let's do a spec here
  before building into it figure out what you're going
  to move, how you're going to move and if there needs
  to be like a law broker module that can just act as
  a broker between any two generic modules." then:
  "la.broker lol" — name is oz's.
- oz 2026-12-27 ~14:04 cst, broker mechanism: "a
  capabilities thing where a module can register with
  the broker and say what capabilities it wants and
  what capabilities it needs and then the broker can
  match the module up with the necessary module that
  provides those or the ones that need those."
  provides/needs/wants split, continuous matching,
  multiple-provider resolution, and capability graph
  are tacitus's elaboration of oz's mechanism.
- rest of la.broker design (events/absence/lifecycle/
  versioning/primitive packs/observability/grants),
  move method, and order are tacitus's structuring,
  unratified beyond oz's law and the broker concept.
- audit relayed to casu-deck chat 2026-12-27 before
  this spec; spec relay follows. build lanes belong to
  casu-deck chat; la.pet extraction touches la.pet chat
  seams (parametric slices).
- oz 2026-12-27 ~14:04 cst: "for each capability it
  provides or needs it can it also provides a method to
  provide it or receive it or whatever" — capability
  declarations carry provider methods and receiver
  methods; broker routes through them.
- oz 2026-12-27 ~14:04 cst: "or it could even provide
  like an array or a collection of methods to satisfy
  it" — method collections on either side; partial
  satisfaction declarable, broker composes or reports
  partially met.
- oz 2026-12-27 ~14:06 cst: "la.playa should be it's
  own module. the surfaces thing I was talking to you
  about needs to be figured out. and so does the
  supervisor thing whole we're at it" — la.playa
  extraction joins this program (step 9); surfaces spec
  does not exist yet (queue was la.logia gaps ->
  surfaces -> supervisor); supervisor spec exists
  (casu-deck-supervisor.md, 2026-12-26, not built,
  sequencing oz's call).
