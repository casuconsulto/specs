# trackist project instruments — provenance

- 2026-12-23 ~22:10 cst oz, after asking what trackist mcp endpoints are exposed: "it needs to be able to associate instruments, etc, with projects. that way i could have you build something and open it up and have it actually BE something. so we may need to expand the api surface as well as the mcp surface"
- tacitus verified current state in code (backend opaque json, converter discards instrument fields beyond name, identical generated saw per instrument) and proposed the two-phase shape: parametric synth instruments first (no storage change), content-addressed sample asset store second, base64-in-json and sample-by-url rejected, stale-proposal overwrite named as a footgun.
- 2026-12-23 ~22:15 cst oz chose: "spec both phases (synth + sample assets) before building".
- everything beyond that — schema fields, validation strictness split, caps (10mb/500mb), public-by-hash read, tool names, patch kinds, base-version guard, rollout order — is tacitus design, unratified until oz ratifies the spec. open calls in the spec body carry the decisions that are oz's.
