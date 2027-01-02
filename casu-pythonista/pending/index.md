# casu pythonista — pending

ratified discrete specs awaiting work, grouped by feature directory.
dependency graph + queue: `../proposed/casu-module/index.md`.

1. `casu-module/module-layout.md` — ratified by oz 2027-01-01 seq,
   icloud layout, import surface. device import evidence
   2027-01-01 23:45 cst; residue airplane-mode import. unblocked.
2. `casu-module/auth-pairing.md` — ratified by oz 2027-01-01 seq,
   device-token pairing gate, keychain storage. device
   pairing evidence 2027-01-01 23:45 cst complete_pairing
   True; residue icloud listing grep. unblocked.
3. `casu-module/http-cache.md` — ratified by oz 2027-01-01 seq with
   orm amendment: json transport, `casu/classes/` per api property,
   dataclass objects, last-known-good cache rehydrates class.
   blocked on auth-pairing.
4. `casu-module/error-taxonomy.md` — ratified by oz 2027-01-01 seq,
   offline/unauthorized/server/parse, never silent empty. blocked
   on http-cache.
5. `casu-module/property-addressing.md` — ratified by oz 2027-01-01
   seq, project/component@environment, generic call escape hatch.
   blocked on http-cache.
6. `casu-module/typed-reads.md` — ratified by oz 2027-01-01 seq,
   queue/tx/progress/spec/status class-object reads. blocked on
   property-addressing, error-taxonomy.
7. `casu-module/versioning-update.md` — ratified by oz 2027-01-01
   seq with auto-update amendment: github repo head sync, changed
   pieces per-file hash diff, all-or-none activation, rollback.
   blocked on module-layout.
8. `casu-module/queue-explorer-consumer.md` — ratified by oz
   2027-01-01 seq, first consumer rich ui acceptance. blocked on
   typed-reads, versioning-update.
