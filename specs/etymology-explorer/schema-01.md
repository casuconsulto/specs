# etymology explorer — schema 01

## the rule

one database, one source of truth. three view engines read the same file, they do not invent their own data.

- force graph: whole structure at a glance
- 2d dasher-inspired: journey, zoom through time
- 3d waypoint spheres: spatial, proximity, walking through history

no view stores its own nodes or edges. layout is view state, never database state. no x, y, z in the database. a view computes positions from the graph, it does not read them from the file.

## file

`data.json`, one file for now. schema version `1`.

```json
{
  "schema_version": "1",
  "meta": {
    "name": "etymology explorer",
    "updated": "2026-12-06",
    "note": "hand-curated seed. uncertainty is first-class, not a footnote."
  },
  "languages": [ { "id": "en", "name": "English", "family": "germanic", "reconstructed": false } ],
  "families": [ { "id": "bher-1", "root_id": "pie-bher-1", "name": "*bʰer- (1)", "gloss": "to carry, also to bear children" } ],
  "nodes": [ { "id": "...", "form": "...", "display": "...", "language": "en", "gloss": "...", "attested": true, "kind": "word", "period": "...", "family_id": "bher-1", "frequency": 3, "variants": [], "note": "...", "sources": [] } ],
  "edges": [ { "id": "...", "from": "...", "to": "...", "type": "inherited", "confidence": "attested", "note": "...", "sources": [] } ]
}
```

## languages

a language is an entry in `languages`, not a free-text string on a node. this is what lets views colour by family without guessing.

- `id`: short stable code, e.g. `pie`, `pgmc`, `en`, `la`, `grc`, `sa`, `ang` for old english, `frm` for old french
- `name`: display name, e.g. `English`, `Latin`, `Proto-Germanic`
- `family`: broad family for colouring and grouping, e.g. `germanic`, `italic`, `hellenic`, `indo-aryan`, `indo-european`
- `reconstructed`: true if the language itself is reconstructed, e.g. `pie`, `pgmc`. false for attested languages.
- `period`: free text when useful, e.g. `c. 450–1100`, optional

a node must reference a language id that exists in this table. a new language is added here first, then used.

## families

a family is a cluster, usually one root and everything that grew from it.

- `id`: stable slug, e.g. `bher-1`, `bherH-brown`
- `root_id`: the node id of the most primitive root in the family. must exist in `nodes`.
- `name`: display name, e.g. `*bʰer- (1)`
- `gloss`: short meaning of the root
- `status`: `curated` | `imported`. `curated` means hand-built and hand-checked, family by family, as in the first three families (`bher-1`, `bherH-brown`, `genh1`). `imported` means built in a bulk batch from Etymonline PIE root pages and Wiktionary PIE reconstruction pages, with no hand-checking by oz required. imported families are messy on purpose: move fast, get the stuff in, sort it out as we go.
- `note`: optional, why this family is together, what is contested about it

imported families follow the same node / edge rules as curated ones, with two defaults that must be honoured:

- edge confidence is `probable` by default unless a source actually says the link is attested. do not upgrade an imported edge to `attested` on a guess.
- no hand-check is required to merge an imported family. the validator checks shape only (ids exist, no orphans, no self-edges, values from the lists). truth-checking happens later, in the open, by flagging / fixing, not by gating the import.
- views must be able to filter by `status`, so a reader can look at only the curated families, or at everything with the imported badge on it. an imported guess must never look as solid as a hand-checked one.

a node has one `family_id`. the trap case is the proof: `bear (n.)` is in `bherH-brown`, not in `bher-1`, even though it spells the same as `bear (v.)`. no edge connects the two families.

a node can be in only one family in v1. if a word genuinely belongs to two families, that is a v2 question, not a reason to duplicate the node.

## nodes

every form is its own node, even homonyms. `bear (v.)` and `bear (n.)` are two nodes, not one word with two meanings.

required fields:

- `id`: stable slug, lowercase, hyphens. e.g. `en-bear-v`, `pie-bher-1`, `lat-ferre`. never change an id once it is used by an edge.
- `form`: as written, e.g. `bear`, `*bʰer-`, `ferre`. reconstructed forms carry `*` here.
- `display`: what a view shows as the label, e.g. `bear (v.)`, `bear (n.)`, `*bʰer-`. this is the disambiguator for homonyms.
- `language`: a language id from the table above.
- `gloss`: short meaning, one line, e.g. `to carry, to bear children`. exception, added for the etymwn derived-forms import (2026-12-06): an imported derived form may have `gloss: ""` (empty). etymwn gives a form and a link, not a meaning, and inventing a meaning would be worse than leaving it blank. an empty gloss is only allowed when the node is an etymwn derived import, marked by `note: "etymwn derived form, imported, unreviewed"` and a source named `Etymological WordNet (Wiktionary)`. the validator enforces that pairing.
- `attested`: true / false. reconstructed forms are false.
- `kind`: `root` | `form` | `word` | `affix`
  - `root`: the most primitive form in a family, e.g. `*bʰer-`
  - `form`: an intermediate form, e.g. `*beraną`, `ferre`, `pherein`
  - `word`: a modern or attested word, e.g. `bear`, `transfer`, `metaphor`
  - `affix`: a prefix or suffix that is itself a node, e.g. `trans-`, `prae-`. v1 has no affix nodes yet, the kind exists so compounds can be modelled later without a schema change.
- `family_id`: a family id from the table above.
- `note`: one or two sentences, plain language. what this form is, and what is uncertain about it, if anything.

optional fields:

- `period`: when known, free text, e.g. `old english`, `14c.`, `reconstructed`. do not invent a date to fill this in.
- `frequency`: 1 | 2 | 3. 1 = rare / specialist, 2 = familiar, 3 = common. views use this for node size. if unknown, omit it, do not guess.
- `variants`: list of alternative transcriptions, e.g. `["*bher-"]` for `*bʰer-`. records a spelling difference, does not create a new node.
- `ipa`: pronunciation, when known. omit if unknown.
- `sources`: list of source objects, see below. a node can have its own sources, separate from its edges.

rules:

- ids are unique across all nodes.
- `form` may repeat, `display` should not repeat within a language without a disambiguator in parentheses.
- `attested: false` and a form without `*` is an error. reconstructed forms are marked.
- `kind: root` nodes should be the `root_id` of their family, unless a family has no single root, in which case say so in the family note.

## edges

edges are the etymology. a node can have more than one parent. a compound has two. a borrowing jumps languages. the graph is a directed graph, not a tree.

required fields:

- `id`: stable, derived from its endpoints, e.g. `pie-bher-1--pgmc-berana`. if a second edge ever connects the same two nodes with a different type, add a suffix, e.g. `--2`.
- `from`: parent node id. must exist in `nodes`.
- `to`: child node id. must exist in `nodes`. `from` and `to` must not be the same node.
- `type`: `inherited` | `borrowed` | `derived` | `compound` | `cognate`
  - `inherited`: passed down within a language family, e.g. `*bʰer-` → `*beraną`
  - `borrowed`: taken from another language, e.g. Latin `ferre` → English `transfer`
  - `derived`: formed inside a language from a parent form, e.g. `*beraną` → `birth`
  - `compound`: one component of a compound word. a compound word has two `compound` edges, one per component.
  - `cognate`: siblings that share a parent but do not derive from each other, e.g. Sanskrit `bharati` next to Latin `ferre`. use this for width without inventing a parent link. a `cognate` edge is not a derivation, views must not draw it as one.
- `confidence`: `attested` | `reconstructed` | `probable` | `disputed` | `folk`
  - `attested`: the derivation is directly evidenced
  - `reconstructed`: the link is inferred through a reconstructed intermediate
  - `probable`: likely, not certain
  - `disputed`: sources disagree, the edge is kept, the disagreement is in the note
  - `folk`: folk etymology, kept only when it is itself interesting, and labelled as such
- `note`: why we think this link exists, and what is uncertain about it. for `disputed`, name the disagreement. for `probable`, say what is missing.

optional fields:

- `sources`: list of source objects, see below. an edge should have at least one source, unless it is a purely structural `cognate` edge, in which case the note says so.

rules:

- no duplicate edges with the same `from`, `to`, and `type`.
- a `cognate` edge must not be the only path that makes two words look related. if they share a parent, the parent edges are the relation.
- `confidence: disputed` does not delete the edge. the graph shows the disagreement, it does not pick a winner.

## sources

