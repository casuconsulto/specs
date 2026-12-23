# one box: dev/preview/prod as routing, not duplicate systems

status: proposed, 2026-12-23. discussion formalized; nothing built, no build authorization implied by this document alone. design beyond the originating direction is unratified inference until ratified at point of use.

provenance: [provenance/one-box-consolidation.provenance.md](provenance/one-box-consolidation.provenance.md)

## idea in one paragraph

everything casuconsulto serves — dev, preview, and prod — runs on one box, behind one caddy, with environment as a routing label derived from the hostname, not as duplicate processes, duplicate unit files, and a second host. a property is one service (or one static tree set) that answers for `<property>.dev`, `<property>.preview`, and `<property>` canonical, selecting code version, data directory, and secrets by environment per request. the two-box split (cloudzy front door + ec2 api/audio) and the per-environment process duplication both end; what stays separate stays separate for a named reason (auth boundary, stateful worker, heavy render), not by historical accident.

## verified starting state (2026-12-23 ~01:22 cst, live inventory)

### boxes

- **cloudzy**: 1 cpu, 961MiB ram (~297MiB available, 986/2047MiB swap used), 24G disk 74% used 6.3G free, 51 units running (34 app incl. caddy), caddy 106 site blocks (49 preview, 46 canonical/other, 8 dev, 2 toys, 1 :80), 139 reverse_proxy directives. payment unreliable; renewal boundary unknown, possibly ~2027-01-02 (inference, unconfirmed).
- **ec2**: t3.micro, 2 vcpu, 909MiB ram, swap-bound (1.0–1.2GiB swap in use), 62 units (37 custom app), caddy 52 vhost blocks (39 preview, 13 canonical/other) plus the `api.casuconsulto.click` mega-vhost multiplexing ~30 path handles. disk expanded 30→75GB online 2026-12-23 ~01:23 cst (parallel lane, oz-approved): ~72G total, ~46G available, 36% used. disk is no longer the constraint; ram is.
- **registry**: 72 projects in `~/workspace/deploy-budget/registry.json`. service specs split 23 cloudzy / 17 ec2. manifest-declared units 59 (service 19+17, preview_service 9+7, dev_service 7), plus unregistered units (toys-host, up, 343-harness, bownser, tcpbot).
- **dns**: 50 derived records, 48 → cloudzy, 2 → ec2 (`api`, `add`). wildcards `*.preview` and `*.dev` → cloudzy. dns is both cutover lever and rollback lever while cloudzy lives.

### three serving mechanisms, mixed today

1. **static dirs behind one shared process (already collapsed, keep).** `preview_mode: generic`, 38 projects: driver rsyncs to `/srv/preview/<label>/dist/`; one preview-host process (8.0MiB rss cloudzy, 3.5MiB ec2 counterpart) routes by Host. some canonicals are plain caddy `file_server`; journal/essays/game canonical literally serve the preview dist.
2. **switch proxy.** switch state in sqlite on ec2 (36 switches, 30 prod / 6 preview); ssr router serves prod ingest bundle or fetches preview origin server-side with badge. canonical path for ~20 bundle hosts crosses boxes twice in preview mode (cloudzy caddy → ec2 ssr → cloudzy preview). canonical-shell variant deployed as three separate node units (blog :8091, aohell :8092, tunes :8093) running identical code, combined 81.9MiB rss.
3. **duplicate processes per environment (the duplication to end).** infra ×3 (dev/preview/prod, 46.8MiB rss total, same `preview-server.py`), markus ×3 + judge, elicit ×2, aohell/blog/ransom prod+preview origins plus shells, tunes 4 procs ~130.6MiB rss (biggest property), casu `app.py` ×3 across boxes, ec2 api preview pairs ×7 (blog/cads/casu/discourse/player-api/registry/tasks; preview halves 55.3MiB rss + ~120MiB swap). dev: 7 duplicate units on cloudzy.
   - counterexamples proving the target shape already works: preview-docs and preview-wiki each serve preview **and** canonical from one process; vercel-shim serves 6 tenants (dashboard, projects-hub, rng, themes, music, daily) from one node process (48.8MiB rss); preview-host serves 61 caddy directives from one python process.

### where the resources actually go

