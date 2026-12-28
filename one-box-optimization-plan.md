# one-box optimization plan: consolidate into ec2 1gb

provenance: `spec-provenance/one-box-optimization-plan-provenance.md`.

status: ratified, 2026-12-23. execution plan for [one-box-consolidation.md](one-box-consolidation.md); nothing built by this document alone, no wave starts without its entry criteria and, where marked, oz authority. numbers are from the 2026-12-23 live inventory; targets are inference until measured at each gate.

provenance: [provenance/one-box-optimization-plan.provenance.md](provenance/one-box-optimization-plan.provenance.md)

## goal and hard constraints

everything casuconsulto serves runs on the existing ec2 t3.micro: 2 vcpu, 909MiB usable ram, 75GB disk. no ram upgrade. cloudzy (1 cpu, 961MiB) decommissions at the end; until then it is the rollback target.

- **memory contract**: Σpss < 700mb and Σrss < 700mb on ec2, budgeted 628mb pss, steady state ≈532mb, ~300mb left for kernel slab/pagetables + page cache. pss is binding; rss reported alongside.
- **laziness default** (kb/laziness): static-first, lazy modules with idle eviction, socket activation for spikes, always-on only with a named held thing. frontend may load eager; backend never.
- **hostnames do not change** (passkey rp = property host; no re-enrollment). environment is a routing label from host suffix, never duplicate processes.
- **dns / canonical flips / secrets moves are oz authority**, per property, never autonomous. preview-first and driver-token proof rules unchanged.
- a wave that busts its memory bucket does not proceed on the promise of a later wave.

## starting state (verified 2026-12-23 ~18:21–18:25 cst)

full data: `~/workspace/one-box-rss-inventory-2026-12-23.md`. definitions: pss = honest resident total; footprint = pss + swap-pss (what returns when swapped pages are touched); design caps footprint, not just residency.

| box | ram | avail | swap used | units | Σrss | Σpss | Σfootprint |
|---|---:|---:|---:|---:|---:|---:|---:|
| ec2 (2cpu) | 909mb | 319mb | 1412/4096mb | 52 | 540 | 400 | 1597 |
| cloudzy (1cpu) | 961mb | 193mb | 963/2048mb | 53 | 803 | 525 | 1384 |
| **combined** | | | **2375mb** | **105** | **1342** | **925** | **2981** |

- duplication is the waste: 26× `app.py` (footprint 688), 7× `preview-server.py` (214), 3× `canonical-shell.mjs` (166, pss 62), env pairs/triples everywhere. env-collapse alone: 105 → ~45 units.
- single-tenant footprints exceed any sane cap: ransom 204, gigglebitch-api 149, budget/switch 148, preview-player 145, player-api 117, tcpbot 91, casu-mcp 90, bgutil-pot 90, hardchats-relay 70. ransom+budget+player+gigglebitch waking together ≈620mb at current footprint — eviction without caps inherits today's swap behaviour on a smaller box.
- cpu is not the constraint (loads 0.14 / 0.59; only casu-mcp ~8.4% of a core). lazy cold starts spend cpu, the resource with headroom — that trade is the design.
- traffic: ~100 cloudzy hosts under 100 req/day. a tenant touched <10×/day has no business resident. connection-held (irc/discord/ws) is not idle.
- disk is solved: combined need ≈28G (music-audio 14G, ransom blobs 5.7G, preview/dev trees ~1.5G, services/stores ~3G, os ~4G) on 75GB. growth is ingestion only.
- registry classification is complete: 47 service entries declared — 14 static, 27 lazy-module, 2 socket-activated, 4 always-on with named reasons (doctor `always-on-*` clean). declarations are target shape; the lazy hosts and router do not exist yet, so 29 tenants still run as own units until their wave.

## memory budget ledger

