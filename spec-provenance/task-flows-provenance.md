# task flows — provenance

- origin: oz, 2027-01-01, pulled out of the corebump chat into
  its own side chat. his words: "i think we should also work on
  developing a notion of task flows like this where we can chain
  things together and build dependency graphs ,etc, so that we
  wouldn't have to rochestrate the whole thing, we just make the
  units, say what the units depend on, and then schedule the
  base units and everything else happens automatically".
- first edge, oz same message: "now that we have a daily backup
  of chats, we can actuallt point an llm at the last day of chats
  for the wiki candidate scanning too. then we can just have the
  wiki candidate scan and the chat backup be related things,
  where the wiki candidate scan depends on the chat backup to
  continue, and is triggered after it."
- decrypt-per-run, oz same thread: "the scan can just decrypt
  the backup. we were talking aout this and you said that we
  could have something just decrypt it if it needs to use it."
  underlying rule settled 2026-12-31: encrypted-only storage,
  decrypt for a processing run, delete plaintext after, no
  standing cleartext corpus.
- casu registration, oz same message: "not just agents.md, this
  is the sort of thing that needs to be entered into casu as
  well. or at least there should be a daily check of things to
  enter into casu, but thats probably what the wiki candidates
  scan is for."
- instruction for this spec, oz: "pull task flow into side chat,
  keep this for core bump, just an idea i want to capture. in
  the side chat, build the spec on the existing task runner, but
  also leave pending sections for discussing the flow model and
  finish the spec after that."
- tacitus proposals, not oz rulings, labeled as such in the spec
  or held in pending: dependency edge = downstream waits on
  upstream receipt (manifest id + watermark for backup → scan);
  backup failure blocks scan loudly rather than scanning stale;
  scan receipt names manifest consumed; schedule only root
  units, downstream triggered by receipt settlement. the
  block-vs-stale proposal is pending item 2, not decided.
- verified live 2027-01-01 before writing: task-runner spec at
  `~/workspace/wake-trigger/docs/task-runner.md` (composition,
  promise receipts, dumb supervisor, depth cap 5, cycle detection
  at load); five enabled units in `~/tasks.d/` via
  `casu tasks status`, none with dependency edges; chat backup
  agent cron `chat-backup-daily` daily 05:27, wiki scan agent
  cron `wiki-candidates-daily` daily 13:52, neither a tasks.d
  unit; chat-backup shape and state in
  `~/workspace/chat-backup/README.md` + `state.json` (latest
  manifest 2027-01-01, restore/verify recorded).
- objective acceptance criteria convention: AGENTS.md + casu
  kb/conventions-process.md, surfaced gate in
  `casu conventions spec` (verified same day).
- scheduler layer, oz 2027-01-01 in the task-flows chat: "my
  thought was we should have our own scheduler on top of the
  system scheduler. the system scheduler should run at the
  lowest interval it supports then our scheduler can have its
  own offsets and everything decided, sort of like how the
  scheduler with markus and the orchestration layer was
  designed." recorded as pending item 7, candidate not scope.
  markus-era reference verified in memory: kronos/chronos,
  nov 15 2026 — single time-based scheduler, config decides
  when each element runs, workers own no timing logic, offsets
  modulated with more granularity.
- realtime shape, oz 2027-01-01: "honestly i wish there were a
  real time design where it didnt have a granularity, there was
  just something always polling in the background and our
  scheduler would publish something to it when it was time to
  run an event, so it could be true realtime, and the scheduler
  only concerns itself with checking the timing" (apostrophe
  normalized). appended to pending item 7.
