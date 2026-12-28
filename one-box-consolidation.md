# one box: dev/preview/prod as routing, not duplicate systems

provenance: `spec-provenance/one-box-consolidation-provenance.md`.

status: proposed, 2026-12-23; amended 2026-12-23 for the 1gb-fit ruling (no ram upgrade; fit 1gb by redesign, less memory, not everything running). discussion formalized; nothing built, no build authorization implied by this document alone. design beyond the originating direction and the 1gb-fit ruling is unratified inference until ratified at point of use.

provenance: [provenance/one-box-consolidation.provenance.md](provenance/one-box-consolidation.provenance.md)

## idea in one paragraph

everything casuconsulto serves — dev, preview, and prod — runs on one 1gb box, behind one caddy, with environment as a routing label derived from the hostname, not as duplicate processes, duplicate unit files, and a second host. a property is one tenant (static tree set, lazy module, socket-activated unit, or named always-on unit) that answers for `<property>.dev`, `<property>.preview`, and `<property>` canonical, selecting code version, data directory, and secrets by environment per request. the two-box split (cloudzy front door + ec2 api/audio) and the per-environment process duplication both end; what stays separate or resident stays so for a named reason (auth boundary, held connection, stateful worker, heavy render), not by historical accident. memory is a design constraint, not a purchase: the box is not upsized, so residency is earned per tenant and everything else is static, lazy, or socket-activated.

## verified starting state (2026-12-23, live inventory)

### boxes

- **cloudzy**: 1 cpu, 961MiB ram, 24G disk 74% used 6.3G free, caddy 106 site blocks (49 preview, 46 canonical/other, 8 dev, 2 toys, 1 :80), 139 reverse_proxy directives. payment unreliable; renewal boundary unknown, possibly ~2027-01-02 (inference, unconfirmed).
- **ec2**: t3.micro, 2 vcpu, 909MiB ram, caddy 52 vhost blocks (39 preview, 13 canonical/other) plus the `api.casuconsulto.click` mega-vhost multiplexing ~30 path handles. disk expanded 30→75GB online 2026-12-23 ~01:23 cst (oz-approved): ~72G total, ~46G available, 36% used. disk is no longer the constraint; ram is, and ram stays 1gb.
- **registry**: 72 projects in `~/workspace/deploy-budget/registry.json`. service specs split 23 cloudzy / 17 ec2. manifest-declared units 59 (service 19+17, preview_service 9+7, dev_service 7), plus unregistered units (toys-host, up, 343-harness, bownser, tcpbot).
- **dns**: 50 derived records, 48 → cloudzy, 2 → ec2 (`api`, `add`). wildcards `*.preview` and `*.dev` → cloudzy. dns is both cutover lever and rollback lever while cloudzy lives.

### memory inventory (2026-12-23 ~18:21–18:25 cst, both boxes)

full inventory: `~/workspace/one-box-rss-inventory-2026-12-23.md` (per-unit rss/pss/swap-pss/footprint, cgroup, 24h caddy traffic). definitions: rss counts shared pages per process (sum overcounts); pss splits shared pages (honest resident total); footprint = pss + swap-pss (what a process owns if its swapped pages return). both boxes are swap-suppressed, so resident understates and footprint overstates; design caps footprint, not just residency.

| box | ram | avail | swap used | units | Σrss | Σpss | Σswap-pss | Σfootprint |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ec2 (2cpu) | 909mb | 319mb | 1412/4096mb | 52 | 540 | 400 | 1197 | 1597 |
| cloudzy (1cpu) | 961mb | 193mb | 963/2048mb | 53 | 803 | 525 | 860 | 1384 |
| **combined** | | | **2375mb** | **105** | **1342** | **925** | **2056** | **2981** |

