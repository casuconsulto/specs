# infra dashboard (seed 9)

status: built slice 1, 2026-12-28.

provenance: `spec-provenance/infra-dashboard-provenance.md`.

dashboard clone inside infra: composition, not new app. one panel section via dispatch registry composing existing module data — progress reports, limits drift, error new kinds, queue counts by state, doctor debt summary, archive candidates count. no hand-wired duplication: each number from its owning module (progress/limits/errors/queue/archive/doctor), dashboard only aggregates + renders. archive scan is heavy, count supplied by caller/scan, absent = labeled not scanned, never faked.