the ledger is the contract. every bucket has a cap, an owner wave, and a measurement. caps are footprint ceilings per tenant (what it may own when hot), not simultaneous residency — host hot caps bound simultaneous residency inside each lazy host.

| bucket | budget pss | steady | contents | owner wave | measured by |
|---|---:|---:|---|---:|---|
| system | 122 | 122 | caddy 60, journald 20 capped, tailscaled 27, systemd/dbus/polkit/rsyslog/ssh/cron 15, unattended/getty 0 | 1, 4 | smaps_rollup per unit |
| static host-router | 35 | 35 | all S tenants, canonical shells, ssr static path, badge/noindex/token | 1 | router pss + latency per label |
| lazy python tenant host | 100 | ≤100 | base 25 + hot-module cap 75 | 2–3 | host pss, per-tenant accounting |
| lazy node tenant host | 70 | ≤70 | base 30 + hot cap 40 | 2–3 | host pss, per-tenant accounting |
| always-on named (A) | 205 | 205 | table below | 4 | per-unit pss vs cap |
| socket-activated spike pool (K) | 96 | 0 | one heavy at a time, concurrency-gated reserve | 4 | resident K count, pool pss |
| **total** | **628** | **≈532** | hard ceiling Σpss/Σrss < 700 | | doctor ledger check |

headroom accounting: 909 − 628 = 281mb for kernel slab (~112mb today on ec2), pagetables (~17mb), and page cache. if tailscaled drops (open call), system bucket 122 → 95 and headroom grows; the saving is banked, not spent.

ledger rules:

- sum of A caps + buckets must stay ≤628. a tenant over cap is a defect to fix, not a budget to raise.
- new tenant or cap raise requires a named offsetting saving in the same change, recorded in the registry.
- swapfile (4GB) stays as spike absorber only. sustained swap growth or swap-in rate above noise is a doctor-named budget failure, not normal operation.
- fresh-restart pss is deploy-churn-inflated; sizing measurements happen ≥1h after restart or after a forced idle-evict cycle.

## per-service target footprints

cap = footprint ceiling when hot (mb). "now" = footprint from inventory where measured (env copies merged); `—` = not separately measured, sized in its wave. S tenants cost 0 marginal (router bucket). L tenants share host hot caps: python 75mb simultaneous, node 40mb — individual caps may sum above the hot cap because eviction, not residency, is the bound; the hot cap is what the ledger charges.

### static (S) — router tenants, cap 0

approve, hardchats (frontend), sigsegv, euthymia, markus-judge, metapoiesis, rd2000-image-player, reaction-prosthesis, trackist, blog-shell, aohell-shell, tunes-shell, ssr-host, preview-host (cap 35 = the router bucket itself; the other 13 fold into it). plus 38 generic previews, docs, wiki, toys, and every property frontend dist (blog/aohell/ransom/player/infra/trackist).

optimization: shared asset tree (fonts ~20M repeated per dist, themes) with content-hashed urls; per-property dists stop carrying copies. saving measured at build, not asserted.

### lazy-module (L) — python host (base 25 + hot 75)

| tenant | now foot | cap | main optimization |
|---|---:|---:|---|
| ransom | 218 (api 204) | 40 | inspect heap first (named unknown); corpus/index to sqlite+mmap, bounded LRU, render path K if cap unmeetable |
| deploy-budget (switch writer) | 148 | 25 | inspect heap first (named unknown); reads move in-router, writer only; bounded caches |
| casu-api + casu-host-cloudzy | 108 (×3) | 30 | env-collapse 3→1 tenant; audit/registry payloads streamed, cached with byte cap |
| infra | 79 (×3) | 25 | env-collapse; static dist S + api L; collector payloads cached, age-labeled |
| blog + blog-api | 197 group | 25 | frontend S, shell→router, api L; env-collapse 5→1 |
| aohell | 76 group | 15 | frontend S, shell→router, api L |
| tasks | 74 (×2) | 12 | env-collapse |
| markus-mirror | 55 group | 15 | env-collapse; judge S |
| elicit | 38 (×2) | 15 | env-collapse; media thumbs static/file_server, never in heap |
| vault | 28 (×2) | 12 | own module, env-partitioned secrets; partition proof or demote to K/A own unit |
| discourse | 28 (×2) | 10 | env-collapse |
| cads | 27 (×2) | 10 | env-collapse |
| registry | 33 (×2) | 8 | or static file + router (preferred if freshness allows) |
| agenda / digest-api / affect-api | 32 group | 8 ea | small apis; digest cold by traffic |
| trackist-projects | 13 | 12 | already part of trackist; api L under trackist host |
| others declared L | — | 10 ea default | cap set from measurement in wave 2–3, default ceiling until then |