- kernel/non-process on top: slab 112/127mb, pagetables ~17mb, cached 261/201mb. load at sample ec2 0.14, cloudzy 0.59 (1m); cpu is not the constraint anywhere. only casu-mcp (8.0% of a core in sample, ~8.4% avg over 6h), harness, caddy (cloudzy), and up moved in the 6s window; everything else 0.0–0.2%.
- runtime shape: 55 python units (footprint 1682, pss 453), 11 node (footprint 821, pss 192), 1 ruby (tcpbot, footprint 91), rest native/go/system. identical-code instances: 26× `app.py`, 7× `preview-server.py`, 3× `canonical-shell.mjs`, 3× `dev-server.py`, 2× caddy, 2× `player-api.js`, 2× `server.js`, 2× bownser. env-collapse alone removes roughly half the unit count (105 → ~45) before any laziness.
- traffic shape (24h caddy): ec2 31,495 req (api 28,578 polling-shaped, mcp 1,671, audio 605 req / 1,831mb); cloudzy 30,195 req across 153 hosts, long tail ~100 hosts under 100 req/day, many 1 req (scanners). a tenant touched <10×/day has no business resident. connection-held is not idle: tcpbot, gigglebitch-discord, bownser, hardchats-relay, casu-discord-admin show ~0 cpu but hold irc/discord/ws connections.
- cold units (swap ≫ pss, cpu/etime <0.1%: bgutil-pot, ssr-host, digest, registry-preview, blog-preview, aohell prod, markus-mirror, ransom-preview, dev-infra) are already effectively evicted by the kernel; laziness formalizes what swap is doing badly. fresh-restart units (<0.5h etime) have deploy-churn-inflated pss; do not size from them.

### three serving mechanisms, mixed today

1. **static dirs behind one shared process (already collapsed, keep).** `preview_mode: generic`, 38 projects: driver rsyncs to `/srv/preview/<label>/dist/`; one preview-host process routes by Host (footprint 47 across both copies, pss 4). some canonicals are plain caddy `file_server`; journal/essays/game canonical literally serve the preview dist.
2. **switch proxy.** switch state in sqlite on ec2 (36 switches, 30 prod / 6 preview); ssr router serves prod ingest bundle or fetches preview origin server-side with badge. canonical path for ~20 bundle hosts crosses boxes twice in preview mode (cloudzy caddy → ec2 ssr → cloudzy preview). canonical-shell variant deployed as three separate node units (blog :8091, aohell :8092, tunes :8093) running identical code, footprint 166, pss 62.
3. **duplicate processes per environment (the duplication to end).** infra ×3 (footprint 79, same `preview-server.py`), markus ×3 + judge, elicit ×2, aohell/blog/ransom prod+preview origins plus shells, tunes/player 5 procs footprint 425 (biggest property), casu server ×3 across boxes, ec2 api preview pairs ×7. dev: 7 duplicate units on cloudzy.
   - counterexamples proving the target shape already works: preview-docs and preview-wiki each serve preview **and** canonical from one process; vercel-shim serves 6 tenants (dashboard, projects-hub, rng, themes, music, daily) from one node process (footprint 72, pss 25); preview-host serves 61 caddy directives from one python process.

### where the resources actually go

- **ram is duplication-shaped**: 26× `app.py` footprint 688 / pss 216, 7× `preview-server.py` footprint 214 / pss 88, 3× canonical-shell footprint 166 / pss 62. marginal tenant in a shared runtime is its data/cache, not an interpreter each. python env-duplicates cost little resident ram because swapped out; their cost is swap pressure (2,375mb combined), wake latency, unit/port sprawl (~34 loopback ports cloudzy, ~30 ec2).
- **single-tenant footprints exceed any sane per-tenant budget**: ransom 204, budget/switch 148, gigglebitch-api 149, preview-player 145, player-api 117, tcpbot 91, casu-mcp 90, bgutil-pot 90, hardchats-relay 70, canonical-shell-tunes 68. eviction without footprint caps inherits today's swap behaviour on a smaller box: if ransom + budget + player + gigglebitch wake simultaneously at current footprint they alone are ~620mb.
- **disk is blobs and build trees, not env duplication**: ransom blobs 5.7G (verified identical copy on vm; cloudzy copy is the serving copy), music-audio 14G on ec2, preview trees 1.2G cloudzy / 471M ec2 (font/asset repetition per dist), duplicate rustup 1.2G, harness target 829M, venvs 1.3G across 8 on ec2, dead bownser+tcpbot trees 374M cloudzy. env data dirs are small (app dbs ≤0.75M each except art.sqlite3 65.8M ×2 identical, budget.db 5.4M, ssr ozmos.db 12.1M).

