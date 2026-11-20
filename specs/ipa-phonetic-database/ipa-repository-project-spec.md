# Project spec — multilingual phonological database

a blueprint for the repository as decided on 19 November 2026. everything in this document is settled unless a section says otherwise. the questions that are still open are collected in one place, near the end.

## Purpose and scope

this project is a general-purpose, multilingual phonological repository: a searchable database of pronunciations and phonological structure, with search and delivery built into the core.

it is not a rhyming dictionary. rhyme is one possible consumer of the repository, not its organizing concept. the same core should be able to serve, without being redesigned for each one:

- rhyming and near-rhyming dictionaries
- multilingual rhyme and code-switch discovery
- alliteration, assonance, and consonance tools
- stress-pattern and meter search
- phonological-neighbourhood search
- pronunciation comparison
- language-learning tools
- lyric and poetic constraint tools

the guiding metaphor is “a code switcher's flipper zero” — an instrument for exploring sound relationships across languages.

the ultimate use case everything serves is a decoder: give the system some notion of a pronunciation, and it maps a cluster of phonemes to discrete words — and to series of words — in a given language, or across languages.

## Design principles

five principles run through every decision below. when a later choice is unclear, these decide it.

- **the database preserves, the consumer judges.** the core guarantees that a result formally satisfies the criteria that produced it. whether it makes sense is the consumer's call. a weird rhyme that satisfies the criteria a priori but sounds wrong a posteriori is the system working as specified, not a failure.
- **completeness over relevance.** the core never hides a match behind a relevance cut. if 3,000 entries match, it returns all 3,000, or the subset the consumer's own schemata asked for.
- **keep everything.** all pronunciation variants are kept, both the verbatim and the normalized form of every transcription are kept, and no source is turned away for quality. loss, where it happens, is recorded, not silent.
- **opinionated, but publicly.** ranking policy is explicit and inspectable: the criteria, their order, and their score components are published, not hidden inside the core.
- **the surface stays stable while the underneath churns.** sources, conventions, and storage may change. the interfaces consumers and users rely on do not change with them.

## Architecture — the two sides

the system has two distinct sides, with two distinct boundaries. they are not the same layer, and they do not share a name.

```text
write side (ingestion)

  sources ──► adapters / normalization ──► database
  CMUdict       one adapter per source       pronunciation
  Wiktionary    verbatim kept, normalized    entries, syllables,
  others        derived, derivation logged   segments

read side (use)

  user input ──► HAL ──► exact IPA ──► decoder ──► database
  any form       one module    a tidy       exact
                 per form      stream       segmentation
```

- the **write side** is where messy source material enters. its boundary is adapters and normalization. there is no HAL on this side.
- the **read side** is where a user or consumer asks for something. its boundary is the HAL, which translates user-provided input into IPA.
- the **database** sits between them. adapters write to it in its canonical terms; the decoder reads from it in those same terms.
- **consumer modules** sit on top of the read side. the core delivers structured results or streams; transforming those results into an application is the consumer's job.

this layering is settled. an earlier provisional stack — sources → HAL → database → decoder-interface — was revisited at the end of the design run and replaced by the two-sided shape above.

## The HAL — the read-side translation layer

HAL stands for hardware abstraction layer, used here in oz's own sense: a **reducer/expander**.

- **reduce:** many messy input forms reduce to one tidy IPA stream.
- **expand:** one tidy IPA request expands into many underlying operations — decoding across languages, feature expansion, and the rest.
- the underneath is allowed to change — new input methods, new languages, revised internals — while the surface presented to the decoder stays the same. that stability is the point of the layer.

### What the HAL does

- it accepts user-provided input in whatever form a registered module understands.
- it translates that input into exact IPA segments.
- it hands only IPA to the decoder. the decoder never sees raw user input.

### How it is built

- the HAL is a **registry of translation modules**, one module per input method.
- modules are tried in registration order; the first module that can handle the input produces the result.
- adding a new input method means adding a module. it never means changing the decoder.
- the first module, and the only one in the first build slice, is **exact IPA passthrough**: input already in IPA passes through untouched, with nothing guessed.

later modules — not yet built, and not part of the first slice — are the places where the other input forms belong: wildcards, feature constraints (“a voiced stop, then a high front vowel”), fuzzy or approximate input, orthography, and audio. each belongs in its own module.

### Confidence

- every translation carries **one confidence value per segment**.
- exact IPA passthrough carries confidence 1.0 throughout, because nothing was guessed.
- a module that guesses must say how sure it is, per segment. without that, a wrong guess would decode confidently into a wrong word, and neither the decoder nor the consumer could tell.

## The database — data model in outline

this is an outline of the shape, not a schema. the canonical data model in detail, and the database technology, are both still open — see the open questions.

### The three tiers

all three levels are stored, linked to each other. they are not alternatives.

| Tier | Role | Status |
| --- | --- | --- |
| Pronunciation entry | the primary record — the answer, the anchor everything else hangs off | primary |
| Syllable | answers what the entry level cannot — rhythm, meter, entries that resist clean segmentation | fallback, derived |
| Segment | one sound, for feature-level work — similarity, inventory comparison | granular analysis only |

