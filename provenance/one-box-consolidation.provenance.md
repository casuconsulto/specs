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