## memory architecture: fit 1gb by redesign

the host is the current ec2 t3.micro (909MiB usable). there is no larger shape in this spec; the superseded sizing option lives in the provenance twin. target: **Σpss < 700mb and Σrss < 700mb** on the one box, pss the binding accounting (rss reported alongside as sanity check, shared pages make its sum overcount). budgeted total 628mb pss, steady state without the spike pool ~532mb, leaving ~300mb of 1gb for kernel slab/pagetables + page cache.

| bucket | budget (mb pss) | contents |
|---|---:|---|
| system | 122 | caddy 60 (wildcard config, one instance), journald 20 (capped), tailscaled 27 (dropping it → 95 if public + tunnel suffices), systemd/dbus/polkit/rsyslog/ssh/cron 15, unattended/getty 0 (timer/mask) |
| static host-router | 35 | preview-host tenants (38 generic), docs/wiki, toys, canonical shells, ssr static path, all frontends (blog/aohell/ransom/player/infra/trackist dists), badge/noindex/token semantics |
| lazy python tenant host | 100 | base 25 + hot-module cap 75 (see classification L) |
| lazy node tenant host | 70 | base 30 + hot cap 40 (see classification L) |
| always-on stateful (named) | 205 | see classification A |
| socket-activated spike pool | 96 | one heavy at a time, concurrency-gated reserve, not steady residency (see classification K) |
| **total** | **628** | steady without spike ≈ 532 |

reaching the budget requires all three moves together: env-collapse (105 → ~45 units), S/L/K/A classification, and per-tenant footprint caps on the named bloated tenants. any one alone does not reach <700.

### classification: S / L / K / A

every property and unit carries a classification in the registry; unclassified is debt doctor names. classification is per tenant, and a property may split (static frontend S + api L + worker K).

- **S — static / router tenant.** no process. served by the single multi-tenant host-router (or caddy `file_server` where the router adds nothing) from per-env trees on disk. static-first is the default: if it can be a dist, it is a dist. tenants: 38 generic previews, docs/wiki, toys-host, canonical shells (router feature, 0 marginal), ssr static path, frontends for blog/aohell/ransom/player/infra/trackist.
- **L — lazy tenant module in a shared runtime host.** one lazy python tenant host and one lazy node tenant host, each a single process importing tenant modules on first hit and evicting on idle (below). marginal tenant cost is its data/cache, not an interpreter. python tenants: blog/cads/tasks/registry/discourse/affect/agenda/digest/elicit/vault/markus/aohell-api/ransom-api/casu/infra-api/budget-writer/tunes-add/trackist-projects/reaction-prosthesis/metapoiesis (registry may instead collapse to static file + router). node tenants: vercel-shim's 6 tenants, player-api, ssr modules. env (dev/preview/prod) is request data inside the tenant, never a second module instance per env unless isolation requires it and the blocker is named.
- **K — socket-activated spike.** own unit, started on demand by socket activation (systemd `.socket` or router-triggered start), idle shutdown after 10–15m without work, `MemoryMax` capped, one heavy spike at a time behind a concurrency gate (96mb pool). tenants: gigglebitch-renderer, bgutil-pot, kinesys, casu-dl, tunes-add bursts, gigglebitch-api if it cannot meet an L cap. cold-start latency is measured per tenant and recorded; a K tenant whose cold start breaks its use is reclassified with the reason named, not silently kept resident.
- **A — always-on stateful, named reason required.** own unit, resident by declaration in the registry with the held thing named (connection, subscription, spool). budget 205mb: casu-mcp 40 (hottest service on either box), tcpbot 30 (irc connection), hardchats-relay 25 (websocket relay), gigglebitch-discord 20, bownser 18 (irc; archive is an L candidate), 343-harness 22 + harness-gate 8 (auth boundary, socket-activatable), bidipoqo 15 (wake spool; timer+socket alternative), up 15 (audio streaming path, buffers capped; socket-activated alternative), casu-discord-admin 9, casu-gitlog 11. player library-subscribe folds into the node host as an always-on tenant, not its own process. an A tenant without a named reason, or whose reason lapses, is demoted to L/K.

