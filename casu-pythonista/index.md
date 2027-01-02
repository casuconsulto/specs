# casu pythonista — main spec

provenance: `../provenance/casu-pythonista.provenance.md`.

status: spec set 2027-01-01. module-layout, auth-pairing,
http-cache (orm amendment), error-taxonomy, property-addressing,
typed-reads, versioning-update (auto-update amendment),
queue-explorer-consumer ratified by oz seq; proposed empty.
module-layout done 2027-01-01 (airplane import 23:47 cst);
error-taxonomy + property-addressing done 2027-01-02 (loop
pass 3, 901ca28 tests 94/94, live channel evidence); five
pending. ratified specs move to `pending/`, implemented
specs move to `done/` only with acceptance evidence. casu
spec-system extension parked until corebump completes one full
proposed→pending→done cycle; files are source of truth.

loop pass 2 proceeded on oz explicit loop call regardless of
formal queue block (http-cache formally blocked on auth-pairing
icloud-listing residue); formal state stays recorded as-is.
http-cache + versioning-update built loop pass 2 (9901a03
tests 40/40), stay pending on device residues only (airplane
get / pythonista launch sync eyeballs); those eyeballs do not
block downstream specs judged on test/server evidence.
typed-reads built loop pass 4 (1d9896d tests 118/118; server
casu b9b010f, deploy-budget 37fe316, tx/specs live prod +
preview unauth 401 / paired 200 / revoke 401), judged
pending strict 2027-01-02: stores seeded snapshot freshness
labeled, publisher next slice, so live records not proven
matching casu cli same-minute; blocked reasons + spec
dependency state test-proven, live match unevidenced;
airplane stale test-proven, device + auth'd facts residues.
queue-explorer mockups b53c2ba approved oz 2027-01-02
01:06 cst; explorer built casu-pythonista a15e115 tests
142/142 grep clean; dispatcher sober-counts 1.5.0 casu
46693a8 live prod + preview pinned sha match, pythonista
url, install shim; tx/specs tabs named not_found
(inference routes); stays pending device residue widget
tap / ui eyeball / airplane stale.

a vendored casu module for pythonista: one client library every
pythonista script imports to interface with casu properties, instead
of reimplementing auth, http, cache, and error handling per script.
first consumer: queue explorer rich ui tapped from ios queue widget.

language: python (pythonista runtime, ecosystem-forced).
pythonista constraints verified from docs: python 3.10, requests
bundled, keychain module for secure storage, ui toolkit native,
url scheme entry. module uses stdlib + requests + keychain only;
no compiled dependencies.

## proposed

none. feature index: `proposed/casu-module/index.md` — dependency
graph, blocked/unblocked queue.

## pending

ratified by oz 2027-01-01 seq. index: `pending/index.md`.

1. `pending/casu-module/auth-pairing.md` — device-token pairing
   gate, keychain storage. device pairing evidence 2027-01-01
   23:45 cst complete_pairing True; residue icloud listing
   grep remains named. unblocked, stays pending on residue.
2. `pending/casu-module/http-cache.md` — json transport,
   `casu/classes/` orm layer per api property, dataclass objects,
   last-known-good cache. built loop pass 2 (9901a03 tests
   40/40); blocked on auth-pairing (formal), stays pending on
   device airplane-get residue only.
3. `pending/casu-module/typed-reads.md` — queue/tx/progress/spec/
   status class-object reads. built loop pass 4 (1d9896d
   tests 118/118, tx/specs routes live prod + preview);
   stays pending strict: seeded snapshot, publisher next
   slice, same-minute cli match unevidenced, device
   auth'd facts + airplane residues.
4. `pending/casu-module/versioning-update.md` — github head sync
   changed pieces, all-or-none, rollback. built loop pass 2
   (9901a03, raw loader live 200); stays pending on pythonista
   launch sync eyeball residue only.
5. `pending/casu-module/queue-explorer-consumer.md` — first
   consumer acceptance, rich ui. mockups b53c2ba approved
   oz 2027-01-02 01:06 cst; built a15e115 tests 142/142
   grep clean, dispatcher sober-counts 1.5.0 casu 46693a8
   live prod + preview; stays pending device residue
   widget tap / ui eyeball / airplane stale.

## done

index: `done/index.md`. done requires acceptance evidence per spec.

1. `done/casu-module/module-layout.md` — icloud layout, import
   surface. done 2027-01-01: icloud placement + device import
   23:45 cst, airplane-mode import works 23:47 cst, second
   consumer + tests 9/9 loop pass 1. all acceptance met.
2. `done/casu-module/error-taxonomy.md` — closed error kinds,
   never silent empty. done 2027-01-02: loop pass 3 901ca28
   tests 94/94, each kind provoked in test, no
   empty-on-failure (tests + code audit). all acceptance met.
3. `done/casu-module/property-addressing.md` —
   project/component@environment, generic call escape hatch.
   done 2027-01-02: loop pass 3 901ca28 tests 94/94, live
   corebump dev/prod + casu-api preview/prod health, unknown
   not_found. named gaps (doctor preview mount, queue/status
   endpoint paths) carried to typed-reads.
