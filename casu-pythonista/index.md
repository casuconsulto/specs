# casu pythonista — main spec

provenance: `../provenance/casu-pythonista.provenance.md`.

status: spec set 2027-01-01. module-layout, auth-pairing,
http-cache (orm amendment), error-taxonomy, property-addressing,
typed-reads, versioning-update (auto-update amendment),
queue-explorer-consumer ratified by oz seq; proposed empty.
module-layout done 2027-01-01 (airplane import 23:47 cst),
seven pending. ratified specs move to `pending/`, implemented
specs move to `done/` only with acceptance evidence. casu
spec-system extension parked until corebump completes one full
proposed→pending→done cycle; files are source of truth.

loop pass 2 proceeds on oz explicit loop call regardless of
formal queue block (http-cache formally blocked on auth-pairing
icloud-listing residue); formal state stays recorded as-is.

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
   last-known-good cache. blocked on auth-pairing (formal);
   loop pass 2 proceeds on oz explicit loop call regardless.
3. `pending/casu-module/error-taxonomy.md` — offline/unauthorized/
   server/parse, never silent empty. blocked on http-cache.
4. `pending/casu-module/property-addressing.md` —
   project/component@environment, generic call escape hatch.
   blocked on http-cache.
5. `pending/casu-module/typed-reads.md` — queue/tx/progress/spec/
   status class-object reads. blocked on property-addressing,
   error-taxonomy.
6. `pending/casu-module/versioning-update.md` — github head sync
   changed pieces, all-or-none, rollback. unblocked:
   module-layout done 2027-01-01 23:47 cst.
7. `pending/casu-module/queue-explorer-consumer.md` — first
   consumer acceptance, rich ui. blocked on typed-reads,
   versioning-update.

## done

index: `done/index.md`. done requires acceptance evidence per spec.

1. `done/casu-module/module-layout.md` — icloud layout, import
   surface. done 2027-01-01: icloud placement + device import
   23:45 cst, airplane-mode import works 23:47 cst, second
   consumer + tests 9/9 loop pass 1. all acceptance met.
