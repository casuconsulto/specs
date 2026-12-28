# estate archiving

status: seed, 2026-12-28. discussion; no implementation until shape settles.

provenance: `spec-provenance/estate-archiving-provenance.md`.

## rule

anything untouched for a long time can be archived by shipping it to external storage (cloudflare r2 class). purpose: reduce system load over time (box memory/disk, doctor surface); tidiness secondary. weigh designs by load actually removed.

## shape settled so far

- per-kind untouched windows (projects ~90d hypothesis, response-queue 30d ratified), measurable signals per kind (commit/deploy/access/movement), load term in candidate scoring (untouched x load carried).
- manual review required before anything ships out: review surface is a pinned chat; proposals land there with load/age evidence.
- veto lapse: no response within a set window = automatic approval, audited as auto-approved, never recorded as oz yes.
- archivable: projects (workspace+box state, github source already external), services (unit/env-shape/data/caddy; secrets via vault not bundle), data/artifacts, queue items.
- storage: content-addressed bundles + manifest + checksum verified before local removal; r2 leading candidate (no egress fees).
- restore: registry tombstone status=archived + manifest pointer; restore drill per batch, archive without tested restore is deletion.
- taxonomy: park stays local, hold blocked, archive shipped out. doctor excludes archived from debt piles, counts separately, manifest drift check.
- success measure: box memory/disk + doctor item count before/after per batch.

## open

tacitus defaults proposed 2026-12-28, oz ratifies: windows projects 90d, services 60d, data 180d, queue 30d (ratified); veto lapse one business week; provider r2; signals commit/deploy/access/doctor-movement per kind; pinned review chat creation grows pinned set to five, oz call.