### lazy-module (L) — node host (base 30 + hot 40)

| tenant | now foot | cap | main optimization |
|---|---:|---:|---|
| player-prod + player-api | 425 group | 35 | frontend S; api L; library-subscribe always-on tenant inside host, not own proc; heap cap |
| dashboard, projects-hub, rng, themes, music, daily | shim 72 total | 12 ea | vercel-shim shape kept, runtime shared; passkey registry locations found before move |
| ssr modules | 65 (ssr-host) | in router | static path folds into router; dynamic ssr tenants capped 15 ea if any survive |

### socket-activated (K) — spike pool 96, one heavy at a time

| tenant | now foot | cap (MemoryMax) | notes |
|---|---:|---:|---|
| gigglebitch-renderer | 85 | 64 | idle shutdown 10m |
| gigglebitch-api | 149 | 48 | K only if L cap 25 unmeetable; heap inspection first |
| bgutil-pot | 90 | 48 | pure cold (6 cpu-s/257h) |
| kinesys | 36 | 40 | job-shaped |
| casu-dl | 11 | 32 | declared K |
| retention-pond | — | 32 | declared K |
| tunes-add | 40 | 32 | ingest bursts |

pool rule: concurrency gate admits one heavy K (cap ≥48) at a time; light K (≤32) may run beside it only if pool pss stays ≤96. cold-start latency measured per tenant and recorded; a K tenant whose cold start breaks its use is reclassified with reason named.

### always-on (A) — budget 205, named reason each

| tenant | now foot/pss | cap | held thing |
|---|---:|---:|---|
| casu-mcp | 90/32 | 40 | hottest service; mcp sessions. heap work: bounded caches, no whole-registry-in-heap |
| tcpbot | 91/27 | 30 | irc connection (ruby; arena/heap hygiene) |
| hardchats-relay | 70/19 | 25 | websocket relay |
| 343-harness | 22/15 | 22 | agent harness state (placement open call) |
| gigglebitch-discord (casu-clown) | 39/13 | 20 | discord gateway |
| bownser | 37/24 | 18 | irc; archive component → L |
| bidipoqo | 33/8 | 15 | wake spool; timer+socket alternative evaluated wave 4 |
| up | 39/9 | 15 | audio streaming; buffers capped; socket alternative evaluated wave 4 |
| casu-gitlog | 11/11 | 11 | webhook + in-memory rollup (declared) |
| casu-discord-admin | 9/8 | 9 | discord admin |
| harness-gate | 17/3 | 8 | auth boundary; socket-activatable |
| **sum of caps** | | **213** | 8 over bucket: wave 4 must find 8 (gate socket-activation or bidipoqo/up demotion) before A bucket is claimed |

unregistered today (toys-host, up, 343-harness, bownser, tcpbot, deck-edge, approve): wave 0 reconciles each into registry with classification + cap, or explicit drop list. a property not in the registry does not route.

## architecture: router + lazy hosts

### caddy (system bucket)

