# one-box-optimization-plan provenance

- direction, attribution, quotes, dictation readings, and incident narrative for `one-box-optimization-plan.md` live here, not in the spec body.
- status of the design (proposed/ratified, what is inference) is stated in the spec status line; evidence for it accumulates here.
- origin: oz, 2026-12-23 19:04 cst, asked for an optimization plan for consolidating everything into ec2 and optimizing to fit what is available; earlier same evening oz ruled out the 2gb upgrade and named laziness as the default backend pattern (see one-box-consolidation provenance twin + kb/provenance/laziness.md).
- inputs: specs/one-box-consolidation.md (amended 1gb-fit), ~/workspace/one-box-rss-inventory-2026-12-23.md (live inventory 18:21-18:25 cst), registry lazy classification 47 entries (14 static / 27 lazy-module / 2 socket-activated / 4 always-on, doctor clean), kb/laziness.md.
- inference label: per-tenant caps, wave entry/exit criteria, timeline slice sizes, and the 8mb A-bucket overage finding are tacitus framing from inventory arithmetic, unratified until oz ratifies the plan.

## 2026-12-25 decisions

oz: tailscaled stays (delegate system), harness + vault on ec2, everything on ec2.
