# living wiki + essay builder — spec draft v0.1

status: discussion scaffold, 2026-12-17. not a build authorization.
settled items are oz's calls, dated. everything else is tacitus proposal
until oz ratifies it.

## what this is

the living wiki is a structured knowledge substrate about oz and his work.
first and foremost it is structured rag for llms; second, a public resource
humans can browse sensibly. patterned on Karpathy's llm wiki concept:
raw sources in, compiled structured pages maintained over time, index-first
navigation. oz's variant adds the dual audience and a provenance layer.

the essay builder is a compiler over the wiki. given a manifest (the build
recipe), it uses aspects of the living wiki to produce structured artifacts
as output: piece, provenance rider, research appendix, citations.
(oz, 2026-12-17 22:19 cst)

lineage (oz, 2026-12-17 22:18 cst): local project on his macbook, moved to
Notion, stayed until his Perplexity pro sub was killed, moved to Drive so
Gemini could build it, Drive access broke, now moving elsewhere. the
migration chain is a design constraint: the next home must be boring,
portable, and oz's, readable without any vendor's ai attached.

## settled

- ai provenance rider is a hard requirement for all public ai-collaborative
  output, granular, no venue exceptions (oz, 2026-12-17).
- manifest is a sidecar file, and is the provenance record itself, not just
  the rider's source. rider is one rendering of it.
- participants generalize (any human/ai collaborator), with privileged
  oz/tacitus keys as sugar over the general form.
- publish path appends the rendered rider, but presents it for review
  before building the full artifact.
- essay builder: one manifest points to an outline skeleton and per-section
  manifests/files; sections swappable; cross-references carried in manifests
  and validated; annotations/footnotes part of the model; driver renders,
  lints, dry-runs, distributes.
- manifests all the way down: a section entry points to another manifest
  listing its parts, citations, interlinking, dependencies. floor is leaf
  files.
- manifests may be programmatic (Hyperlane-style lua) and the driver is
  format-agnostic: yaml/json/xml/lua all follow the same spec.
- research + discourse structure: documentation of research done and a
  discourse structure for provenance, per section and/or overarching.
  "i don't want to capture everything but i kind of want to capture
  everything" — mostly to prove provenance publicly and to reuse research
  in the next piece; not losing work is secondary (oz, 2026-12-17 21:31).
- central research registry and discourse registry, topics tracked and
  associated to entries, wiki-type, tied into the living wiki
  (oz, 2026-12-17 22:13).
- substrate: files + git as truth, database for indexing
  (oz, 2026-12-17 22:27, after retracting a tapped central-database option).
- migration: clean schema, migrate existing corpus in passes from a legacy
  branch, because oz may not want everything from the old structure.
  promotion is editorial selection, not completeness (oz, 2026-12-17 22:28).
- first exclusion: night packets and topic queues don't really matter,
  mostly irrelevant now; do not migrate the system/queue. individual
  pieces only if separately promoted (oz, 2026-12-17 22:30).

## proposed architecture (tacitus, unratified)

three layers:

1. **wiki files (truth)** — one file per node/entry in git. markdown body
   for humans, structured header for machines. stable path-independent ids.
2. **index database (disposable)** — built from files; topics, relations,
   backlinks, full-text, research/discourse graph queries. delete and
   rebuild loses nothing. any fact that exists only in the index is a bug.
3. **renderings** — public wiki site, llm-facing index/summaries at
   multiple resolutions, essay artifacts. all generated, none authoritative.

### two overlays, not one taxonomy

- **entry kinds** (the wiki proper): topic, hypothesis, motif, note,
  creative, identity, technomancy, tarot, method, raw-source, piece.
  old branches are candidates, not commitments; kinds can be renamed,
  merged, dropped.