- the **entry** carries identity: the word, its language and variety, its source, and its internal structure.
- **syllables** are a derived, revisable analysis under the entry. because they are derived, they do not have to carry identity, and they can be recomputed when the analysis improves without erasing the entry.
- **segments** exist so approximate comparison has something to work on. they are not the organizing unit.

### What an entry must carry

- the word or lexical form, and its language / variety
- the source's transcription **verbatim**, with the convention it was written in
- the **normalized** IPA form, side by side with the verbatim form
- the **derivation** linking the two — how the normalized form was produced from the verbatim one, step by step
- **provenance**: what the source is, where it came from, and which adapter and adapter version produced the entry
- variant information: where a word has more than one pronunciation, each one is its own entry
- structural information as available: ordered segment sequence, stress, and where a source provides it, tone, length, and other prosody

### What an entry does not carry

- **no word frequency.** the database does not care about frequency. a consumer that wants frequency brings its own, as an input to its ranking.
- **no canonical winner.** where sources disagree, no entry is marked as the correct one.
- **no quality judgment.** provenance records what a source is; it does not grade it.

### Representation flow

```text
source transcription
  ──► normalized representation
        ──► parsed phonological structure
              ──► derived analyses and searchable indexes
```

the original source material is preserved at the start of that flow. normalization is distinguished from interpretation, derived analyses can be revised without erasing their inputs, and derived analyses are versioned.

## The decoder

the decoder is the read-side engine that turns an IPA stream into words.

- **input: exact IPA only.** the decoder is a clean, exact segmentation search. anything that is not exact IPA is translated by a HAL module before it reaches the decoder.
- **single-word decode:** return every entry whose normalized pronunciation equals the input segments exactly.
- **stream decode:** tile an IPA stream into word sequences — every way of cutting the stream into entries, each entry matching its slice exactly. a stream with no complete tiling returns no segmentations, not a best-effort partial one.
- **completeness is the contract.** the decoder returns all matches and all tilings. it does not pick a favourite, apply a relevance cut, or read frequency from the database. ordering of raw results is deterministic, which is not the same as ranking.
- **language is a parameter.** a decode can run within one language or across languages; cross-language segmentation is the flipper-zero case the whole design exists to make possible.
- the decoder talks to the storage layer through a narrow interface only. it knows nothing about any particular source, adapter, or HAL module.

ranking segmentations — which tiling a given consumer prefers — does not live in the decoder. it lives in the ranking layer described next.

## Search, delivery, and ranking

### Core responsibilities

the core is responsible for more than storage:

- storing and managing phonological data
- search and retrieval over that data
- delivering structured results or streams, including large result sets — streaming and paging are the core's job, not an afterthought
- exposing its search and ranking behaviour publicly

consumer modules are responsible for everything after delivery: application-specific transformation, composition, interpretation, and presentation.

### Ranking is consumer-defined

- there is a mechanism by which a **consumer defines its own ranking criteria**, in the same spirit as a planner: the framework provides the mechanism and the vocabulary, the judgment is pluggable.
- the core is opinionated in exactly two bounded places: **which conditions it makes rankable**, and **the body of default or example strategies it publishes** for consumers that do not want to define their own.
- score components are returned with results, so a consumer can inspect why something ranked where it did, and can rerank for itself.
- **language-switch pricing is one rankable condition among others** — whether switching languages mid-stream is free, taxed, or rewarded is expressed through ranking, not hard-coded in the decoder. its default value is still open.
- **frequency, where a strategy uses it, is a consumer-supplied prior.** it is passed into the ranking as an input; it is never read from the database.

no ranking formula is selected by this spec. what is settled is the mechanism, where the core's opinion is allowed to live, and that the policy must be public.

## Similarity across languages

a shared transcription system does not by itself settle whether two sounds in different languages are “the same”. the same IPA symbol can stand for different sounds in different languages.

the core therefore compares in **both** ways:

- **identity, for exact matching.** same IPA symbol means same segment. exact queries stay simple and fast.
- **features, for approximate matching.** every segment is also a point in feature space, in the style of PHOIBLE / CLTS feature systems, so sameness can be expressed as distance — “close” as well as “same” or “different”.

approximate work — fuzzy input, cross-language rhyme, near-matches — depends on the feature system. which feature system, and how it is versioned, is still open.

## Sources and normalization

### Admission: open door with provenance

- any source gets in, as long as it says what it is, where it came from, and what convention it uses.
- the database does not judge a source's quality. it records it, and consumers filter by source.
- candidate source families named during design — CMUdict, IPA lexicons and Wiktionary-derived material, PHOIBLE for cross-language inventories and features, CLDF and CLTS for interchange and normalization — are to be evaluated independently. none of them already solves acquisition, normalization, or multilingual comparison on its own. PHOIBLE in particular is an inventory and feature resource, not a word-pronunciation database.

### Disagreement: keep all variants