- placement, oz 2027-01-01: scheduler on ec2, not the local
  instance; ec2 source of truth, reaches out over tailscale to
  notify when a job requiring tacitus needs running, listener
  on the vm works the payload; "its ust the delegate process
  generalized out to arbitrary system tasks" (sic). recorded
  as pending item 8. verified same day: ec2 is canonical og
  master, tailnet-only (dec 31 ruling, casu registry); ec2 as
  command-and-control delegator proven dec 29 (ec2 to laptop);
  but casu delegate list: 6 delegates, 0 fetch instance(s) reachable
  vm [fetch] presence=unreachable url=http://127.0.0.1:47835 sources=planned+registry
    ▲ fetch instance unreachable at http://127.0.0.1:47835/capabilities: connect ECONNREFUSED 127.0.0.1:47835
  ec2 [fetch] presence=planned sources=planned
    ▲ no url known; not installed or not recorded
  cloud [fetch] presence=unreachable url=http://100.67.106.48:47835 sources=planned
    ▲ fetch instance unreachable at http://100.67.106.48:47835/capabilities: The operation was aborted due to timeout
  flyusa-32 [fetch] presence=unreachable url=http://100.83.193.83:47835 sources=planned
    ▲ fetch instance unreachable at http://100.83.193.83:47835/capabilities: The operation was aborted due to timeout
  cloudzy [host-report] presence=reporting report_age=1628s
  ec2 [host-report] presence=reporting report_age=1625s
  tailnet: tailscale status readable but carries no peer table here 2027-01-01 shows 0 fetch instances
  reachable, vm fetch unreachable, ec2 fetch planned/no url,
  host-reports ~27m old — the listener leg is currently the
  weak point, named in the spec item.
- extension/advertisement model, oz 2027-01-01: local delegate
  needs extensions/adapters determining what it advertises,
  extensions come from the service wanting to delegate;
  kinesys on the lenovo should already have a vendored delegate
  extension and the local delegate-agent should present
  kinesys with the capabilities that install advertises.
  verified prior art: dec 24 invariant (thin core relay +
  enumerate/query capabilities, properties vendor extensions,
  ferry bytes ignorant); dec 31 kinesys timing-provider adapter
  + advertisement built vm-side, lenovo agent enrolled with ec2
  master heartbeating echo + render-stub, kinesys-render not
  yet wired into go agent dispatch; delegate-extensions
  installed on lenovo dec 24, dry-run only. reachability note:
  casu delegate list: 6 delegates, 0 fetch instance(s) reachable
  vm [fetch] presence=unreachable url=http://127.0.0.1:47835 sources=planned+registry
    ▲ fetch instance unreachable at http://127.0.0.1:47835/capabilities: connect ECONNREFUSED 127.0.0.1:47835
  ec2 [fetch] presence=planned sources=planned
    ▲ no url known; not installed or not recorded
  cloud [fetch] presence=unreachable url=http://100.67.106.48:47835 sources=planned
    ▲ fetch instance unreachable at http://100.67.106.48:47835/capabilities: The operation was aborted due to timeout
  flyusa-32 [fetch] presence=unreachable url=http://100.83.193.83:47835 sources=planned
    ▲ fetch instance unreachable at http://100.83.193.83:47835/capabilities: The operation was aborted due to timeout
  cloudzy [host-report] presence=reporting report_age=2046s
  ec2 [host-report] presence=reporting report_age=2044s
  tailnet: tailscale status readable but carries no peer table here probes delegate-fetch port from the vm,
  which has no tailnet interface — timeout there is not proof
  the lenovo is down.
- correction, oz 2027-01-01: vm should have a tailnet
  interface, that is how ssh grants connect. verified: no
  tailnet interface inside the vm (lo + host0 only); built-in
  client runs outside the container, enrolled as muse
  100.126.226.97, ec2/cloud/flyusa-32 peers listed; ordinary
  networking does not reach the tailnet, tcp goes through the
  runtime proxy port 3130 with per-address approval, outgoing
  only, accepts none. so casu delegate list direct-probing
  100.x addresses bypasses the proxy and will always time out
  from the vm — a probe bug, not lenovo state. pending item 8
  amended: pull/subscribe is the only direction into the vm.
- egress route, oz 2027-01-01: tailnet checks can go through
  the egress proxy even without vm tailnet membership.
  verified: dec 31 spec amendment makes tailnet peers a
  grantable class via the proxy host (tailnet member), exact-
  host grants, delegate list probes routed through it, one tap
  forever by default instead of a platform card per host. but
  live check same day: egress route unconfigured in the vm
  (CASU_EGRESS_URL/TOKEN unset), pending empty — so probes
  fall back to the direct path that times out. design exists,
  wiring/config is the gap, same shape as kinesys-render.