- **research/discourse overlay** attaching to entries and topics:
  source, claim, position, question, decision, exclusion.
  - source: external thing, canonical reference, locator, accessed and
    last-verified dates.
  - claim: falsifiable. evidence is an edge source -> claim carrying
    locator and stance (supports / contradicts / contextualizes).
  - position: interpretive read, attributed. not a claim with a confidence
    score. hypotheses and motifs are positions at different formalization
    levels — the old overview's separation (observation / motif /
    interpretation / formalization / speculative extension) is the
    discourse model.
  - question: unresolved, first-class.
  - decision: a pick between positions, or to include/exclude, with reason.
  - exclusion: considered and not used, with reason. the honesty node.
    also covers dropped legacy structure, so nothing gets re-imported
    out of completeness instinct.

### node header (every node)

id, type/kind, title, summary, visibility (public / internal / private),
status, topics[], relations[] (typed, declared once, reverse derived),
provenance (origin, genesis: oz / tacitus / joint / external / legacy
pointer), created/updated. free-text fields wherever judgment lives;
structure wherever verification lives.

### topics

entities, not tags: aliases, parent/related, status, visibility, curated
summary. entries associate many-to-many with a role (about, evidence-for,
contested-in, ...). topic page is a view: curated prose on top, generated
research/discourse/pieces below. topic creation gated; orphan and
alias-merge lint against tag swamp.

### manifest + builder

- spec defines a resolved manifest ir; yaml/json/xml/lua are loaders into
  it. validation, lint, render run on the ir, never the source format.
- programmatic manifests sandboxed: no io/network, deterministic.
  resolved ir is stamped into the build record as evidence.
- manifest owns the artifact: wiki slice drawn on, outline, sections,
  voice, participants/provenance, piece-specific decisions/exclusions.
  wiki owns the knowledge referenced.
- publish pins node id + git commit for every referenced node, so the
  artifact stays reproducible while the wiki keeps living.
- rider renders everywhere, full and granular. research appendix is a
  per-venue rendering target: canonical blog gets the linked appendix,
  mirrors get rider + link back. private nodes never render, and are not
  counted publicly.
- artifact feeds back into the wiki as a creative/piece entry plus its
  decision/exclusion nodes — by reviewed promotion only, never auto-ingest.
  the wiki must not cite its own outputs as evidence.
- driver verbs: lint, render, dry-run, review, publish (records venue
  url + date back into the manifest).

### lint (conventions, enforced)

dangling references; duplicate ids; orphan topics; private nodes reachable
from public renderings; claims with no evidence edge; stale last-verified;
manifest references to unpinned or missing nodes; exclusion nodes with no
reason.

### migration passes (candidate pools, not commitments)

0. legacy freeze: corpus as-is, hashed, per-branch source provenance.
   locked/private branches stay locked.
1. schema core + seed topics; overview/conventions become the schema doc;
   crosswalks becomes typed edges.
2. hypotheses + motifs.
3. raw sources + essays/creative.
4. long tail (notes, identity, technomancy, tarot, journal) — per-branch
   visibility decisions; some may stay private-tier or never come over.

promotion gate: stable id, type, visibility, summary, topics, relations,
origin/provenance, status, legacy pointer preserved. can't fill honestly
= stays legacy. success is not percent migrated.

excluded: night packets system, topic queue system.

### proof slice

one topic end-to-end: files -> index -> wiki topic page -> essay manifest
referencing it -> rendered artifact + rider pinning node id + commit.
if that loop works, the rest is passes.

## open questions

- repo: new repo name/home; public or private (visibility tiers suggest
  private repo, public rendering; unratified).
- node file format: markdown + yaml header vs sidecar manifest per node.
- id scheme: slug vs opaque; slug readability vs rename safety.
- loader scope v1: yaml + json + lua, xml later? depth cap on nested
  manifests (piece -> section -> part) vs unbounded.
- solo pieces (no ai collaboration): render nothing vs one-line note.
- memory/anecdote as its own node type vs source kind.
- which old branches besides night packets don't come over.
- public wiki face: replace wiki.casuconsulto.click rendering, or new face
  beside it.