- **ram is node-shaped on cloudzy**: 6 node processes ≈ 201MiB rss of 961MiB (vercel-shim, 3 canonical shells, player-prod, preview-player child). python env-duplicates cost little resident ram because swapped out; their cost is swap pressure (986MiB), wake latency, unit/port sprawl (~34 loopback ports cloudzy, ~30 ec2).
- **ec2 idle rss understates need**: app units 422MiB rss + system 131MiB post-pressure, Σ cgroup peaks ~3.0GiB non-simultaneous, 1.0–1.2GiB swap in use. consolidated box needs materially more than 1GiB or inherits swap behaviour.
- **disk is blobs and build trees, not env duplication**: ransom blobs 5.7G (verified identical copy on vm; cloudzy copy is the serving copy), music-audio 14G on ec2 (58% of ec2 used pre-expansion), preview trees 1.2G cloudzy / 471M ec2 (font/asset repetition per dist), duplicate rustup 1.2G, harness target 829M, venvs 1.3G across 8 on ec2, dead bownser+tcpbot trees 374M cloudzy. env data dirs are small (app dbs ≤0.75M each except art.sqlite3 65.8M ×2 identical, budget.db 5.4M, ssr ozmos.db 12.1M).

## target architecture

### one box, one caddy, one router

- **host**: ec2 (credits, already holds api/audio/budget/switch state), sized per §sizing. cloudzy decommissions after waves verify; until then it is the rollback target.
- **caddy**: wildcard vhosts only — `*.preview`, `*.dev`, `*.toys`, canonical host list (or on-demand tls, toys precedent) — proxying to one host-router process, plus direct `file_server` for pure statics where the router adds nothing. replaces 106 + 52 hand-maintained site blocks (~3,500 caddyfile lines across both snapshots) with a generated routing table. caddy keeps: tls, encode (zstd/gzip, egress shape), access logs, reflectionbot binary block, security headers.
- **host-router**: one process (evolution of preview-host + ssr router/toggle + canonical-shell, whose logic already exists across those three). routing table generated from registry + ssr-projects + switch state — never hand-edited. per request it derives:
  - property from host label; environment from host suffix (`.dev` / `.preview` / canonical), or on canonical from switch state + `?env` override > cookie > switch (existing precedence, kept).
  - static properties: serve prod bundle dir / `/srv/preview/<label>/dist` / `/srv/dev/<label>` by env, with badge, noindex, deploy-token, `x-served-from` semantics preserved.
  - service properties: proxy to the property's one service process with env asserted in a trusted header (router-set, client-stripped), or dispatch in-process for tenants.
- **environment is data, not deployment topology**: per property, env selects {code version/tree, data dir, db file, secret set, passkey rp/store partition, log label}. dev/preview/prod trees coexist on disk (`/srv/<property>/{dev,preview,prod}` or existing layout mapped); driver deploy channels stay dev/preview/service exactly as now — only the serving side collapses. promotion dev→preview→prod remains oz-gated per environments rules; the router never promotes.

### one process per property, env-scoped request state

- env-duplicate instances collapse to one process per property: infra, markus, elicit, blog, aohell, ransom, casu, and the 7 ec2 api pairs. requirement: request-scoped env — host → env config, data dir, db handle, secret set, passkey rp — and no process-global mutable state that leaks across envs. properties that cannot meet this yet stay duplicated with the blocker named in the registry, not silently.
- canonical-shell ×3 → the router (identical code, config-only difference; first collapse, trivial).
- docs+wiki → one process, two tenants (same code, mode from host).
- vercel-shim tenant set moves as one process (existing rule); folding tenants into the router as modules is a later decision — merges secrets/blast radius of 6 tenants into the front door, not free.
- shared statics: common assets (fonts ~20M repeated per dist, themes) served from one shared tree with content-hashed urls; per-property dists stop carrying copies. preview tree disk drops accordingly; exact saving measured at build, not asserted now.

### per-env data isolation

- separate data dir + db file per env wherever state exists (preview dbs are near-empty today; isolation is cheap). prod data never writable from dev/preview request paths; env header is router-asserted and services refuse env/data-dir mismatch.
- secrets per env from manifest `env_files` as now, loaded per env, never merged into one process-global set readable across envs.
- passkeys: **hostnames do not change**, so rp (= property host, per-host rule) does not change and no re-enrollment is forced, provided credential stores migrate and the one process derives rp from Host per request. stores merge keyed by `rp_id` (rp already disambiguates) or stay per-env files; session cookies host-scoped, env sessions stay separate. collapsing envs to path prefixes or one host is rejected: it breaks every enrolled rp. music/dashboard passkey registry locations found before shim set moves (named gap).

### what stays separate, and why

- **harness-gate**: auth boundary (allowlist proxy, operator token injection). separate process even on one box.
- **343-harness**: heavy, unregistered, 839M tree; moves as its own unit or stays delegate — sizing call, not router tenant.
- **stateful/long-lived workers**: hardchats-relay, casu-clown/gigglebitch (3 units), bownser (3 units), retention-pond, player-api + player-prod (one store, stateful), ransom render path, kinesys jobs, tcpbot. one box, own units.
- **budget/switch writer**: switch reads in-router; flips/writes stay bearer-gated service. public router never holds write authority.
- **vm/delegate**: heavy render/stems/build work stays off-box per existing guardrails; ec2 is front + services, not build farm. duplicate rustup/toolchains do not migrate.