a source is an object, not a string, so views can link it and users can check it.

```json
{ "name": "Etymonline *bher-", "url": "https://www.etymonline.com/word/*bher-" }
```

- `name`: short, human readable, e.g. `Etymonline *bher-`, `Wiktionary: bear`
- `url`: when there is one. omit if there is none, do not invent one.

a source on a node says where the form / gloss comes from. a source on an edge says where the link comes from. they are different claims, keep them separate.

## visual language, derived from the schema, not stored in it

views derive all of this from the fields above. nothing here is stored per view.

- solid edge: `confidence: attested`
- dashed edge: `confidence: reconstructed`
- dotted edge: `confidence: probable` or `disputed`
- faded node + `*`: `attested: false`
- node colour: `languages[].family`
- node size: `frequency`, 1–3, or a default if omitted
- separate cluster: different `family_id`, no edge between families

if a view needs a visual channel that cannot be derived from these fields, that is a schema gap, not a view hack. add a field, do not hard-code it in the view.

## validation, v1

a file is valid if:

1. `schema_version` is `"1"`.
2. every node id is unique, every edge id is unique.
3. every node `language` exists in `languages`, every node `family_id` exists in `families`.
4. every edge `from` and `to` exists in `nodes`.
5. every family `root_id` exists in `nodes`, and that node has `kind: root`.
6. every `type` and `confidence` value is from the lists above.
7. every `attested: false` node has a form starting with `*`.
8. no edge has `from == to`.
9. every family has a `status` of `curated` or `imported`. families without a status are invalid; the existing three families (`bher-1`, `bherH-brown`, `genh1`) are `curated`.
10. every node has a string `gloss`; an empty gloss is only allowed for an etymwn derived import (note exactly `"etymwn derived form, imported, unreviewed"`).

a validator script lives alongside the data and is run before any view is rebuilt. a view must not silently drop an invalid edge, it must fail loudly, so bad data does not become a quiet gap in the graph.

## what is not in v1

- no x, y, z, no layout, no view-specific fields.
- no dates as numbers. `period` is free text in v1. a date range is a v2 question.
- no user notes, no ratings, no comments.
- no import format. Wiktionary / Etymonline import is a separate decision, after the seed proves the model.
- no multiple families per node. see families above.

## seed data in this schema

`data.json` in this folder is family 01, `*bʰer- (1)`, converted to this schema and validated: 26 nodes, 24 edges total, in 2 families. the main family `bher-1` has 24 nodes and 23 edges, the trap family `bherH-brown` has 2 nodes and 1 edge, with no edge between the families. draft 01 said 25 nodes, that was a miscount, the file is 26.

## bulk batch 01, 2026-12-06

messy on purpose, no hand-checking by oz. 10 new families, all `status: imported`, built in parallel from Etymonline PIE root pages and Wiktionary PIE reconstruction pages (etymological wordnet was checked and rejected as a PIE source: almost no PIE roots, only 6 p_ine entries, it stops at attested languages). fragments in `import/`, merge script `import/merge-batch-01.py`.

after the batch: **338 nodes, 325 edges, 13 families, 10 languages**, `validate.py` passes. curated: 3 families (`bher-1`, `bherH-brown`, `genh1`). imported: `ped`, `bhel`, `deh3`, `man`, `swep`, `kwetwores`, `h2wes`, `mer`, `spek`, `wegh`.

