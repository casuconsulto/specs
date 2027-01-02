# casu pythonista — pending

ratified discrete specs awaiting work, grouped by feature directory.
dependency graph + queue: `../proposed/casu-module/index.md`.

loop pass 2 proceeded on oz explicit loop call regardless of
formal queue block (http-cache formally blocked on auth-pairing
residue below); formal blocked/unblocked state stays recorded
as-is, loop call does not rewrite it. error-taxonomy +
property-addressing done 2027-01-02 (loop pass 3); typed-reads
built loop pass 4, judged pending strict (seeded snapshot,
publisher next slice); queue-explorer mockups b53c2ba
approved oz 2027-01-02 01:06 cst, built a15e115 tests
142/142, stays pending device residue.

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
   queue/tx/progress/spec/status class-object reads. built
   loop pass 4 (1d9896d tests 118/118; server casu b9b010f,
   deploy-budget 37fe316, tx/specs live prod + preview
   unauth 401 / paired 200 / revoke 401); stays pending
   strict: seeded snapshot freshness labeled, publisher
   next slice, same-minute cli match + live blocked
   reasons/dependency state unevidenced, device auth'd
   facts + airplane stale residues.
4. `casu-module/versioning-update.md` — ratified by oz 2027-01-01
   seq with auto-update amendment: github repo head sync, changed
   pieces per-file hash diff, all-or-none activation, rollback.
   built loop pass 2 (9901a03, raw loader live 200); stays
   pending on pythonista launch sync eyeball residue only.
5. `casu-module/queue-explorer-consumer.md` — ratified by oz
   2027-01-01 seq, first consumer rich ui acceptance.
   mockups b53c2ba approved oz 2027-01-02 01:06 cst; built
   casu-pythonista a15e115 tests 142/142 grep clean;
   dispatcher sober-counts 1.5.0 casu 46693a8 live prod +
   preview pinned sha match, pythonista url, install shim;
   tx/specs tabs named not_found (inference routes); stays
   pending device residue widget tap / ui eyeball /
   airplane stale.