## sizing

credits: ~$111 remaining, ~159 days (2026-12-20 figures aged). gp3 $0.08/GB-mo, public ipv4 $3.65/mo.

| shape | all-in/mo | ~159d | verdict |
|---|---:|---:|---|
| t3.micro (1GiB) + 75GB (current, post-expansion) | ~$17.24 | ~$91 | fits credits; ram inherits swap behaviour, consolidation headroom thin |
| t3a.small (2GiB) + 40GB | $20.57 | ~$108 | fits only if egress ≤100GB/mo; disk now already 75GB, cannot shrink |
| t3a.small (2GiB) + 75GB | ~$23.37 | ~$123 | ~$12 past credits, small cash tail |
| 4GiB any family | — | credits exhaust ~day 92–109 | not purchasable for full window |

- disk decision already made by expansion: 75GB stands. combined data need (music-audio 14G + ransom 6.1G + preview/dev trees ~1.5G + services/stores ~3G + os ~4G + swap) fits 75GB with headroom; growth is ingestion, monitored, tiering to object storage remains a later lever.
- ram is the open sizing call: combined working set (cloudzy ~673MiB rss + ec2 ~550–740MiB rss, both swap-suppressed) exceeds 1GiB honestly and fits 2GiB with the env-duplicate and shell collapses removing ~150–250MiB of node/python duplication. swapfile (4GB class) stays as spike absorber either way; swap is not ram and sustained working set above ram still crawls.
- egress: absorbed naive ~214GB/mo pre-compression; post-encode pace 48–108GB/30d. one box removes cross-box ssr detour traffic; audio egress stays the meter to watch. re-measure 2026-12-27 stands.
- cpu: cloudzy 1 core load ~0.2, ec2 2 vcpu load ~0.1; burstable baseline 0.4 vcpu, surplus charged. cpu is not the constraint; builds stay off-box.

## migration waves

each wave: counterpart on ec2 + token/health proof before dns, 24h observation, guardrails (mem_available ≥200MB, load/core <0.7, disk free ≥15%) checked before next wave. rollback per property = dns/switch back to cloudzy while it lives; after decommission, rollback is bundle/switch state on ec2. dns/canonical/secrets moves are oz authority, never autonomous.

0. **now, no cutover**: backup cloudzy-only stores (passkey registries, ransom db, bownser archive, tcpbot art, shim tenant state, preview-host state) with restore proof; reconcile unregistered (343-harness, bownser, tcpbot, up, deck-edge, toys, approve) into registry or explicit drop list; confirm cloudzy renewal date in panel (oz account act).
1. **router + statics**: host-router on ec2 serving generic previews + canonical statics (preview-host counterpart already verified 35/35 labels); canonical-shell ×3 collapse into router; flip `*.preview`/`*.dev` wildcards last in wave.
2. **env-collapse, low-risk services**: docs/wiki one process; infra/markus/elicit one process env-routed; ec2 api preview pairs collapse in place. passkey store migration proof here.
3. **canonical services + shim set**: vercel-shim tenants as one process, ransom/blog/aohell/tunes origins env-collapsed, per-property dns flips, oz authority each.
4. **heavy/stateful**: harness + gate, player, kinesys, gigglebitch/bownser/tcpbot units, deck-edge; or explicit delegate/vm placement per service.
5. **decommission cloudzy** only after all waves verified + oz call. caddy config, snapshots, registry hosting fields updated to one-box truth; doctor flags two-box assumptions as debt until clean.

## contract

- hostnames, env naming, deploy channels, switch semantics, badge/noindex/token behaviour unchanged for visitors and for oz.
- routing table is generated from registry; a property not in the registry does not route. unregistered structure is reconciled or dropped, never carried silently.
- env isolation is enforced at the router (asserted header, stripped from clients) and verified at the service (env/data-dir mismatch refused).
- every wave leaves a working rollback and a named proof (token, health, log line); no wave claims live from deploy output alone.
- doctor gains one-box checks: duplicate env units per property, routing table vs registry drift, per-env store presence, swap-in-use ceiling.

## open calls

1. ram: stay micro + swap and accept swap behaviour, or t3a.small + 75GB with ~$12 cash tail past credits. (dec 27 egress re-measure informs, does not decide alone.)
2. 343-harness placement: ec2 unit, vm/delegate, or replacement box.
3. vercel-shim tenants: stay one separate process, or become router modules.
4. music-audio tiering to object storage (r2/b2) vs keep on ebs now that 75GB exists.
5. cloudzy renewal date confirmation and whether decommission deadline is forced or chosen.
6. which env-duplicate properties have process-global state blocking collapse (audit per property in wave 2; blockers named in registry).
