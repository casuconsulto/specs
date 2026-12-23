# triage-service provenance

- oz, 2026-12-23 00:43 cst (relayed via parent agent): "mcp connector
  for triage + pulling box info; infra already does it, generalize
  into service, expose api, mcp against it."
- tacitus inference, unratified: api contract shape, gap list beyond
  the verified existing surfaces, grow-server-casu recommendation,
  log-tail/caddy open calls, no-actions-v1 boundary.
- verified existing surfaces 2026-12-23 by reading
  `casu/server/app.py`, `casu/kb/host-audit.md`, `casu/kb/server.md`,
  `casu/src/delegate.js` and curling both hosts' status/units/audit
  endpoints live.
- first slice built same night under parent-agent brief: `casu triage`
  verb + casu mcp triage tools over existing surfaces, no new box
  service.