wildcard vhosts only — `*.preview`, `*.dev`, `*.toys`, canonical host list — proxying to the host-router, plus direct `file_server` for pure statics. replaces 106 + 52 hand blocks (~3,500 lines) with a generated routing table. caddy keeps tls, encode (zstd/gzip), access logs, bot block, security headers. config shrink should cut caddy pss below today's 53–60; measured wave 1, not asserted.

### host-router (35mb bucket)

one process, evolution of preview-host + ssr router/toggle + canonical-shell (logic already exists across the three). routing table generated from registry + switch state, never hand-edited. per request derives property from host label, environment from suffix (`.dev`/`.preview`/canonical) or canonical switch + `?env` > cookie > switch (existing precedence).

- S: serve per-env tree (`/srv/<property>/{dev,preview,prod}` or mapped existing layout), badge/noindex/deploy-token/`x-served-from` semantics preserved.
- L: dispatch to python/node tenant host with env asserted in trusted request context (router-set, client-stripped).
- K: socket-activate/start on demand, proxy, idle shutdown reaps.
- A / auth boundary: proxy to own unit, env in trusted header.
- switch reads in-router; switch writes are the deploy-budget L tenant (bearer-gated). public router never holds write authority.

### lazy tenant hosts (python 100 / node 70)

- tenants are modules: declared entry, env-scoped request context, per-env data dir/db/secret set, no process-global mutable state leaking across tenants or envs. a tenant that cannot meet this stays K/A own unit with blocker named in registry.
- import on first hit; idle-evict after 10–15m (drop module, close db handles/caches, gc, `malloc_trim` python / heap-cap gc node). eviction by footprint against hot cap, coldest/largest idle first under pressure, ahead of timer.
- host cgroup `MemoryMax` at bucket (100/70); internal per-tenant footprint accounting (module + caches + db handles) readable by doctor.
- secrets partitioned per tenant/env, never one process-global set. vault partition proof is a wave-2 gate.
- passkeys: hostnames unchanged → rp unchanged; credential stores migrate keyed by `rp_id` or stay per-env files; tenant derives rp from Host per request. session cookies host-scoped, env sessions separate.

### caps and hygiene, every tenant

- cgroup `MemoryMax` on both hosts, every K and A unit; `MemoryHigh` where soft reclaim should precede kill.
- node `--max-old-space-size` sized to cap; `MALLOC_ARENA_MAX=2` python/native; `malloc_trim` on evict/idle-exit.
- bounded LRU caches with declared byte caps; whole-db-in-heap prohibited — sqlite capped `mmap_size`/`cache_size`, indexed queries, streaming responses with capped buffers (up/audio named).
- journald capped to 20mb bucket; unattended-upgrades/getty timer/mask, 0 resident.
- idle polling metered (existing rule): polling-shaped api traffic (28,578 req/day ec2) audited wave 2 — poll intervals vs quota, pubsub/outbox where a tenant's wake pattern is self-inflicted.

## waves: entry / exit criteria

each wave: counterpart on ec2 + token/health proof before any dns move, 24h observation, guardrails checked before next wave (mem_available ≥200mb, Σpss on <700 trajectory, load/core <0.7, disk free ≥15%, swap-in rate at noise). rollback per property = dns/switch back to cloudzy while it lives.

### wave 0 — reconcile and back up (no cutover)

entry: this plan ratified.
work: backup cloudzy-only stores (passkey registries, ransom db, bownser archive, tcpbot art, shim tenant state, preview-host state) with restore proof; reconcile unregistered units into registry or drop list; confirm cloudzy renewal date (oz account act); heap inspection ransom + budget (what 204/148 actually hold); baseline measurement snapshot into inventory file.
exit: restore proof recorded; zero unregistered resident units unnamed; heap findings recorded with cap verdicts; renewal date known or explicitly unknown with deadline risk accepted by oz.

### wave 1 — router + statics

