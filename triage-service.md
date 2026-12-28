# triage service — box info api + mcp

provenance: `spec-provenance/triage-service-provenance.md`.

status: proposed, 2026-12-23. first slice built same night (casu verb +
mcp tools over existing surfaces); service generalization unratified
until ratified at point of use.

provenance: [provenance/triage-service.provenance.md](provenance/triage-service.provenance.md)

## idea in one paragraph

infra already collects box state for the panel; triage generalizes that
collection into a service with a declared api, so any agent — tacitus
via casu cli, other agents via mcp — can pull box info for diagnosis
without shell access, ssh archaeology, or panel scraping. read-only by
default; actions, if ever, are a separate gated surface.

## what already exists (verified 2026-12-23)

- server casu (`casu/server/app.py`, both hosts: ec2
  `api.casuconsulto.click/casu/*`, cloudzy
  `casu-host.preview.casuconsulto.click/*`), read-only GET/HEAD:
  `/status.json` (loadavg, load/core, cpu count, mem total/available,
  disk total/free, units running/failed, structure/process/store/log
  counts), `/units.json` (running/failed unit names), `/processes.json`
  (name counts + rss by name, never args/environ), `/structure.json`,
  `/stores.json` (db file name/size/mtime, no content), `/logs.json`
  (log file inventory only, never content), `/manifest.json`.
- host-audit collectors on the same server: specs, memory (incl.
  swap), cpu, load, uptime, storage, storage-audit (heavy, daily
  cached), historical; `/audit.json` cached latest + trends,
  `/audit/run.json?collectors=` partial runs with cooldown/single-flight,
  `/audit/history.json`. cached results labeled with age.
- `/registry-doctor.json`: vm-computed status+doctor published hourly,
  generated_at/age labeled, stale after 2h.
- delegate reports (`casu/src/delegate.js`): signed hourly reports
  with disk/services/applied-registry sections, redaction policy,
  desired-vs-applied divergence in doctor.
- infra panel tenants over the same data: host-audit (collectors,
  dns, harness-ledger, elicit), server-ec2/server-cloudzy sections.

gaps against a triage api: no per-unit health (restarts, since-when,
exit status — only running/failed names), no log tail (inventory
only), no deploy state per service (driver ledger + deploy tokens
exist but are not joined to units), no caddy error rates, swap only
inside the memory collector, no single declared schema/version, and
the surfaces are public read-only summaries rather than agent-token
authenticated.

## shape

- triage service: one declared api per host generalizing server casu,
  versioned schema, source + generated_at + age on every payload,
  partial failure named per section (one collector failing never
  poisons the rest), cached values labeled cached, never faked fresh.
- consumers: `casu triage` verb (cli, for tacitus), casu mcp module
  tools (for other agents), infra viewer tenant (for oz). born
  visible: stub casu module with doctor debt-by-name + infra viewer
  entry from day one.
- no new box service while existing surfaces suffice; the verb/mcp
  slice reads server casu + host-audit + registry-doctor and names
  each gap it cannot fill. a dedicated service lands only when a gap
  (log tail, per-unit health, caddy rates) is actually pulled.

## contract

api surface (target; v1 slice covers what existing surfaces provide):

- box: loadavg + load/core, cpu usage, mem total/available/used,
  swap total/used, disk per filesystem, uptime/boot, process totals
  + top rss by name.
- services: unit name, state, since, restart count, last exit;
  failed units first. v1: running/failed names only.
- logs: bounded tail per unit (line + byte caps), redacted
  (secret-shaped keys/values stripped, delegate redaction policy),
  never environ/args. v1: inventory only, tail is a named gap.
- deploy state: per project channel, deployed commit, token
  observed-live, switch mode, joined from registry-doctor/driver
  ledger where available.
- caddy: request/error rates per host over a window, status-class
  buckets. not collected anywhere today; named gap.
- auth: agent token, read-only default. gated actions (restart,
  redeploy) are not v1; if added they are separate tools/verbs with
  confirm + audit, never folded into read tools.
- every response: host label, source surface, generated_at, age,
  stale flag past threshold; unreachable host is a named state,
  never fabricated rows.

## open calls

- dedicated triage service vs growing server casu in place.
  recommendation: grow server casu; it already is the service,
  triage is the declared contract over it.
- log tail transport: journald via unit vs log files. recommendation:
  journald per unit, bounded, redacted; files stay inventory.
- caddy metrics source: access-log aggregation vs admin api metrics.
  recommendation: admin api if exposed loopback-only, else log scan
  with budget like storage-audit.
- action surface timing: none until a read consumer proves demand.
