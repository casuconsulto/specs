# divergence baseline — diff-only alerting for delegate ingest

provenance: `spec-provenance/divergence-baseline-provenance.md`.

status: spec formalized 2026-12-26; build order 1 of 5 in the
friction-systems set. implementation lane: infrastructure + ci.

provenance: [provenance/divergence-baseline.provenance.md](provenance/divergence-baseline.provenance.md)

related: [delegate-system.md](delegate-system.md) (desired-vs-applied
observation this spec changes the reporting of),
[one-box-consolidation.md](one-box-consolidation.md) (why cloudzy
divergences are expected during migration).

## problem, from the user of the report

delegate ingest runs hourly against cloudzy and ec2 and reports
`ok=false` on both, every hour, with the same divergence sets:
cloudzy lazy-node tenants dir-missing + unit-inactive and vault
dir-missing + unit-inactive (14 entries); ec2 python tenants
unit-inactive (8 entries). spot checks pass; nothing is actually
broken in a new way. a signal that is always red trains its reader
to skip it, so the first genuinely new divergence will be skipped
too. permanent red is indistinguishable from no monitoring.

## design

known divergences become acknowledged debt, recorded once; the
hourly report carries only changes against that record.

- **baseline record**: per host, a list of divergence identities
  (host, entry id, divergence kind — e.g. `cloudzy/dashboard/
  dir-missing`), each with a reason, an owner lane, a recorded-at
  date, and an expiry date. stored with the casu registry data
  (the same place doctor debt-by-name lives), versioned in git.
- **diff computation**: each ingest compares observed divergences
  to the baseline and classifies: `new` (observed, not in
  baseline), `resolved` (in baseline, no longer observed),
  `acknowledged` (in both, unexpired), `expired` (in both, past
  expiry). classification is a pure function of (observed,
  baseline, now) so it is unit-testable without hosts.
- **reporting rule**: `ok` means no `new` and no `expired`.
  acknowledged entries are reported as a count, not a list.
  resolved entries are named once, then removed from the baseline
  by the next baseline edit (or auto-pruned with a commit naming
  them). expired entries report at full volume again — expiry is
  what keeps acknowledged debt from becoming invisible forever.
- **baseline edits are deliberate**: adding an entry requires a
  reason and an expiry (default 14 days, max 45). no code path
  auto-acknowledges a new divergence. the hourly job never edits
  the baseline except pruning resolved entries.
- **same shape, other reporters**: any recurring check that can
  sit red indefinitely (doctor debt, snapshot diffs, rag staleness)
  may adopt baseline+diff; this spec only binds delegate ingest.

## slices

1. baseline file + classification function + tests in casu
   (`src/delegate.js` reporting path); seed baseline with the
   current cloudzy/ec2 sets, reasons naming one-box migration
   state, expiry 2027-01-09.
2. hourly maintenance report switches to diff form: ok/counts,
   new/expired named in full. old full-list form available behind
   a flag for one week, then removed.
3. doctor surfaces baseline entries near expiry as debt-by-name,
   so renewal is a decision, not a surprise.

## acceptance tests

- ingest with observed == baseline, unexpired: `ok=true`,
  acknowledged count correct, no entry list in report.
- one extra observed divergence: `ok=false`, that entry named,
  acknowledged still counted not listed.
- baseline entry past expiry and still observed: `ok=false`,
  entry named as expired.
- baseline entry no longer observed: reported resolved once;
  next run silent on it.
- adding a baseline entry without reason or expiry is rejected
  by validation (test covers both).
- classification tests run offline against fixtures; no host
  access in the test path.

## reuses

casu delegate ingest + desired-manifest doctoring (unchanged
observation), registry/doctor debt-by-name conventions, hourly
maintenance job as the only consumer that changes its reading.

## open questions

- open: does ec2 unit-inactive set reflect lazy-host tenants whose
  units are intentionally inactive (baseline with long expiry) or
  a desired-manifest bug (fix manifest, no baseline entry)?
  infrastructure lane answers during slice 1 seeding; entries
  seeded before the answer carry 7-day expiry.
- open: auto-prune resolved entries in the hourly job (commit
  from cron) vs. report-only and prune by hand. default:
  report-only until slice 2 proves stable.