entry: wave 0 exit.
work: host-router on ec2 folds canonical-shell ×3 (foot 166/pss 62) + preview-host ×2 (47/4) + ssr static path; wildcard caddy config generated; router answers on ec2 loopback/preview labels first, no dns flip to prove. shared asset tree for dists.
exit: three shell units + ec2 preview-host stopped; their hosts serve identically through router (badge/noindex/token/switch verified per canonical host); measured router pss ≤35 and caddy pss ≤60, or overage named with cause and offset; Σpss delta recorded. `*.preview`/`*.dev` wildcard flip last, oz authority.

### wave 2 — lazy hosts + env-collapse, low-risk

entry: wave 1 exit; vault partition design reviewed.
work: python + node tenant hosts with caps/eviction/accounting; docs/wiki S; infra/markus/elicit L env-routed; ec2 api preview pairs collapse in place; tasks/registry/discourse/cads/agenda/digest/affect L; passkey store migration proof; polling audit.
exit: env-duplicate units for moved properties stopped; per-tenant footprint ≤ cap measured (≥1h post-restart); idle L tenant evicts ≤15m proven; host pss ≤ bucket under a synthetic wake-all test (every L tenant hit once, then idle); passkey login proven per moved property; vault partition proof or vault demoted K/A.

### wave 3 — canonical services + shim tenants

entry: wave 2 exit.
work: vercel-shim 6 tenants → node host; ransom/blog/aohell/player frontends S + apis L with cap work landed; deploy-budget writer L; casu env-collapse; per-property dns flips, oz authority each.
exit: each flipped property token/health-verified on canonical, 24h observation clean; ransom ≤40, budget ≤25, player-api ≤35 measured hot; cloudzy canonical count trending to zero with named remainder.

### wave 4 — heavy/stateful (A + K)

entry: wave 3 exit.
work: A units move with caps (casu-mcp, tcpbot, hardchats-relay, gigglebitch-discord, bownser, harness+gate, bidipoqo, up, discord-admin, gitlog); K units socket-activated with MemoryMax + idle shutdown + concurrency gate; bidipoqo/up/gate demotion evaluation; journald cap; tailscaled keep/drop (oz call).
exit: A Σpss ≤205 (the 8mb overage found); spike pool proven: two heavy K triggered together, one queues, pool pss ≤96, cold starts recorded; every A reason still true or tenant demoted.

### wave 5 — decommission cloudzy

entry: waves 1–4 exit, oz call.
work: final dns sweep, cloudzy snapshot retained per retention call, registry hosting fields to one-box truth, caddy config final, doctor two-box-assumption checks clean.
exit: Σpss and Σrss <700 measured over 7 days including a deploy burst and a wake-all test; swap-in at noise; mem_available ≥200mb sustained; doctor ledger green. only then is the budget claimed.

## measurement gates

- **instrument**: smaps_rollup collector (inventory method) run per wave and on doctor schedule; per-unit rss/pss/swap-pss/footprint, cgroup, 24h caddy traffic. results appended to the inventory file, dated.
- **doctor ledger checks** (build wave 1–2): classification present; A reason present; Σpss/Σrss vs 700/628; per-bucket vs budget; per-tenant footprint vs cap; host hot-set vs hot cap; idle L resident >15m; K resident past idle shutdown; MemoryMax/heap-cap/arena presence; spike concurrency >1; sustained swap growth; duplicate env units; routing table vs registry drift.
- **wake-all test**: scripted hit on every L/K tenant, measure peak Σpss and settle time; run at wave 2, 3, 5 exits. peak must stay <700 with spike gate active.
- **deploy-burst test**: simultaneous redeploy of the five largest tenants (the 2026-12-23 thrash shape); load/core and p95 latency recorded; no 5xx from memory pressure.
- **latency**: cold/warm p50/p95 per tenant class recorded per wave; K cold start budget named per tenant before its move.

## rollback

