# polybius log viewer — provenance

- 2026-12-19: oz direction — all properties maintain logs at
  different levels, casu explores them at will, log viewer +
  problems/advisory service. apparatus built later as
  polybius (central-logging.md).
- 2026-12-26: oz — la.logia logging first-class in casu-deck,
  rich object stream not text stream, origin/time/level
  metadata. local aspect; same structured premise.
- 2026-12-29: polybius named; central slices 1-3 live;
  la.logia forwarder contract relayed deck lane.
- 2026-12-30: consult wiring fixed (casu f46908e, ce2858f) —
  cli/doctor had read a nonexistent local store silently.
  estate-admin/estate-store/switch-writer enrolled (57
  properties). store schema-discovery + all-visible admin
  correction; unified auth direction from admin session-token
  discussion; auth side chat spun up, deck-as-client added
  by oz.
- 2026-12-31 ~03:07 cst: oz pasted infra panel false message
  "no central log lines yet" — panel consumer never wired
  to central. fixed casu 292832f/8b9368a, shared consultLogs,
  distinct empty/unavailable states. this failure is the
  spec's acceptance spine.
- 2026-12-31 ~04:10 cst, polybius chat, oz: viewer must
  sort/filter by property and state it came from, filtering
  options because structured logs not just text; one stream,
  filter by property/level/object fields; json predicate
  future, coherent browser now; everything/properties get
  logging wired in now. tacitus pushback: per-producer
  kind/level vocabulary before wiring, or stream fills with
  undifferentiated info. oz did not veto.
- 2026-12-31 ~04:11 cst, oz: own property logs.* is good,
  infra is where he imagined it, embed viewer in infra
  panel, casu logs too — "basically yes all the things".
  tacitus named embed iframe/auth risk + phone eyeball +
  server-side-render fallback; oz continued.
- 2026-12-31 ~04:12 cst, oz: log viewer / log entry
  aggregator as a server-side component wired into a thing
  easily, logs.casuconsulto.click primarily an interface
  around that component; server + client components working
  together. tacitus shape (scope per mount server-side,
  state envelope, aggregator as same component, reading
  scope never declared by property being read) put to oz,
  unvetoed. oz tapped "spec draft with component shape".
- 2026-12-31, oz additions during drafting: "do the producer
  sweep too yeah" (audit run same night, results in spec);
  casu log emit for agents, agent entry type, attach to tx/
  progress, distinct from progress freeform updates;
  tx/progress viewers collate via foreign-key join on log
  entries to substantiate those viewers.
- 2026-12-31 ~04:16 cst, oz: automatic logging with
  actions in casu-shell via hooks/conditions/actions —
  pre-exec/post-exec log thing, an action that writes to
  the log whatever you want, system-level actions inherited
  by default in any casu-shell instance, probably not
  opt-outable, but not every input line; some degree of
  automated logging plus facility for subagent to log as it
  goes. amended into spec same night: shell.* vs agent.*
  boundary, argv scrubbing, recursion guard, never-block
  failure behavior, opt-out tension as fork 9 with proposed
  resolution (no opt-out of facility, redaction/scope rules
  instead). verified mechanism: tx-lifecycle HOOKS
  exec.pre (sync)/exec.post, ACTIONS registry, command
  classes, exec.post already firing with tx/command/exit/
  class, log-producer redaction + never-throws.
- verified live at draft: 5 kinds, estate.load ×2127/22
  properties, tenant.log ×98/3, 57 enrolled, problems 2
  fingerprints, registry logs/auth 404, infra behind unified
  auth oidc redirect, LOG_PROPERTY 23 modules, auth+secrets
  modules unmapped, tasks silent since enrollment probe.
- 2026-12-31 ~04:18 cst, oz: "There's also probably going
  to be an MCP mount I don't know I figured it might be
  useful to have. That way you could use the MCP thing to
  grip through logs directly." amended same night: /logs
  casu-mcp endpoint, logs_search/problems/kinds/event over
  the identical server-component api, read-only first
  slice, emit tool held behind fork 3, tier placement
  (operator vs full-only) folded into fork 4. verified
  casu-mcp live: 23 endpoints, no logs endpoint, oauth
  scope tiers full/operator/narrow via scope_endpoints,
  <property>_<verb> tool naming.
- 2026-12-31 ~04:18–04:26 cst, oz decided all nine forks
  seq in polybius chat: (1) all mounts one build, against
  tacitus hypothesis logs-property-first; (2) agent
  attribution dual-stamped, property = work's, agent facet
  first-class; (3) unified-auth logs:emit principal;
  (4) audit mcp + non-admin reads only, mcp
  operator-reachable; (5) terminal summary line at warning+
  retention, retention by level, aged-out detail labeled;
  (6) polybius.casuconsulto.click is the property, one
  registry entry, logs.casuconsulto.click redirects, no
  separate logs property (oz: "Just have it be
  palibius.casuconsulto.click", confirmed polybius spelling,
  then "logs as a redirect"); (7) secrets kinds-only, no
  values, canary proof; (8) received_at sort, producer-ts
  skew flagged; (9) shell auto-logging no opt-out,
  redaction/class-omission protects, stderr never,
  counted-drop on ingest down. fork 5 oz: "your take is
  probably fine" (tacitus terminal-line hypothesis adopted).
