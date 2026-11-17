# critic spec — the qa analyst loop

the critic is the qa analyst: it finds problems and improvement ideas
in the system. it does not design, propose, or implement changes to
any running system. it is an llm agent, read-only.

> **note:** the critic script itself is NOT in this package.
> `scripts/critic.py.NOT-SHIPPED` is a placeholder explaining what to
> drop in. this document is the spec for that script. see also
> `brain/critic.md` (the role) and `critic/README.md` (the findings
> files).

## the loop

- runs every `interval_min` minutes (default **10**, set in
  config.json [innovator]; `focus`, `notify`, and `paused` live there
  too — there is no separate critic config file).
- each pass reads the sources it watches: `courier.log`,
  `hall-monitor.log`, `agent-projects/queue/watcher-log/`,
  `agent-projects/queue/`, and `agent-projects/` library material.
- records newly observed problems or improvement ideas. does not
  design, propose, or implement changes.
- heartbeat: the `last pass` line in `critic/index.md`, updated each
  pass (e.g. `last pass: 2026-11-15 17:01 (ok (quiet))`).

## notification rule

- texts boss only on a new idea. silence means no new idea, not a
  failure.
- when the critic notifies boss, the sms starts with the lantern
  header `[🏮]` (config.json [innovator] notify_header).
- if a pass finds nothing new, it logs `ok (quiet)` and sends nothing.

## recording findings

- one running file per project considered, in the critic folder:
  `critic/<project-slug>.md` (e.g. `critic.md`, `queue.md`,
  `interop.md`).
- deduplicate before appending: always read the relevant
  `<project-slug>.md` before appending, so the same problem or idea
  is never recorded twice.
- read-only on all sources: never modifies the logs, the queue, or
  library material it reads. it only writes its own findings files.

## the script-orchestrated loop (the part that matters)

a read-only headless instance cannot write its own findings. the
traffic cop enforces read-only on the critic, so findings would exist
only in the llm's output and evaporate. the fix is not to loosen the
traffic cop — it is to have the script do the writing:

1. `critic.py` (the script) is the driver. it asks librarian to list
   the directories critic watches.
2. the llm picks which file(s) to examine. it may request more than
   one file, because a finding can require looking across several files.
3. the script asks librarian to read the requested files' contents.
4. the script pushes the contents to a headless instance (via the
   traffic cop, read-only — unchanged).
5. the headless instance reasons over the content and returns its
   output to the script.
6. the script asks librarian to write the findings to the appropriate
   `critic/<project-slug>.md`.

all script-to-llm communication is structured json payloads, for both
reads and writes. the llm never touches the disk. all disk io goes
through librarian. do not change traffic-cop's permissions as part of
this: the headless instance stays read-only; it is never asked to
write.

the intern (`scripts/intern.py`) uses the same pattern — a
`{"needs": [...]}` first round, then a final json answer — and is the
working reference implementation of it in this kit.

## json payload shapes

script → llm (round 1), the files to examine:

```json
{"files": [{"path": "<path>", "content": "<contents>"}, "..."]}
```

llm → script, either a request for more files:

```json
{"needs": ["<path>", "<path>"]}
```

or the findings for this pass:

```json
{
  "findings": [
    {"project": "<project-slug>", "text": "<the finding, one paragraph>"}
  ],
  "new_idea": true
}
```

`new_idea` is true only when at least one finding is genuinely new
(after deduplication against the existing findings file). the script
notifies boss only when `new_idea` is true.

## feedback from boss

- boss replies to a critic notification with `[critic] <feedback>`
  (config.json [innovator] feedback_prefix). the relay routes
  `[critic]`-prefixed messages to the critic inbox (`critic/inbox.md`,
  append-only raw feedback).
- the `[critic]` prefix is boss's feedback channel to critic. it is
  not the same as the `[🏮]` header, which is critic's outbound header
  to boss. do not confuse the two.

## self-filing via the ticket printer

- when critic finds a bug or issue that should be worked on, it can
  ask the ticket printer (queue creation service) to file it — not
  just record the finding, but create a ticket for it.
- the ticket printer generates the ticket and assigns the unique
  identifier. critic supplies the finding; the ticket printer does
  the filing. items filed by critic carry provenance (a `filed-by:
  critic` field).
- self-filing is rate-limited by a quota (config.json
  [ticket_service]: self_file_quota, quota_window_sec). boss-confirmed
  filing is unlimited. see `brain/ticket-printer.md`.
- boss can also direct filing: boss replies to critic with `[critic]`
  feedback saying "file it" — hall-monitor routes that to the ticket
  printer.

## constraints

- read-only. never modify a running system.
- record only. do not design or implement changes.
- never send an sms unless there is a new idea.
- never confuse `[🏮]` (outbound header) with `[critic]` (boss's
  inbound feedback prefix).
