# queue-in-a-box + federation — design sketch

oz, nov 30, 2026. the federation idea is a realization of an idea sq
mentioned in irc. this is a thinking doc, not a build spec —
the open questions at the bottom are for him.

## the idea, in his words

make the setup portable — hand it to somebody else and say here you go, do
your own thing. then go one further: a federation system where each person
with their own queue can advertise to other queues, and the queues federate
together and work together. each queue is a node in the network and they can
interact with each other and work autonomously amongst each other, with a
human in the loop somewhere. the point: if one network is running low on its
quota or running out of capacity to do a thing, it can reach out to another
one and see if that one would be willing to help.

## queue-in-a-box: what's in the box

the thing being handed over is the orchestration system as it runs today:

- **q** — owns the queue's structure and creation, mints q-numbers, decides
  ticket-vs-comms from the payload
- **kronos** — when. the scheduler (seneca every 5 min, diogenes offset 1)
- **seneca** — watcher/router, read + route only, never writes
- **diogenes** — innovator/qa, read-only, proposes evidence
- **charon** — signal dispatcher, the front door; filings go charon → q
- **hermes** — the disk service; all file i/o goes through it
- **janus** — the agy chokepoint; **eitri** — headless markus worker
- **the token ledger** — 1247 token-counting, live-verified (26,557 tokens
  reconciled exactly, delta 0). every node can prove what it spent.
- the queue folder structure + the two-tier logging rules + the stalled
  form (`status: stalled` + `reason_code:` + `reason:`)

honest starting point: a packaging of this already exists as the
orchestration kit (`~/workspace/assessment/orchestration-kit/build/orchestration-kit.zip`),
but the stranger review found 6 blockers + 11 should-fix, and the fix pass
was never approved. so queue-in-a-box starts either from the kit after its
fix pass, or fresh from the live drive scripts. that call is oz's — the kit
is a shortcut with known defects, the live scripts are the ground truth.

## the federation layer

the core of the idea is two notions, not a mechanism (oz, nov 30): every
node needs a notion of capacity/resources — what it can do, what it has
spare — and the nodes need a notion of communication — they can find each
other and ask. how the communication happens is undecided. draft/stream
is one mechanism for moving results back, not the idea itself.

### nodes

each queue is a node. a node has: an identity (whose queue it is), a set of
capabilities (which models it can run, which tools it has, whether it has a
browser, a gpu box, a suno account), and a budget (how much it's willing to
share, in tokens or tickets or wall-clock).

### advertisement / discovery

a node needs a way to say "i exist, here's what i can do, here's what i have
spare" and a way to find other nodes saying the same. the shape oz leans
toward is gossip: nodes tell each other about nodes they've seen, and the
network builds out from a bootstrap peer — gnutella-style, or
mastodon/diaspora-style federation. gossip survives any one node dying,
but takes longer to converge and needs loop protection. the other shapes,
cheapest first:

1. **a shared channel.** every node joins one irc channel and announces
   itself there. presence *is* the registry — a node that's online is
   available, a node that's gone is gone. no central server, no database.
2. **a registry.** one node (or a tiny service) keeps the list. simplest to
   reason about, but it's a single point of failure and somebody has to host
   it — which is the same hosting problem as the house irc network.

### asking for help

the scenario oz named: node A is low on quota or capacity and asks the
network. the shape of a request:

- what the work is (a ticket, a diogenes pass, a chunk of inference)
- what it needs (which capability, roughly how much)
- what it's offering back (nothing yet? reciprocal credit? a standing
  favour?)

and the shape of an answer: yes (with limits), no, or not right now. the
result has to get back somehow — draft/stream is one mechanism for that (a
lending node streaming its tokens back the same way an llm streams into an
irc buffer), not the idea itself. the mechanism is undecided.

### trust

the hard part, and the reason the human stays in the loop:

- **who can ask whom.** invite-only to start is the only sane default —
  a node only takes requests from nodes its owner has explicitly allowed.
