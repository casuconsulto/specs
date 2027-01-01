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