### lazy hosts: shared runtime, idle eviction

- **one python host, one node host.** replaces 26× `app.py` and the node env-duplicates. tenants are modules with a declared entry, env-scoped request context, and no process-global mutable state that leaks across tenants or envs; a tenant that cannot meet this stays its own unit (K or A) with the blocker named in the registry.
- **import on first hit, evict on idle.** tenant module loads on first request; after 10–15m without a request the host drops the module, closes its db handles/caches, runs gc, and returns memory to the os (python: `malloc_trim`; node: heap cap + gc). eviction is by footprint against the host hot cap (python 75mb, node 40mb), not by tenant count: under pressure the coldest/largest idle tenants evict first, ahead of the timer.
- **host caps are hard.** each tenant host runs under cgroup `MemoryMax` at its bucket (python 100mb, node 70mb) so a leaking tenant degrades itself, not the box; host internal accounting attributes footprint per tenant (module + caches + db handles) and doctor reads it.
- **secrets and env stay partitioned inside the host**: per-env secret sets loaded per tenant/env, never merged into one process-global set readable across envs; vault is an L tenant with its own module and env partition (auth boundary inside the host is a named risk, accepted only with partition proof; failing that, vault is K/A own unit).

### per-tenant memory budgets and footprint caps

- every L/K/A tenant declares a footprint cap in the registry; the sum of A caps + host buckets + system + router + spike pool must stay ≤ 628mb budget (< 700 hard). a tenant over cap is a defect to fix, not a budget to raise.
- **cgroup `MemoryMax`** on every K and A unit and on both tenant hosts; `MemoryHigh` where soft pressure should reclaim before kill. spike pool additionally concurrency-gated to one heavy K at a time.
- **node heap cap**: `--max-old-space-size` per node host/unit sized to its cap, so v8 gcs instead of growing into swap.
- **allocator hygiene**: `MALLOC_ARENA_MAX=2` on python/native units, `malloc_trim` on evict/idle-exit, gc + module drop on idle-evict.
- **bounded caches**: every tenant cache/index is a bounded LRU with a declared byte cap; whole-db-in-heap is prohibited — sqlite with capped `mmap_size` and `cache_size`, queries over indexes, streaming responses with capped buffers (up/audio path named).
- **named cap work before the budget can be claimed**: ransom (204), budget/switch (148), gigglebitch-api (149), preview-player (145), player-api (117), tcpbot (91), casu-mcp (90), bgutil-pot (90), hardchats-relay (70). what budget and ransom actually hold in heap is not yet inspected — named unknown, inspected in the wave that moves each. caddy config shrink (158 site blocks → wildcards) should cut its 53–60mb pss, unmeasured until the router slice.
- journald capped (`SystemMaxUse` / rate limits) to its 20mb bucket; unattended-upgrades and getty to timer/mask, 0 resident.

### doctor memory checks

doctor gains, and names debt by tenant/unit:

- classification present for every registry property/unit; A without a named always-on reason; resident unit with no classification.
- Σpss and Σrss vs the <700mb target and the 628mb budget, per bucket (system/router/python host/node host/A/spike) vs bucket budget.
- per-tenant footprint vs declared cap; tenant-host hot-set footprint vs hot cap; idle L tenant still resident past 15m; K unit resident past idle shutdown.
- `MemoryMax` present on every K/A unit and both tenant hosts; node heap cap and `MALLOC_ARENA_MAX` present where required.
- spike concurrency > 1 heavy K resident; swap-in-use ceiling (sustained swap growth = budget failure, not normal operation).
- duplicate env units per property, routing table vs registry drift, per-env store presence (carried from the routing contract).

## target architecture

### one box, one caddy, one router

- **host**: ec2 t3.micro, 1gb, 75GB disk. cloudzy decommissions after waves verify; until then it is the rollback target.
- **caddy**: wildcard vhosts only — `*.preview`, `*.dev`, `*.toys`, canonical host list (or on-demand tls, toys precedent) — proxying to one host-router process, plus direct `file_server` for pure statics where the router adds nothing. replaces 106 + 52 hand-maintained site blocks (~3,500 caddyfile lines across both snapshots) with a generated routing table. caddy keeps: tls, encode (zstd/gzip, egress shape), access logs, reflectionbot binary block, security headers.
- **host-router**: one process, the single multi-tenant router (evolution of preview-host + ssr router/toggle + canonical-shell, whose logic already exists across those three). routing table generated from registry + ssr-projects + switch state — never hand-edited. per request it derives:
  - property from host label; environment from host suffix (`.dev` / `.preview` / canonical), or on canonical from switch state + `?env` override > cookie > switch (existing precedence, kept).
  - S tenants: serve prod bundle dir / `/srv/preview/<label>/dist` / `/srv/dev/<label>` by env, with badge, noindex, deploy-token, `x-served-from` semantics preserved.
  - L tenants: dispatch in-process via the python/node tenant host with env asserted in trusted request context (router-set, client-stripped).
  - K tenants: socket-activate / start on demand, proxy, let idle shutdown reap.
  - A tenants and auth-boundary units: proxy to the property's own unit with env asserted in a trusted header (router-set, client-stripped).
- **environment is data, not deployment topology**: per property, env selects {code version/tree, data dir, db file, secret set, passkey rp/store partition, log label}. dev/preview/prod trees coexist on disk (`/srv/<property>/{dev,preview,prod}` or existing layout mapped); driver deploy channels stay dev/preview/service exactly as now — only the serving side collapses. promotion dev→preview→prod remains oz-gated per environments rules; the router never promotes.

### one tenant per property, env-scoped request state

- env-duplicate instances collapse to one tenant per property: infra, markus, elicit, blog, aohell, ransom, casu, and the 7 ec2 api pairs. requirement: request-scoped env — host → env config, data dir, db handle, secret set, passkey rp — and no process-global mutable state that leaks across envs. properties that cannot meet this yet stay duplicated with the blocker named in the registry, not silently.
- canonical-shell ×3 → the router (identical code, config-only difference; first slice, below).
- preview-host ×2 + ssr-host → the router (static tenants, one instance).
- docs+wiki → S tenants of the router (already serve preview+canonical from one process each today).
- vercel-shim's 6 tenants → L tenants of the node host (existing multi-tenant shape kept, runtime shared); they do not become router modules — tenant code stays out of the front door, blast radius stays in the node host.
- shared statics: common assets (fonts ~20M repeated per dist, themes) served from one shared tree with content-hashed urls; per-property dists stop carrying copies. preview tree disk drops accordingly; exact saving measured at build, not asserted now.

### per-env data isolation

