# casu pythonista — provenance

oz 2027-01-01 23:02 cst relay: queue widget tap pulls up rich ui
for exploring queue/spec/tx state, build rich local mobile-first
ui with pythonista. oz 23:06 cst: vendor casuconsulto api/casu
module for pythonista, ingest there, no reimplementing property
interface per script. oz picked spec module surface first 23:07.
oz reminder 23:07: new spec methodology from corebump — discrete
specs, proposed/pending/done, dependency graph, blocked/unblocked
queue, acceptance evidence for done; casu spec system parked until
corebump full cycle, follow methodology in specs repo conventions.

oz seq ratifications 2027-01-01: module-layout + auth-pairing
23:25 cst. oz 23:24 cst: specs never written blind without oz
knowing what goes in them; no spec exists = seq discuss pieces
first (exception tacitus-only internal). oz http-cache amendment
23:28 cst: json in/out acceptable, closer to orm with objects,
`casu/classes/*` per api property sensible to surface, surfaces
for every sensible api property, tie directly into casu later
where it makes sense, structures over mangling raw json. oz
ratified http-cache as amended + error-taxonomy +
property-addressing + typed-reads 23:28–23:30 cst.

oz versioning amendment 23:31–23:32 cst: auto-updating apparatus
like everything else, casu-deck shape sync down changes as needed
for pieces that change, no artifact needed, github repo head
moved sync new head without much worry. ratified as amended
23:32 cst. oz ratified queue-explorer-consumer 23:32 cst; seq
complete, all eight pending.

tacitus framing unratified: module layout, cache/error/addressing
shapes, timeout default labeled inference in spec. pythonista
constraints verified from omz docs/app store listing: python
3.10, requests bundled, keychain module. scriptable pairing model
from casu src/scriptable.js live system.

oz 2027-01-02 02:04 cst: "install_casu should totally be
something in the repo that updates itself as well, for future
reference" -- recorded as versioning-update bootstrap self-sync
amendment and built same turn (loader syncs root install_casu.py
from synced head post-import, hash+compile verified, previous
retained, atomic next-launch swap). tacitus judgment: trivial
safe in loader sync scope; editor-buffer overwrite caveat named
in spec/readme, tacitus framing.