swaps in the batch: `*ǵʰes-` → `*man- (2)` "hand" (Etymonline's *ghes- list is only the chiro- cluster); `*h₁es-` "to be" → `*swep-` "to sleep" (to be is suppletive, three unrelated roots). `*h₂wes-` was kept, no swap to `*leuk-`. new languages added by the batch: Old Norse (`non`), Gothic (`got`), Hittite (`hit`).

## etymwn derived-forms import 01, 2026-12-06

messy route, no hand-checking by oz. etymwn is bad for PIE roots but
good for latin and english derived forms, so this pass imports only
that direction: `rel:has_derived_form` / `rel:etymological_origin_of`,
parents already in `data.json`, children only eng (`en`) and lat (`la`).
script `import/import-etymwn-derived.py`, log
`import/etymwn-derived-01.md`.

after the import: **1,814 nodes, 1,811 edges, 13 families, 10 languages**
(before: 338 / 325). merged 1,476 new nodes (en 1,165, la 311) and
1,486 new edges, all type `derived`, confidence `probable`, note
"etymwn derived form, imported, unreviewed". raw 3,200, pruned 1,498
after single-word/lowercase, inflection (353 dropped) and per-parent
cap-40 (293 dropped) filters. the ambiguous parent `bear` (verb vs
animal) was skipped entirely to protect the trap family, and 4
cross-family edges were skipped. new nodes have `gloss: ""` — etymwn
gives a form and a link, not a meaning; validator rule 10 allows an
empty gloss only for these nodes.

## bulk batch 02, 2026-12-06

messy on purpose, no hand-checking by oz. 10 new families, all `status: imported`, built in parallel from Etymonline PIE root pages and Wiktionary PIE reconstruction pages. fragments in `import/`, merge script `import/merge-batch-02.py`.

after the batch: **2,096 nodes, 2,083 edges, 23 families, 11 languages**, `validate.py` passes (before: 1,814 / 1,811 / 13 / 10). added 282 nodes, 272 edges. new families: `leuk`, `dheh1`, `sekw`, `gwem`, `bhuh`, `dhghem`, `h2ent`, `h1ei`, `nebh`, `gwhen`. new language: Proto-Italic (`pit`).

swaps in the batch: `*h₃neh₂-` "to swim" → `*nebh-` "cloud" (the swim root has almost no English leaves — English swim is from *swem(bʰ)-, not *h₃neh₂-). no other swaps: *h₂ekʷ-, *kʷel-, *gʷʰer-, *teuḱ- fallbacks were not needed.

one merge fix: `en-become` was claimed by both `bhuh` (be- + cuman) and `gwem` (be- + come); `gwem` keeps it, since the cuman half is *gʷem- "come" and the bhuh be- prefix link was already disputed. the bhuh fragment lost one node and one edge at merge (28 nodes, 27 edges). this is the first cross-fragment collision in the batches — the etymwn derived-forms import means common English words increasingly already exist in another family, and the rule is: skip, do not duplicate, do not reassign.

## gloss fill 01, 2026-12-07

oz found words with no meaning in pieces mode (e.g. vexation) and
asked for them to be filled. the 1,476 empty-gloss nodes were all
etymwn derived forms — etymwn gives a form and a link, not a
meaning, and none had been invented. script
`import/fill-glosses.py`, cache `import/gloss-fill-cache.json`,
results `import/gloss-fill-01-results.json`. source: Wiktionary
REST definition API, first / most common sense only, one line.
nothing invented: no entry or no definition means the gloss stays
`""`. the etymwn source is kept on every node, a Wiktionary source
is added next to it, the note stays "etymwn derived form, imported,
unreviewed".

- piece-using words first (targets of component edges): **566
  filled, 3 blank** (2 no Wiktionary entry, 1 no definition).
- remaining empty-gloss nodes: **843 filled, 64 blank**
  (36 no entry, 28 no definition).
- total: **1,409 filled, 67 left blank** out of 1,476.
  empty gloss is now 67 nodes, down from 1,476.
- e.g. vexation: "The action of vexing, annoying, or irritating
  someone or something; an instance of this."
- the 67 left blank are mostly hyphenated compounds and
  latin genitive plurals with no Wiktionary entry (strawberry-blond,
  dishwater-blonde, peroxide-blond, wheel-barrow, sack-barrow,
  four-star, *-blond(e)* in general; latin *-arum* forms like
  immortalarum, mortalarum, pedalarum, quadrimanus, somniosus,
  vialis). they are pruning candidates, not deleted in this pass.
- fixes during the run: first version crashed mid-run on a cache
  race (dict mutated during dump, torn cache file — salvaged 312
  entries, rest re-fetched); 26 glosses shipped with a
  `.mw-parser-output .defdate` CSS fragment from Wiktionary
  `<style>` blocks — cleaner fixed to strip style/script blocks
  first, all 26 re-fetched and clean. final scan: 0 markup
  artifacts in filled glosses.

open questions carried over from draft 01, still open:

- is `bring` in or out, and is `ferret` worth keeping as the probable case?
- how do we handle a word with two equally good parents, show both at full strength, or rank them?
- what is the seed size that feels right to explore: 25, or is that too small to get lost in?