where sources give different pronunciations for the same word, all variants are kept as separate entries for that word. no resolution, no merging into a single entry with per-segment confidence, and no canonical-plus-alternates structure.

### Normalization: keep both forms

- every entry keeps the source transcription **verbatim** and the **normalized** form, side by side.
- the verbatim form is the ground truth. the normalized form is the queryable one.
- a derivation trail links them, so any normalized form can be traced back to what the source actually said.
- normalization is therefore never silently lossy, even though reduction is lossy by definition.

how sources are acquired, and under what licences, is not decided by this policy — see the open questions.

## Languages

- **English** is first. a working English prototype already exists, and CMUdict is available as its source.
- **German** is second, because oz writes in it the most. it also stresses the system in ways a more regular second language would not: umlauts, consonant clusters, long compound words as segmentation cases, and different stress patterns.
- further languages are added by adding sources and adapters on the write side, and inventories on the read side. no layer above the adapters should need to change for a new language.

## Milestone — round-trip recall

the first milestone is a property, not a demo:

> submit a given thing to the system, and the original submission must be amongst the candidates in the response.

- it is measured as **recall over a test set** of submissions, not as one successful example.
- “amongst the candidates” means **membership in the returned set, not top rank** — which is the completeness contract and the consumer-defined ranking decision, applied.
- it tests the whole chain at once: ingestion, storage, search, delivery, and decoding. if the original does not come back, something in the chain lost it, and the failure localizes the problem.
- it is also where the keep-everything policies pay off: if normalization had destroyed the verbatim form, or variants had been deduplicated away, the original could not come back.

an earlier proposal — a two-language, one-stream decode as the first milestone — is superseded by this one. cross-language decoding remains the direction; it is proved after the round trip works in one language, and then across English and German.

## Build plan

### Slice 1 — thin end-to-end slice, English only

the first build proves the whole chain before any second language or second input method arrives:

1. one source — CMUdict — through its adapter, with provenance, both forms, and derivation recorded.
2. entries stored through the storage interface, with syllables and segments derived and linked.
3. a HAL with exactly one module: exact-IPA passthrough.
4. a decoder doing exact decode and exact stream segmentation, returning everything.
5. the round-trip recall test run over a set of words.

the slice lives in `~/workspace/ipa-repo/`, separate from v1.

### Slice 2 — German

once the English slice recalls: a German source through its own adapter, a German inventory for the HAL, and the same round-trip test extended across both languages, including streams that switch language mid-way.

### Later, in no settled order

- further HAL modules: wildcards, feature constraints, fuzzy input, orthography, audio
- feature-based approximate search, once the feature system is chosen
- published default ranking strategies, and the consumer ranking interface in full
- further languages and sources

## What v1 is and is not

v1, in `~/workspace/ipa/`, is an English-only prototype over CMUdict: 135,166 pronunciations, a pattern query language, and rhyme, slant, and assonance searches. a play space was built over it so it can be played with directly.

- v1 proves query mechanics and a derived-column approach. it does not prove the repository: it has no multilingual data, no source adapters, no HAL, no ranking policy, no derivation trail, and its schema bakes in English assumptions.
- **v1 stays a standalone toy.** it does not grow into the repository. the repository starts clean, with the HAL defined first; v1's lessons carry over, its code mostly does not.

## Open questions

everything else in this spec is decided. these five are not:

| Question | Why it is open |
| --- | --- |
| Canonical data model in detail | the outline above is settled; the full schema follows from it and has not been written |
| Database technology | a relational core with Postgres / JSONB was floated, never settled; the first slice uses a thin storage interface so the choice can be made later without rewriting the rest |
| Feature system and its versioning | approximate matching depends on it; PHOIBLE / CLTS-style systems are the direction, no system has been chosen |
| Language-switch pricing default | the mechanism is settled — it is a rankable condition — but no default value has been picked |
| Source acquisition and licensing | admission is settled — open door with provenance — but how each source is obtained, and under what licence, has not been decided |

## Decision index

| Decision | Settled as |
| --- | --- |
| Layering | two sides: sources → adapters / normalization → database on the write side; user input → HAL → IPA → decoder → database on the read side |
| HAL | the read-side translation layer; a reducer / expander; a registry of modules, one per input method |
| Decoder input | exact IPA only; all other input forms are HAL modules |
| Ranking | consumer-defined, through a published mechanism; the core publishes rankable conditions and default / example strategies |
| Frequency | not stored in the core; a consumer-supplied prior, passed into ranking |
| Result contract | completeness over relevance; all matches returned, or a consumer-structured subset |
| Primary unit | all three tiers stored and linked; entry primary, syllable fallback, segment for granular analysis |
| Similarity | both — IPA identity for exact, feature vectors for approximate |
| Source admission | open door with provenance |
| Source disagreement | keep all variants as separate entries |
| Normalization | keep both forms — verbatim and normalized — linked by a derivation |
| First languages | English, then German |
| First milestone | round-trip recall over a test set — membership, not rank |
| First build | thin end-to-end slice: English, CMUdict, HAL passthrough only, decoder, recall test |
| v1 | stays a standalone English toy; the repository starts clean |