- separate data dir + db file per env wherever state exists (preview dbs are near-empty today; isolation is cheap). prod data never writable from dev/preview request paths; env assertion is router-made and services refuse env/data-dir mismatch.
- secrets per env from manifest `env_files` as now, loaded per tenant/env, never merged into one process-global set readable across envs.
- passkeys: **hostnames do not change**, so rp (= property host, per-host rule) does not change and no re-enrollment is forced, provided credential stores migrate and the tenant derives rp from Host per request. stores merge keyed by `rp_id` (rp already disambiguates) or stay per-env files; session cookies host-scoped, env sessions stay separate. collapsing envs to path prefixes or one host is rejected: it breaks every enrolled rp. music/dashboard passkey registry locations found before shim tenants move (named gap).

### what stays separate, and why

- **harness-gate**: auth boundary (allowlist proxy, operator token injection). separate A unit even on one box, socket-activatable.
- **343-harness**: A unit (footprint 22, pss 15), own unit, not a router tenant; 839M tree does not migrate wholesale.
- **stateful/long-lived workers (A)**: casu-mcp, tcpbot, hardchats-relay, gigglebitch-discord, bownser, bidipoqo, up, casu-discord-admin, casu-gitlog — each with its named held connection/spool/stream in the registry.
- **heavy/spiky work (K)**: gigglebitch-renderer, bgutil-pot, kinesys, casu-dl, tunes-add bursts, ransom render path if it cannot meet an L cap. socket-activated, `MemoryMax`, idle shutdown.
- **budget/switch writer**: switch reads in-router; flips/writes are an L tenant (bearer-gated). public router never holds write authority.
- **vm/delegate**: heavy render/stems/build work stays off-box per existing guardrails; ec2 is front + services, not build farm. duplicate rustup/toolchains do not migrate.

## sizing

credits: ~$111 remaining, ~159 days (2026-12-20 figures aged). gp3 $0.08/GB-mo, public ipv4 $3.65/mo.

| shape | all-in/mo | ~159d | verdict |
|---|---:|---:|---|
| t3.micro (1GiB) + 75GB (current, post-expansion) | ~$17.24 | ~$91 | the shape. fits credits; fits the workload only via the memory architecture above |

- ram: 1gb fixed. combined today is Σrss 1342 / Σpss 925 / Σfootprint 2981 across two boxes (196mb of the pss duplicated system); the <700mb target (628 budgeted, ~532 steady) is arithmetically reachable only with env-collapse + S/L/K/A classification + per-tenant footprint caps together. swapfile (4GB class) stays as spike absorber; swap is not ram and sustained working set above ram still crawls — sustained swap growth is a doctor-named budget failure.
- disk decision already made by expansion: 75GB stands. combined data need (music-audio 14G + ransom 6.1G + preview/dev trees ~1.5G + services/stores ~3G + os ~4G + swap) fits 75GB with headroom; growth is ingestion, monitored, tiering to object storage remains a later lever.
- egress: absorbed naive ~214GB/mo pre-compression; post-encode pace 48–108GB/30d. one box removes cross-box ssr detour traffic; audio egress stays the meter to watch. re-measure 2026-12-27 stands.
- cpu: cloudzy 1 core load ~0.2–0.59, ec2 2 vcpu load ~0.1–0.14; burstable baseline 0.4 vcpu, surplus charged. cpu is not the constraint; builds stay off-box. lazy cold starts spend cpu, which is the resource with headroom — that trade is the design.

## migration waves

each wave: counterpart on ec2 + token/health proof before dns, 24h observation, guardrails (mem_available ≥200MB, Σpss <700mb trajectory, load/core <0.7, disk free ≥15%) checked before next wave. rollback per property = dns/switch back to cloudzy while it lives; after decommission, rollback is bundle/switch state on ec2. dns/canonical/secrets moves are oz authority, never autonomous.