- egress configured durable 2027-01-01 on oz call: casu
  deaa6d0, egressClientConfig env > ~/.config/casu/egress.json
  > token file + canonical default url, tests 14/14, pushed.
  live: remote status/pending read ok (3 grants, flyusa/cloud/
  ec2 approved dec 31); delegate list cloud probe now returns
  egress upstream-refused (real answer); flyusa-32 tailnet-check
  via egress timed out upstream after 30s (502) — route works,
  lenovo delegate-fetch service itself not answering.
- polling precedent, oz 2027-01-01 recalling a vm poller for
  mu: that was bacalima, not ransom serving. mu enqueues voice
  jobs in gigglebitch-api on the box, vm poller claims outbound,
  phoneme engine runs on vm (box ram cannot hold model), reply
  posts as mu through channel-locked relay, mu token never left
  box. failure mode on record dec 16/17: vm replacement wiped
  poller unit in /etc, job sat queued 2.7h, watchdog cron
  reinstalls poller after replacement. task-flow listener must
  assume vm replacement and self-heal the same way; queue on
  ec2 is what made the job survive.
- dispatch shape, oz 2027-01-01: local subscriber on the vm,
  things publish to that subscriber to run on the vm, anything
  needing an agent uses bidipoqo to trigger. recorded in
  pending item 8; lease/ack, capability, and payload-trust
  sub-questions remain open.
- placement dispatch settled, oz 2027-01-01: publish down the
  connection the vm opened, with a watchdog, durable queue,
  events requiring acknowledgement. lease/redelivery policy,
  capability declaration, payload trust, ec2-local vs vm-agent
  split remain open sub-questions.
- pending item 1 settled, oz 2027-01-01: watermark default,
  per-edge override to per-settlement. downstream own-schedule
  floor/fallback/removed sub-question remains open.
- pending item 2 settled, oz 2027-01-01: block loudly
  default, per-edge override stale/skip. escalation deadline
  values remain to declare per edge.
- pending item 3 settled, oz 2027-01-01: per-unit declared
  retry, graph executes, budget-visible. no declaration, no
  retry. proving edge declares none initially.
- pending item 4 settled, oz 2027-01-01: cycles rejected at
  load; a cycle should be time-bound and segregated — c
  schedules a again if needed like the corner wakeup; ideally a
  on a regular interval, b depends on a, c depends on b, c may
  alter a's scheduler offset/entry. diamond one trigger when
  all fresh. bounds/permission/receipt requirements on
  scheduler mutation are tacitus's guardrails recorded in spec.
- pending item 5 settled, oz 2027-01-01: agent nodes via
  bidipoqo, receipt settles, budget-visible.
- pending item 6 settled, oz 2027-01-01: outputs as declared
  capabilities, outputs keyed by caps in receipts. oz asked
  whether the caps pattern fits; mapping and limits recorded
  in spec item 6.
- item 6 edges, oz asked whether caps solves it: contract/
  negotiation/version/substitution yes; payload shape, receipt
  authenticity, duplicate settlement, partial outputs,
  sensitive values, retention handled separately in spec.
- pending item 7 settled, oz 2027-01-01: hybrid, block to
  deadline plus watchdog poll. oz's realtime shape: scheduler
  over system scheduler, no granularity, resident publisher,
  scheduler concerns itself only with timing.
- item 8 lease settled, oz 2027-01-01: declared expected
  duration x2, heartbeat extends, expiry redelivers.
- item 8 payload trust/capability settled, oz 2027-01-01:
  registered unit + validated args only, capability-routed.
- arbitrary payloads, oz 2027-01-01: eventually a unit for
  arbitrary payloads with trusted-delegate requirements; for
  now well-defined units only.
- downstream clock settled, oz 2027-01-01: per-unit
  declared, default removed.
- escalation deadline settled, oz 2027-01-01: fixed 24h for
  daily units, otherwise 2x upstream period, custom declarable.
- management surface, oz 2027-01-01: wired into infra so all
  units can be explored and managed, new ones added/defined.
- spec finished 2027-01-01: all eight items settled, shape
  section reconciled with ec2 scheduler/subscriber model,
  acceptance criteria ungated and extended (scheduler/queue,
  management surface). implementation build call still oz's.
