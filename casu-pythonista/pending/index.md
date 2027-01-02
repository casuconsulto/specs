# casu pythonista — pending

ratified discrete specs awaiting work, grouped by feature directory.
dependency graph + queue: `../proposed/casu-module/index.md`.

loop pass 2 proceeded on oz explicit loop call regardless of
formal queue block (http-cache formally blocked on auth-pairing
residue below); formal blocked/unblocked state stays recorded
as-is, loop call does not rewrite it. error-taxonomy +
property-addressing done 2027-01-02 (loop pass 3); typed-reads
unblocked.

1. `casu-module/auth-pairing.md` — ratified by oz 2027-01-01 seq,
   device-token pairing gate, keychain storage. device
   pairing evidence 2027-01-01 23:45 cst complete_pairing
   True; residue icloud listing grep remains named. unblocked,
   stays pending on that residue.
2. `casu-module/http-cache.md` — ratified by oz 2027-01-01 seq with
   orm amendment: json transport, `casu/classes/` per api property,
   dataclass objects, last-known-good cache rehydrates class.
   built loop pass 2 (9901a03 tests 40/40). blocked on
   auth-pairing (formal); stays pending on device airplane-get
   residue only.
3. `casu-module/typed-reads.md` — ratified by oz 2027-01-01 seq,
   queue/tx/progress/spec/status class-object reads. unblocked
   2027-01-02: error-taxonomy + property-addressing done.
   inherited gaps: queue/status endpoint paths unproven live,
   doctor payload carries no preview/api mount.
4. `casu-module/versioning-update.md` — ratified by oz 2027-01-01
   seq with auto-update amendment: github repo head sync, changed
   pieces per-file hash diff, all-or-none activation, rollback.
   built loop pass 2 (9901a03, raw loader live 200); stays
   pending on pythonista launch sync eyeball residue only.
5. `casu-module/queue-explorer-consumer.md` — ratified by oz
   2027-01-01 seq, first consumer rich ui acceptance. blocked on
   typed-reads, versioning-update.
