# design notes — why the system is shaped this way

## agents never talk to each other directly

the core decision. no agent can see another agent's live session, so
there is no direct channel to lose, no session to keep alive, no
handshake to debug. everything an agent wants another agent to know
goes into the queue as a file. the file is the message, the audit
trail, and the record, all at once.

the consequences fall out of that one choice:

- **the system is asynchronous by construction.** a worker can be
  off, asleep, or over its weekly limit, and nothing is lost — the
  work sits in the queue until someone claims it.
- **the system is inspectable.** the boss can read the queue and see
  exactly what every agent did, in order, with timestamps. there is
  no hidden state.
- **the system is replaceable piece by piece.** swap the harness, the
  relay, the scheduler — the queue doesn't care, because the queue is
  just files.

## scripts do deterministic work; llms do reasoning only

every deterministic job — watching the queue, keeping time, routing
harness calls, doing disk io, creating tickets — is a script. llms
are called only for the three things that need judgment: doing the
work in a ticket, deciding what a message means, and finding problems
in the logs.

this is why the critic and the intern are script-orchestrated: the
script drives, the llm reasons over content the script hands it, and
the script persists the result. an llm that can write directly to
disk is an llm that can surprise you; an llm that returns json to a
script can only surprise the script, which checks the json first.

## capabilities are centralized; permissions are enforced at the center

three centers, one pattern each:

- **traffic cop** centralizes harness calls. critic is read-only,
  intern is write. the router decides; the caller doesn't.
- **librarian** centralizes disk io. every write goes through one
  permission map, locked to the shared-folder tree. paths outside
  the tree are refused as though invisible.
- **hall monitor** centralizes routing. `to:` is the arbiter; claim
  on first read; one owner at a time.

the point of centralizing is that there is exactly one place to audit
and exactly one place to fix. a permission bug in a worker is a bug in
one worker; a permission bug in the router is a bug everywhere, which
is why the router is small, deterministic, and boring.

## one discrete piece of work per item

a queue item is one thing. multiple things share an item only if
they are related (same component, same concern). this keeps items
small enough to reason about, small enough to claim, and small enough
that a failure in one doesn't poison the others. granularity is a
discipline, not a suggestion — the watcher, the backoff, and the
archive all assume it.

## never block on approval

a worker that waits for approval is a worker that is down. when a
worker hits something it can't do — a permission it doesn't have, an
approval it needs, an item it is waiting on — it logs the block to
`pending-approvals.md`, marks the item `stalled` with a `reason_code`
and a plain-english `reason`, and moves on to the next item. the
boss clears the block; the item resumes. nothing else stops.

## document live, not after the fact

the ticket is updated as each step happens, with a timestamped entry
under `## updates`. a ticket written up after the work is done is a
reconstruction; a ticket updated live is a record. the difference
matters the first time something fails halfway through and someone
else has to pick it up.

## the queue is the system; the harness is a replaceable part

the system is the queue + the protocol + the roles. the harness is
an adapter behind `spawn_worker()`. the original system ran on
AntiGravity; the same queue runs on pi with one file changed. if a
better harness appears next year, it gets an adapter and the rest of
the system doesn't notice.

## what the system is not

- **not a chat system.** agents don't converse; they leave files.
- **not a framework.** there is no server, no database, no dashboard.
  the shared folder is the database and the queue readme is the docs.
- **not autonomous.** the boss decides. the system routes, reminds,
  and records — it does not set direction. every send to the boss
  needs the boss's approval of the exact text, and every send to the
  outside world goes through the bouncer's approval gate.
