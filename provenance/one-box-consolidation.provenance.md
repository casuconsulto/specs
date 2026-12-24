# one-box-consolidation provenance

- direction, attribution, quotes, dictation readings, and incident narrative for `one-box-consolidation.md` live here, not in the spec body.
- status of the design (proposed/ratified, what is inference) is stated in the spec status line; evidence for it accumulates here.

## originating direction

oz, 2026-12-23 01:22 cst, main chat, verbatim: "we need tk come up with a plan to make this all work on one place. dev preview and prod environments can all be served by one system rather than separate systems for starters"

dictation reading: "tk" = "to". plain mistyping/dictation noise with clear intended meaning; not gibberish, not collected (oz ruling 2026-12-22 ~23:05 cst).

## context that prompted it, same hour

- oz 01:13 cst: "man we need more storage" — ec2 disk 85% / cloudzy disk near tripwire after hourly casu maintenance flagged cloudzy storage near (14% free, ~1.8d projection). audit reclaimed cloudzy 87%→74%; ec2 content-bound (music-audio ingestion).
- storage options checked: ebs expansion nearly free inside credit window; ransom blobs sole-copy claim corrected — oz: "don't you have a copy of the blobs . locally" / "because mu communicates with you to do that" — verified identical vm copy (603 files, 6,065,491,288 bytes, manifest hash identical). cloudzy copy is serving copy, not sole copy.
- oz 01:15–01:19 cst walked the ram question: disk expand changes overall cost against t3a.small credit fit; swap expansion possible; 100gb pricing; "I want the extra 1gb of ram but what would that in all reality even buy us honestly" — answer: cloudzy absorption, not ec2 comfort. then: "what services does cloudzy run" (47 units, swap-overcommitted) and "why have you been putting stuff into cloudzy and not ec2?" — historical split (cloudzy front door, ec2 api/audio, egress + disk reasons), then inertia.
- parallel lane during spec inventory: oz approved ec2 ebs 30→75gb expansion 01:23 cst, executed online, ~46g available after. spec sizing table reflects post-expansion disk; 40gb t3a.small shape is now historical because ebs cannot shrink.

## evidence base

- live inventories 2026-12-23 ~07:22–07:30 utc, read-only ssh both boxes: units/rss/swap/disk/caddy vhosts, duplicate env processes named with numbers. rss is a moving snapshot under swap pressure; ranges named in spec.
- registry/deploy inventory from disk: `~/workspace/deploy-budget/registry.json` (72 projects), driver docs, casu snapshots (dns 2026-12-23T06:41Z derived, switches 2026-12-22), kb/cloudzy-migration, kb/ec2-upsize, kb/environments, kb/auth.
- prior plan this supersedes/extends: kb/cloudzy-migration waves (oz 2026-12-19 plan-now/execute-on-trigger; readiness inventory 2026-12-20). this spec adds the env-as-routing collapse (one process per property, host-router) on top of the wave migration; wave order and guardrails carry over.
- everything in the spec body beyond oz's direction above is tacitus inference, unratified, until oz or a build slice ratifies it at point of use. open calls are oz's.

## 1gb-fit ruling, 2026-12-23 18:20 cst

oz ruled 2026-12-23 18:20 cst: no 2gb upgrade; fit 1gb by redesign — less memory, not everything running. (relayed to the amending agent as a paraphrase of oz's ruling; oz's verbatim words were not included in the relay, so no quote is fabricated here. parent/main chat: replace this parenthetical with the verbatim quote from the 18:20 message when amending next.)

effect on the spec body, same day: the 2gb sizing option is removed as a live choice (superseded text below), ram is fixed at the current 1gb t3.micro, and a memory architecture section is added — single multi-tenant router, static-first, lazy python + node tenant hosts on shared runtimes, socket activation/on-demand with 10–15m idle shutdown/eviction, per-tenant memory budgets/footprint caps (`MemoryMax`, node heap cap, malloc arena/trim, bounded caches, sqlite mmap), S/L/K/A classification, Σrss/Σpss <700mb targets (628mb budgeted, ~532mb steady), doctor memory checks, and a defined first slice (canonical-shell ×3 + preview-host into the router, measured).

evidence base for the amendment: `~/workspace/one-box-rss-inventory-2026-12-23.md`, measured 2026-12-23 ~18:21–18:25 cst (casu triage + ssh collectors, /proc smaps_rollup pss/swap-pss, cgroup units, 24h caddy logs). combined both boxes: Σrss 1342mb, Σpss 925mb, Σfootprint (pss+swap-pss) 2981mb, swap 2375mb in use, 105 units. target design in the inventory: 628mb total pss budgeted, ~532mb steady without the 96mb socket-activated spike pool. the classification, budgets, and cap list in the spec body come from that inventory; they are tacitus design under oz's ruling, unratified in detail until a build slice measures them.

## superseded: 2gb sizing option (removed from spec body 2026-12-23)

the original spec (2026-12-23 ~01:22 cst direction, first formalization) left ram as an open sizing call. superseded by the 18:20 cst ruling above; preserved here so the body carries current rule only.

original sizing table rows, verbatim:

| shape | all-in/mo | ~159d | verdict |
|---|---:|---:|---|
| t3.micro (1GiB) + 75GB (current, post-expansion) | ~$17.24 | ~$91 | fits credits; ram inherits swap behaviour, consolidation headroom thin |
| t3a.small (2GiB) + 40GB | $20.57 | ~$108 | fits only if egress ≤100GB/mo; disk now already 75GB, cannot shrink |
| t3a.small (2GiB) + 75GB | ~$23.37 | ~$123 | ~$12 past credits, small cash tail |
| 4GiB any family | — | credits exhaust ~day 92–109 | not purchasable for full window |

original ram paragraph, verbatim: "ram is the open sizing call: combined working set (cloudzy ~673MiB rss + ec2 ~550–740MiB rss, both swap-suppressed) exceeds 1GiB honestly and fits 2GiB with the env-duplicate and shell collapses removing ~150–250MiB of node/python duplication. swapfile (4GB class) stays as spike absorber either way; swap is not ram and sustained working set above ram still crawls."

original open call 1, verbatim: "ram: stay micro + swap and accept swap behaviour, or t3a.small + 75GB with ~$12 cash tail past credits. (dec 27 egress re-measure informs, does not decide alone.)"

also superseded in the same amendment: original open call "vercel-shim tenants: stay one separate process, or become router modules" — resolved by classification: L tenants of the lazy node tenant host, not router modules. original "one process per property" framing — replaced by one tenant per property (S/L/K/A); a property's own process is now the K/A case, not the default. original starting-state claim "consolidated box needs materially more than 1GiB or inherits swap behaviour" — replaced by the 18:21–18:25 inventory numbers and the cap/eviction design; the swap-behaviour warning survives as the doctor swap-ceiling check.
