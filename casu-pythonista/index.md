# casu pythonista — main spec

provenance: `../provenance/casu-pythonista.provenance.md`.

status: spec set 2027-01-01. module-layout, auth-pairing,
http-cache (orm amendment), error-taxonomy, property-addressing,
typed-reads, versioning-update (auto-update amendment),
queue-explorer-consumer ratified to pending by oz seq; proposed
empty, seq complete all eight pending. ratified specs move to
`pending/`, implemented specs move to `done/` only with acceptance
evidence. casu spec-system extension parked until corebump completes
one full proposed→pending→done cycle; files are source of truth.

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

1. `pending/casu-module/module-layout.md` — icloud layout, import
   surface. device import evidence 2027-01-01 23:45 cst;
   residue airplane-mode import. unblocked.
2. `pending/casu-module/auth-pairing.md` — device-token pairing
   gate, keychain storage. device pairing evidence 2027-01-01
   23:45 cst complete_pairing True; residue icloud listing
   grep. unblocked.
3. `pending/casu-module/http-cache.md` — json transport,
   `casu/classes/` orm layer per api property, dataclass objects,
   last-known-good cache. blocked on auth-pairing.
4. `pending/casu-module/error-taxonomy.md` — offline/unauthorized/
   server/parse, never silent empty. blocked on http-cache.
5. `pending/casu-module/property-addressing.md` —
   project/component@environment, generic call escape hatch.
   blocked on http-cache.
6. `pending/casu-module/typed-reads.md` — queue/tx/progress/spec/
   status class-object reads. blocked on property-addressing,
   error-taxonomy.
7. `pending/casu-module/versioning-update.md` — github head sync
   changed pieces, all-or-none, rollback. blocked on
   module-layout.
8. `pending/casu-module/queue-explorer-consumer.md` — first
   consumer acceptance, rich ui. blocked on typed-reads,
   versioning-update.

## done

none. done requires acceptance evidence per spec.