- per property, while cloudzy lives: dns/switch back to cloudzy; cloudzy units stay installed and startable until wave 5, stopped only after their property's 24h observation.
- per wave: previous routing table + registry snapshot retained; router serves old table on revert flag.
- data: per-env stores migrate copy-first, source untouched until observation passes; passkey stores dual-read during wave 2–3.
- after decommission: rollback is bundle/switch state on ec2 + retained cloudzy snapshot restore (named, slower, oz call).
- abort criteria any wave: mem_available <100mb sustained, swap-in storm, canonical 5xx attributable to the move, passkey login failure. abort = rollback that property, record cause, do not push through.

## timeline slices

relative slices, each independently shippable and measurable; calendar depends on oz flip authority and observation windows, not build time alone.

| slice | contents | size |
|---|---|---|
| 0a | backups + restore proof, registry reconcile | 1 session |
| 0b | ransom + budget heap inspection, cap verdicts | 1 session |
| 1a | host-router serving statics on ec2 loopback, parity tests | 2–3 sessions |
| 1b | shells + preview-host fold, wildcard caddy, measurement | 1 session + 24h obs |
| 2a | python tenant host + accounting + eviction, 3 pilot tenants | 2 sessions |
| 2b | node tenant host, shim-shape pilot | 1–2 sessions |
| 2c | env-collapse batch (infra/markus/elicit/api pairs/small apis), passkey proof | 2 sessions + 24h obs |
| 3a | cap work ransom/budget/player, heap fixes | 2–4 sessions (unknown until 0b) |
| 3b | canonical flips per property | 1 session per flip batch + 24h obs each |
| 4a | A units move + caps | 2 sessions |
| 4b | K socket activation + spike gate | 1–2 sessions |
| 5 | decommission + 7-day ledger proof | 1 session + 7d obs |

critical path: 0b → 3a (cap unknowns), 1a → everything (router), 2a → 2c/3b. cloudzy renewal date (wave 0) may force slice order; if deadline is real, waves 1+3 statics/canonicals jump ahead of 2c polish.

## risks

- **footprint caps unproven**: ransom/budget/player heap contents unknown until 0b; if caps need rewrites, 3a grows. mitigation: inspection first, K demotion as pressure valve.
- **env leakage in collapsed tenants**: process-global state cross-env. mitigation: per-property audit wave 2, env assertion + mismatch refusal, blockers named, K/A fallback.
- **vault in shared host**: auth boundary inside python host. mitigation: partition proof gate, else own unit.
- **passkey store migration**: login breakage. mitigation: hostnames unchanged, dual-read, per-property proof before flip.
- **single point of failure**: accepted shape; mitigated by backups, retained snapshot, rollback bundles.
- **cloudzy deadline**: renewal unknown, possibly ~2027-01-02 inferred. mitigation: wave 0 confirmation, slice reordering rule above.
- **cold-start latency**: K/L first-hit cost. mitigation: measured budgets, reclassification with reason, cpu headroom is the trade.
- **egress**: audio meter unchanged by consolidation; re-measure 2026-12-27 stands.

## contract

- hostnames, env naming, deploy channels, switch semantics, badge/noindex/token behaviour unchanged for visitors and for oz.
- routing table generated from registry; unregistered does not route.
- memory ledger is contract: buckets and caps above, doctor-enforced, offsets named for any raise.
- every wave leaves working rollback and named proof (token, health, measured pss); no wave claims live from deploy output alone.
- laziness declarations stay current: classification or cap change lands in registry in the same change as the code.

## open calls

resolved 2026-12-25: tailscaled stays (delegate system; 27mb stays in system bucket, no banked saving). 343-harness on ec2 as budgeted A unit. vault on ec2; shared python host only with partition proof, else own unit on ec2. everything consolidates onto ec2.

still open:

1. cloudzy renewal date confirmation (oz account act) — forced deadline or chosen.
2. music-audio tiering to object storage vs ebs (disk headroom makes this optional).
3. cloudzy snapshot retention after decommission.