- **what a foreign node may do.** run a read-only pass? spend tokens?
  write to my queue? each of those is a separate permission, not one switch.
- **lying about capacity.** a node can claim spare quota it doesn't have.
  the ledger helps — a node that consistently fails to deliver gets a bad
  record, and the record is visible to the network. reputation, not proof.
- **a node going dark mid-task.** the requesting node needs a timeout and a
  fallback: stall the ticket, log it, move on — the same stalled form the
  queue already uses.

### human in the loop

somewhere, not everywhere. the placements that make sense:

- **standing budgets, set once.** "my node may lend up to N tokens a day
  to nodes X and Y, for diogenes passes only." the human sets the budget,
  the node enforces it without asking again.
- **per-request approval for anything big.** above a threshold (a whole
  ticket, a long generation run), the node asks its owner first.
- **a veto, always.** the owner can kill any federated job at any time, and
  the kill propagates to the lending node.

### accounting

the token ledger already exists and is verified. the federation version is
the same ledger with a counterparty column: who spent what, for whom, on
what ticket. that record is what makes "willing to help" a real decision
instead of a vibe — a node can see that it lent 40k tokens to B last week
and B lent it 5k, and decide accordingly. oz, nov 30: the federated ledger
wants to be distributed — sorta like a blockchain, a shared record rather
than one node's file. that's the shape he's thinking of; the mechanism is
undecided.

## the convergence

the four picks interlock, and it's worth saying so plainly:

- **queue-in-a-box** is the node. without it there's nothing to federate.
- **the house irc network** is the meeting place. the nodes find each other
  in a channel on it, and the channel *is* the registry (option 1 above).
  it needs hosting — the vps doc (`~/workspace/cloud-hosting/vps-options-2026-11-20.md`)
  says oracle always-free $0 first, hetzner ~$5/mo fallback. one box can
  host both the queue and the irc network.
- **streaming-irc** is one candidate transport for results — a lending node
  streaming its work back the same way llmbot streams into #test (the demo
  gifs in the readme are already the proof of concept). it's a mechanism,
  not the idea; the transport is undecided.
- **the suno upload pipeline cli** is the first real federated job shape, if
  oz wants one: a boring, well-understood, token-heavy job that any node
  could take on. or the first job stays local and federation starts with
  diogenes passes. either way, the job shape matters more than the transport.

## suggested order

1. **box the queue.** kit fix pass or fresh packaging from the live drive
   scripts — oz's call. the output is one installable thing that runs a
   queue on a fresh machine.
2. **two nodes talking.** a second box, on a second machine, asking the
   first for one diogenes pass and getting it back. no advertisement, no
   registry — two nodes, one hardcoded address, one job type. this is the
   proof the idea works at all.
3. **advertisement + discovery.** gossip — a bootstrap peer, then the
   network builds out from there. the shared channel stays as the cheap
   fallback.
4. **standing budgets + human-in-the-loop rules.** the trust layer, after
   the mechanics are proven — not before.

## open questions for oz

1. transport: irc-native (the house network as the meeting place, nodes
   talking in a channel), a plain http api between nodes, or draft/stream
   for results? the mechanism is undecided — draft/stream is one option,
   not the answer.
2. discovery: gossip (gnutella-style bootstrap peer, or mastodon/diaspora-
   style federation) is the lean — shared channel presence and a registry
   are the other shapes. (see above.)
3. trust to start: invite-only, or open to any node that shows up?
4. what counts as "help" first: a diogenes pass (read-only, cheap, safe),
   lending inference quota, or running a whole ticket?
5. human-in-the-loop: standing budgets set once, per-request approval above
   a threshold, or approval for everything at first?
6. the box: kit fix pass first, or fresh packaging from the live scripts?
7. the suno cli: is it the first federated job shape, or does federation
   start with diogenes passes and the cli stays local?
