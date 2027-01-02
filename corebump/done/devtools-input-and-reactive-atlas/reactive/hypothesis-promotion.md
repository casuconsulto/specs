# corebump — reactive: hypothesis and atlas promotion

parent project spec: `../../../../corebump.md`.
feature index: `../../proposed/devtools-input-and-reactive-atlas/index.md`. reactive index: `../../proposed/devtools-input-and-reactive-atlas/reactive/index.md`.
provenance: `../../../../spec-provenance/corebump-devtools-input-and-reactive-atlas-provenance.md`.

status: done 2027-01-02, corebump `351694b`. ratified by oz 2027-01-01 with reviewer recording.

shared invariants: runner holder-local first, shell agent second over same substrate; tacitus first operator. exploration may be non-deterministic at llm branch points; every branch, hypothesis, test, and verdict is recorded evidence. nothing enters atlas during a run; promotion is post-run review through existing gates and the entry-state/attempt-ledger model in the parent spec. exported artifacts contain no rom/save bytes and no long base64. inventory existing substrate against acceptance before implementation; build only the delta.

dependencies: `machine-core.md`, `callbacks.md`, and `field-guide.md`; parent atlas entry-state/attempt-ledger model.

## goal

propose anything inside the machine, nothing enters atlas directly; verification attempts accrue as provenance, promotion is post-run review.

## behavior

- one confirming test makes a claim provisional; confidence accretes across different tests, not repetition: correlation provisional, poke consequence strong, impossible-unless-true decisive. failures and inconclusive attempts recorded in the ledger.
- atlas updates after the run by reading run history against recorded evidence; promotion records reviewer identity, gate checks run, and evidence cited, so promotion is auditable and appealable; bundled observe+poke, observe-only read-verified, unverified registry labeled.
- rewind/branch do not rewrite machine memory; log append-only, branch-local evidence labeled.
- analyzer output enters as unverified candidates; provisional entries become analyzer/machine priors weighted per consumer.

## acceptance

- inventory lists existing hypothesis/promotion substrate passing/partial/missing.
- promotion record test: reviewer, gate checks, and cited evidence are present for promoted and refused claims.
- hypothesis confirmed once is provisional in run log and absent from atlas until post-run review; observe+poke promotes through existing gate; failed attempts remain in ledger.
- custody test on run log/guide/atlas proposal exports.
- oz eyeball residue: tacitus can explore a real game through the prosthesis without puppetry.

## acceptance evidence

- inventory `docs/hypothesis-promotion-inventory.md` vs `874132c`:
  ingestion unverified + observe/poke gate passing; in-run
  provisional, attempt ledger, reviewer record missing.
- built `src/hypothesis-promotion.js`: propose/recordAttempt,
  method weights correlation 1/poke 3/decisive 6, different tests
  accrete repetition does not, failures/inconclusive retained,
  one confirm = provisional absent from atlas, priorWeight per
  consumer, reviewPromotion record reviewer/gate checks/cited
  evidence promoted+refused appealable, bundled requires
  observe+poke, observe-only read-verified, branch-local labels,
  custody export rejects long base64.
- tests targeted 5/5, related atlas/field/bundle 24/24, bundle +
  manifest pass, secret scan clean. corebump `351694b` pushed,
  dev deploy from clean worktree, commit-serving x-commit
  `351694b` marker live, canonical 200 untouched.
- eyeball residue: tacitus explores real game through prosthesis
  without puppetry.
