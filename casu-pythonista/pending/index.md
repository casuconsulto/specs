# casu pythonista — pending

ratified discrete specs awaiting work, grouped by feature directory.
dependency graph + queue: `../proposed/casu-module/index.md`.

loop pass 2 proceeds on oz explicit loop call regardless of
formal queue block (http-cache formally blocked on auth-pairing
residue below); formal blocked/unblocked state stays recorded
as-is, loop call does not rewrite it.

1. `casu-module/auth-pairing.md` — ratified by oz 2027-01-01 seq,
   device-token pairing gate, keychain storage. device
   pairing evidence 2027-01-01 23:45 cst complete_pairing
   True; residue icloud listing grep remains named. unblocked,
   stays pending on that residue.
2. `casu-module/http-cache.md` — ratified by oz 2027-01-01 seq with
   orm amendment: json transport, `casu/classes/` per api property,
   dataclass objects, last-known-good cache rehydrates class.
   blocked on auth-pairing (formal); loop pass 2 proceeds on oz
   explicit loop call regardless.
3. `casu-module/error-taxonomy.md` — ratified by oz 2027-01-01 seq,
   offline/unauthorized/server/parse, never silent empty. blocked
   on http-cache.
4. `casu-module/property-addressing.md` — ratified by oz 2027-01-01
   seq, project/component@environment, generic call escape hatch.
   blocked on http-cache.
5. `casu-module/typed-reads.md` — ratified by oz 2027-01-01 seq,
   queue/tx/progress/spec/status class-object reads. blocked on
   property-addressing, error-taxonomy.
6. `casu-module/versioning-update.md` — ratified by oz 2027-01-01
   seq with auto-update amendment: github repo head sync, changed
   pieces per-file hash diff, all-or-none activation, rollback.
   unblocked: module-layout done 2027-01-01 23:47 cst.
7. `casu-module/queue-explorer-consumer.md` — ratified by oz
   2027-01-01 seq, first consumer rich ui acceptance. blocked on
   typed-reads, versioning-update.
