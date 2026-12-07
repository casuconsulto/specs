# etymology explorer — schema 02, affixes draft

draft, 2026-12-06. approved by oz 2026-12-06 ~23:30 CST
("your defaults are sane i think") and merged the same night:
test cluster merged into data.json, schema_version 1 -> 2,
2,128 nodes, 2,133 edges, 25 families. validator updated to v2.

## the idea, in oz's words, restated

root-first is not enough. a word also breaks into pieces, and each
piece is a first-class node with its own origin. pivot on a piece and
you see every other word that shares it, even if their roots differ.

- intend = in- + tend- ; insistent = in- + sist- + -ent
- intention = in- + tent- + -ion ; contention = con- + tent- + -ion
- consistent / insistent / persistent share -sist-, not a root
  ancestor. intent / intention / contention / attention share -tent-.

a piece is anything an etymology dictionary would include as a
piece. root, prefix, suffix. if the dictionary breaks it up that
way, we break it up that way.

## lemmas and forms, both stored

the lemma is the canonical headword, e.g. intend (verb), insist
(verb). a word form is a real derived form, e.g. intention (noun),
insistent (adjective), consistent (adjective).

if we only store the lemma, the suffix disappears. intention is
in- + tent- + -ion, and -ion is only there because intention is
stored as a form. without the form node, there is nothing to pivot
on -ion with, and no way to find all the other -ion words.

so both levels are nodes, with a link from form back to lemma:

- `intend` (lemma) -> `intention` (form), edge type `form_of`
- `insist` (lemma) -> `insistent` (form), edge type `form_of`

## what counts as a piece

include affixes that convey semantic information, that make a new
word out of an old one: -ion, -ent, -ness, -ive, in-, con-, per-,
-sist-, -tent-, and so on.

exclude pure inflectional endings, for declension / conjugation
only, person / number / tense / case: -s plural, -ed past, -ing
gerundive as inflection. they fit a word into a sentence, they do
not change what it means, so they are not pieces to pivot on.

## new node kinds

v1 kinds were `root | form | word | affix`, with `affix` reserved
and unused, and `form` meaning an intermediate historical form.

v2 adds:

- `lemma`: canonical dictionary headword, e.g. `intend`, `insist`
- `word`: a real derived word form, e.g. `intention`, `insistent`
- `affix`: now used. a prefix, stem, or suffix piece.
  - new field `affix_role`: `prefix` | `stem` | `suffix`
  - e.g. `in-` prefix, `tent-` stem, `-ion` suffix, `-ent` suffix,
    `sist-` stem
  - an affix node is a piece, not a word. its `form` is the piece
    as written, with a hyphen showing which side it attaches to:
    `in-`, `-ion`, `tent-`.
  - an affix node has its own gloss and origin, like any other
    node. `in-` is from Latin `in` "in, into, toward".
    `-ion` is from Latin `-ionem` (nominative `-io`), making
    nouns of state, condition, or action from verbs.
    [Etymonline -ion](https://www.etymonline.com/word/-ion)

`form` (v1 meaning) stays: an intermediate historical form, e.g.
`tendere`, `sistere`, `intentio`.

## new edge types

v1 types were `inherited | borrowed | derived | compound | cognate`.

v2 adds:

- `component`: piece -> word. a piece that makes up a word.
  - `in-` -> `intention`, `tent-` -> `intention`, `-ion` -> `intention`
  - `in-` -> `insistent`, `sist-` -> `insistent`, `-ent` -> `insistent`
  - direction is piece to word, basic to derived, like the other
    edge types. a word can have two, three, or more `component`
    edges, one per piece.
- `form_of`: lemma -> word form.
  - `intend` -> `intention`, `insist` -> `insistent`,
    `persist` -> `persistent`, `consist` -> `consistent`
  - direction is lemma to form, canonical to derived.

a `compound` edge in v1 was already two edges, one per component.
`component` is the general version of that: a word is made of
pieces, a compound is just a word with two root pieces.

## the family problem, and the fix

v1 rule: a node has exactly one `family_id`. that breaks for
pieces. `in-` is in both the tend- family and the sist- family.
`-ion` is in dozens of families.

v2 rule: piece nodes are family-free.

- `affix` nodes have no `family_id`, or `family_id: null`.
  they are shared across families, that is the point.
- `root`, `form`, `lemma`, and `word` nodes keep one `family_id`,
  as in v1. a word form belongs to the family of its lemma.
- a view must not colour a piece node by family. colour it by
  `affix_role` instead: prefix, stem, suffix, three colours.

this is the one breaking change in v2. everything else is
additive: new kinds, new edge types, new optional field.

## visual language, new channels

- `component` edge: solid, but thinner than a derivation edge,
  or a different colour per `affix_role`. a view must be able to
  hide component edges, otherwise the piece graph swamps the
  root graph. default: root edges on, component edges off, toggle
  to turn them on.
- `form_of` edge: dashed, like a derivation, but labelled
  `form of` in the detail panel.
- affix node: shape or colour by `affix_role`, not by language
  family. size by how many words use it, not by frequency.
- a word node that has pieces shows a decomposition in its
  detail panel, e.g. `intention = in- + tent- + -ion`, each piece
  clickable.

## validation, v2, changes from v1

- `schema_version` is `"2"` in a v2 file. v1 files stay valid
  under v1, they are not re-written.
- `kind` is from `root | form | word | affix | lemma`.
- `affix` nodes must have `affix_role` from
  `prefix | stem | suffix`, and must have `family_id` null or
  omitted.
- non-affix nodes must have a `family_id` that exists.
- edge `type` is from the v1 list plus `component | form_of`.
- `component` edges must go from an `affix` node to a `word`
  or `lemma` node.
- `form_of` edges must go from a `lemma` node to a `word` node.
- no duplicate (from, to, type), as in v1.
- all other v1 rules still apply.

## test cluster

`affix-test-tend-sist.json`, in this folder. two PIE roots,
two Latin verbs, two piece clusters, no merge into `data.json`
yet.

- PIE *ten- "to stretch" -> Latin *tendere* "to stretch"
  - lemmas: intend, attend, contend, tend
  - forms: intention, attention, contention, intent
  - pieces: in- (prefix), ad- > at- (prefix), con- (prefix),
    tent- / tens- (stem), -ion (suffix)
- PIE *stā- "to stand, set down, make firm" -> Latin *sistere*
  "to stand, make stand", *stare* "to stand"
  - lemmas: insist, persist, consist
  - forms: insistent, persistent, consistent
  - pieces: in- (shared with tend-), per- (prefix),
    con- (shared), sist- (stem), -ent (suffix)

shared pieces, on purpose: `in-` and `con-` appear in both
clusters. that is the test. click `in-` and you should see
intend, intention, insist, insistent, and every other in- word
in the cluster, even though their roots differ.

sources: Etymonline *tend* (https://www.etymonline.com/word/tend),
Etymonline *sta-* (https://www.etymonline.com/word/*sta-),
Etymonline -ion (https://www.etymonline.com/word/-ion),
Merriam-Webster insist (in- + sistere, akin to stare).

## affix batch 01, 2026-12-07

oz: "we need more pieces. a lot more pieces." three workers in
parallel (prefixes, suffixes, stems), fragments in `import/`,
merge script `import/merge-affix-batch-01.py`.

after the batch: **2,222 nodes, 3,019 edges, 25 families, 11
languages** (before: 2,129 / 2,149). added 93 affix nodes and 870
component edges, all verified against Etymonline / Wiktionary,
no string-matching links. total affixes now 102: 37 prefixes,
33 stems, 32 suffixes. component edges now 914.

- prefixes (33 nodes, 246 edges): un-, re-, dis-, mis-, pre-,
  post-, anti-, de-, ex-, sub-, super-, inter-, trans-, over-,
  under-, out-, fore-, non-, a- (greek privative), ab- (0 words),
  be-, en-, pro-, retro-, semi-, bi-, tri-, mono-, multi-, poly-,
  auto-, tele-, plus new in-neg- (negative latin in-, distinct
  from directional in-) and 17 new edges to existing aff-in /
  aff-con. co-/com- reuse aff-con, no new node. im-/il-/ir- are
  one node (in-neg-), not three.
- suffixes (30 nodes, 240 edges): -ness, -ment, -ity, -ive,
  -ous, -ful, -less, -ly, -er (agent, not comparative), -ation,
  -al, -ic, -ism, -ist, -ize, -able, -ible, -ant (0 edges),
  -ance, -ence, -age, -dom, -ship, -hood, -ward, -wise, -y,
  -th, -ability, -ization, plus 2 new edges to existing aff-ion.
  -tion got no node: it is -t- + -ion, words file under aff-ion.
  -ise left out (etymonline: see -ize).
- stems (30 nodes, 384 edges): dict-, port-, scrib-, ject-,
  mit-, fer-, duc-, voc-, graph-, phon-, bio-, geo-, therm-,
  chron-, morph-, log-, scope-, meter-, crat-, phob-, phil-,
  ped-, man-, spec-, aud-, vis-, luc-, mort-, vit-, gen-.
  15 of the 30 have zero verified words in the db yet (sourced,
  no words to link to). ped-/man-/gen- notes state the latin
  stem is the latin shape of the PIE root, distinct from the
  reconstructed root node.

lemma rule (oz correction, Dec 7 ~02:39 CST): lemmas decompose
too, not just word forms. the tend/sist lemmas got their
prefix+stem edges in the hand fix (commit 654ab00, new aff-tend
stem). checked at merge: no batch-01 edge targets any of the 7
form_of words, so zero lemma edges were added by this batch.
the rule is: a lemma gets the pieces actually in the lemma,
not the suffix that made the form (intend gets in- + tend-,
not -ion).

## parked, not in v2

a browse-all index: all roots, all prefixes, all suffixes, all
affixes, listed without connections, just to explore and learn
them. oz, 2026-12-06: cool, but after the affix aspect is done.
it is a view, not a schema change, and it waits.

## open questions

- does a stem piece like `tent-` / `sist-` belong to the Latin
  verb node (`tendere`, `sistere`), or is it a piece in its own
  right, with its own edge to that verb? this draft makes it a
  piece in its own right, with a `component` edge to the verb
  as well as to the English words. that may be double counting.
- does `-ent` in insistent / persistent / consistent need a
  separate node from `-ent` as a participial ending elsewhere,
  or is it one node for the whole suffix? this draft uses one
  node, `-ent`, gloss "forming adjectives, present participle".
- should `form_of` be a separate edge type, or is it just
  `derived` with a note? this draft keeps it separate, because
  a view needs to tell a form from a derivation at a glance.