0. **now, no cutover**: backup cloudzy-only stores (passkey registries, ransom db, bownser archive, tcpbot art, shim tenant state, preview-host state) with restore proof; reconcile unregistered (343-harness, bownser, tcpbot, up, deck-edge, toys, approve) into registry or explicit drop list; assign every property/unit an S/L/K/A classification and footprint cap in the registry; confirm cloudzy renewal date in panel (oz account act).
1. **first slice: router + statics.** canonical-shell ×3 (blog/aohell/tunes, footprint 166 / pss 62) and preview-host (both copies, footprint 47 / pss 4; ec2 counterpart already verified 35/35 labels) fold into the single host-router on ec2, serving generic previews + canonical statics with badge/noindex/token/`x-served-from` semantics preserved. no dns flip required to prove it: router answers on ec2 loopback/preview labels first, shells and preview-host units stop only after proof. **measure, and record in the inventory file**: router rss/pss/footprint vs the 35mb bucket, caddy pss under wildcard config vs 60mb bucket, Σpss/Σrss delta on ec2, cold/warm latency per label, switch/badge behaviour per canonical host. slice is done when the three shell units and the ec2 preview-host are stopped, their hosts serve identically through the router, and measured router+caddy pss is inside bucket or the overage is named with its cause. flip `*.preview`/`*.dev` wildcards last in the wave, oz authority.
2. **lazy hosts + env-collapse, low-risk services**: python tenant host and node tenant host stand up with caps/eviction/accounting; docs/wiki S tenants; infra/markus/elicit L tenants env-routed; ec2 api preview pairs collapse into L tenants in place. passkey store migration proof here. per-tenant footprint caps verified by measurement before a tenant counts against the budget.
3. **canonical services + shim tenants**: vercel-shim 6 tenants as L tenants of the node host, ransom/blog/aohell/tunes frontends S + apis L (player-api L in node host, library-subscribe always-on tenant), per-property dns flips, oz authority each. ransom/budget heap inspection and cap work lands here at the latest.
4. **heavy/stateful**: A units (harness + gate, casu-mcp, tcpbot, hardchats-relay, gigglebitch-discord, bownser, bidipoqo, up) and K units (renderer, bgutil-pot, kinesys, casu-dl) move with `MemoryMax` + idle shutdown; or explicit delegate/vm placement per service.
5. **decommission cloudzy** only after all waves verified + oz call. caddy config, snapshots, registry hosting fields updated to one-box truth; doctor flags two-box assumptions and unclassified/resident-without-reason units as debt until clean.

## contract

- hostnames, env naming, deploy channels, switch semantics, badge/noindex/token behaviour unchanged for visitors and for oz.
- routing table is generated from registry; a property not in the registry does not route. unregistered structure is reconciled or dropped, never carried silently.
- env isolation is enforced at the router (asserted context/header, stripped from clients) and verified at the tenant (env/data-dir mismatch refused).
- memory budget is contract: Σpss <700mb and Σrss <700mb, 628mb budgeted / ~532mb steady, per-bucket and per-tenant caps in the registry, classification S/L/K/A for every tenant, A only with a named reason. a wave that busts its bucket does not proceed on the promise of a later wave.
- every wave leaves a working rollback and a named proof (token, health, log line, measured rss/pss); no wave claims live from deploy output alone.
- doctor memory checks as specified above; doctor names debt by tenant, never a bare total.

## open calls

1. 343-harness placement detail: ec2 A unit as budgeted, or vm/delegate if its tree/state demands it.
2. music-audio tiering to object storage (r2/b2) vs keep on ebs now that 75GB exists.
3. cloudzy renewal date confirmation and whether decommission deadline is forced or chosen.
4. which env-duplicate properties have process-global state blocking L-tenant collapse (audit per property in wave 2; blockers named in registry, fallback K/A own unit).
5. what ransom (footprint 204) and budget/switch (148) hold in heap, and the cap each can actually meet (inspection owed; budget claim waits on it).
6. tailscaled: keep at 27mb in the system bucket, or drop if public + tunnel suffices (system bucket 122 → 95).
