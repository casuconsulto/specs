# one-process bun estate — everything web-facing in javascript

status: oz go 2026-12-28, slice 1 building (bun router, no flip).
provenance: spec-provenance/one-process-bun-estate-provenance.md

## scope

everything web-facing behind caddy on the box, in javascript,
one bun process. caddy stays (go, upstream, tls front door).
out of scope: go/minifier (go, separate call), tcpbot (ruby),
casu-deck/la.* (.net desktop).

## current state (verified 2026-12-28)

- caddy terminates tls per *.casuconsulto.click host, reverse-
  proxies to host-router.
- host-router: 611 lines python stdlib (node original blew the
  35mb bucket; python fit). dispatch + env assertion + streaming.
- python tenant host: 13 tenants (affect, agenda, aohell, blog,
  blog-web, cads, casu, digest, discourse, ransom, registry,
  switch-writer, tasks), caps sum 172mb, hot cap 75, bucket
  ~100mb. import-on-hit, idle evict 12m.
- node tenant host: 7 tenants (daily, dashboard, hub, music,
  player, rng, themes), already js modules in a host.
- casu core/cli already javascript/bun (~17.7k lines src/);
  python piece is server/app.py, 671 lines, cap-30 tenant.
- measured idle rss 2026-12-28: bun ~13mb, python ~10mb,
  node ~61mb.

## shape

- one bun process behind caddy. router is a function, tenants
  are modules.
- modules/<name>/manifest.js enumerated at boot; dispatch table
  discovered, never hand-maintained. new property = new
  directory + manifest, nothing central edited.
- manifest declares: name, hosts/paths, operations (tri-surface
  declaration: api + casu verb + casu-mcp generated), isolation
  (in-process | worker | process), env/secret needs, caps.
- dynamic import() on first hit; lazy loading survives.
  eviction = drop reference (esm graph may linger in loader
  cache; documented, parity with node host today).
- handler signature: (req, ctx) where ctx carries per-tenant
  env, db, log, accounting. secrets read per-tenant into ctx,
  never into process.env. doctor rule: tenant code never reads
  process.env, never imports another module's internals —
  contracts and declarations only.
- sidebar, infra, casu verbs, mcp tools read the same
  enumeration. one declaration, every surface.
- isolation re-bought selectively: cpu-heavy (aohell
  generation) = worker thread; vault-adjacent = process or own
  unit, never in-process. watchdog restarts the process;
  caddy serves statics during restart.
- accounting endpoint parity with lazy hosts: per-tenant
  resident/hits/cold-starts/evictions/idle, process rss.

## gains / costs (fractional noted)

gains: one language oz likes reading (incline to touch it
himself — his stated reason); one base memory vs three host
bases; zero internal proxy hops; imports across boundaries;
enumeration instead of wiring; shared code router/tenants/
casu/casu-mcp; bun:sqlite/fetch built in; faster than python
(fractional at estate traffic).
costs: 13 tenant rewrites + router, behavior-drift risk each;
blast radius concentrated, mitigated by isolation declarations
+ watchdog; secret partition convention + doctor enforcement,
not process walls; event-loop blocking discipline; python
ecosystem pieces (aohell, blog) reimplemented; module eviction
weaker than process eviction.

## slices (each reversible, tenant-by-tenant)

1. bun router proxying existing python/node hosts, behavior
   identical (dispatch, env assertion, streaming, timeouts).
   proof: existing router tests + live handles.
2. node tenants in-process (already modules).
3. cap-8 python tenants: agenda, digest, affect, registry.
4. middle: cads, discourse, blog, blog-web, tasks, ransom,
   switch-writer.
5. aohell (declared isolation), casu app.py shim deleted,
   js core called directly.
6. python host retired; doctor rules (process.env ban,
   internals-import ban, manifest completeness); enumeration
   surfaces wired (sidebar/infra/verbs/mcp).

rollback per slice: tenant moves back behind proxy / old host;
canonical units untouched until their tenant slice proves.

## open

- paste service is born as a module in this shape (oz,
  2026-12-28: "why not a module").
- go/minifier stays go or joins later — separate call.
- worker vs process default for aohell.

## pin/lease + content injection (oz, 2026-12-28)

"do not drop this module" is a lease, not an isolation tier:
ctx.pin(reason, {ttl_s}) -> {release, renew}; eviction only
idle-expired + refcount 0 + no active leases; lease expiry
(default 900s) is the crash guard; pins accounting-visible;
pinned = not-idle for watchdog. player in-process under it
(radio listener pins, heartbeat renew, release on last
disconnect). themes in-process by content injection:
catalogue root declared per env, injected via ctx.contentDir,
absolute paths, no chdir. all 21 modules in-process/worker
(aohell) — none proxied for lifetime/cwd reasons anymore.
