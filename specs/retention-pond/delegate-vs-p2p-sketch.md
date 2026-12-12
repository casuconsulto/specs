# retention-pond delegates vs p2p colocation

status: design sketch + delegate protocol spec, dec 11 2026, for oz's
review. source: `~/workspace/retention-pond-playlists/delegate-vs-p2p-sketch.md`.
written after youtube walled the pond box the same evening; oz asked
to see the p2p sketch first, then spec the delegate protocol properly.
so: p2p is the exploratory half, delegates are the buildable half.
no code in this document's name yet — discussion first, then build.

## 1. the problem: egress reputation is the scarce resource

retention-pond 1.3.1 is one process on one ec2 box
(add.casuconsulto.click): queue, library, ledger, 3 download workers,
batch enqueue with no lookup at enqueue, 200-per-submission cap,
ledger tombstones so deliberate deletes stick, and a circuit breaker
that pauses youtube claims after 5 consecutive wall failures (30m,
doubling to 4h, one half-open probe; `youtube_wall` in `/api/status`).

dec 11 2026, youtube walled that box's ip at the innertube player
api: webpage fine, player endpoint 403, storyboard-only formats,
every yt-dlp client, cookies or not. gmcfosho 71/71 and rucka 4/327
downloaded before the threshold crossed (~75 downloads + ~76 lookups
in the evening); then 323 batch jobs failed identically, and a
Daft Punk control track failed the same way, which is the part that
proves it is not the artist, the channel, or age-gating. the same
track extracted cleanly from the muse vm's egress minutes later.
cloudzy (1gb ram, 15g free, no yt-dlp yet) is untested.

the lesson is not "youtube is mean." the lesson is that the pond's
real capacity constraint is **per-source egress reputation attached
to an ip**, and right now the pond has exactly one ip. cpu, disk,
and bandwidth are all idle while the queue is dead. any fix that
keeps one egress (po-token provider, fresh cookies, waiting) is a
mitigation. the structural fix is more than one place to download
from, with wall state tracked per place per source, and routing that
treats a walled egress as a scheduling fact instead of an outage.

two shapes do that:

- **p2p colocation:** every instance is a full pond; instances peer,
  replicate state, and run each other's jobs.
- **master/delegate:** one pond stays the authority; delegate
  processes elsewhere claim jobs, download, and ship artifacts back.

naming note, once: delegate / shard / worker. not slave — this ends
up in docs and eventually a public repo, and delegate is also just
the accurate word for "acts on the master's behalf, revocably."

## 2. p2p colocation (the sketch oz asked to see)

every peer runs the full service: its own queue, library, ledger,
audio dir, /add page. peers know each other and colocate work — a
job enqueued anywhere can execute anywhere, and the resulting track
is playable from the library regardless of which peer fetched it.
this is the seductive version because it has no center. it is also
where all the hard problems live, so let's name them concretely
instead of handwaving at "gossip."

### membership and discovery

at oz's scale (2–5 peers, all his), discovery is a static config
list of peer urls + a shared cluster secret; no dht, no mdns, no
rendezvous server. membership changes are config edits. liveness is
a heartbeat gossip: each peer pings every other peer every 30s with
{peer_id, version, queue depth, per-source wall state, disk free};
a peer missing 3 heartbeats is marked unreachable, not dead —
the distinction matters below. this part is genuinely easy.

### what state replicates, and how it stays consistent

four kinds of state, four different answers:

- **wall telemetry** — ephemeral, last-writer-wins per peer per
  source, gossiped in heartbeats. staleness is harmless: routing on
  a 60s-old wall report costs one failed probe at worst.
- **the queue** — this is the fight. two peers must not download
  the same job (wasted egress reputation, the scarce thing), and a
  job must not vanish when its peer does. options, in ascending
  order of pain:
  1. *single-writer-per-shard:* hash `(source, origin_id)` to an
     owning peer; only the owner enqueues/claims that track, other
     peers forward submissions to the owner. consistency is trivial
     because every track has exactly one writer. the cost: the
     owner is a per-track single point of failure, shard ownership
     must move when a peer leaves permanently, and a walled owner
     still needs to hand execution to a peer — at which point the
     owner is a coordinator and you have reinvented master/delegate
     with extra steps and worse tooling.
  2. *leases with gossip:* any peer may claim a queued job by
     broadcasting a lease {job_id, peer_id, expires_at}; peers
     honour leases they have heard of. under partition, two peers
     claim the same job and both download it. that is not fatal —
     dedup at library registration, loser discards — but it burns
     the exact resource the system exists to conserve, precisely
     when the network is already unhealthy.
  3. *consensus (raft) over the queue/ledger log:* correct, and a
     full distributed-systems project grafted onto a stdlib-python
     one-file service whose readme brags, correctly, that one
     person can understand it. no.
- **the library** — entries are immutable once created (a track's
  metadata does not change), so replication is easy: content-
  addressed by `(source, origin_id)`, union-merge, no conflicts
  except duplicate downloads with different tags, resolved by
  keeping the first-registered and discarding later copies.
- **the ledger** — the subtle one. present/deleted per track with
  tombstones that must stick. a crdt-flavoured lww register per
  track works until the semantics bite: delete on peer a at t1,
  explicit redownload on peer b at t2 (b hasn't seen the tombstone),
  download completes at t3, tombstone arrives at t4. whose intent
  wins? the current single-instance rule — tombstone flips to
  present only when a deliberate redownload *completes* — is a
  causal statement, and lww timestamps will get it wrong in both
  directions occasionally. getting it right needs causal metadata
  (the redownload records which tombstone it saw), which is doable
  and is also exactly the kind of correctness work that eats a
  weekend and then a second weekend.

### artifacts: who holds the file

a downloaded mp3 lives on the peer that fetched it. la.playa reads
`audio_url` from the library entry, so entries would carry the
holding peer's audio host. replication factor 1 means a peer going
offline takes its tracks' playback with it — the library lists
songs that 404. replication factor 2 (copy each artifact to one
other peer, chosen by hash) fixes playback and doubles transfer
and disk, and needs a repair loop when a peer dies permanently.
content-addressing artifacts by sha256 makes copies verifiable and
dedup free. delete must propagate to every copy or the tombstone
is a lie; delete propagation under partition is the ledger problem
again with files attached.

### auth and trust

peers authenticate to each other with per-peer tokens (or mtls if
feeling fancy). but a peer is fully trusted by construction: it can
write library entries, tombstones, and artifacts that every other
peer accepts. there is no scoped-down peer. oz's laptop as a peer
means oz's laptop holds cluster-write credentials and a copy of the
library; the vm as a peer means an ephemeral machine that gets
replaced without warning holds them too, until someone revokes it.

### partition and disappearance behaviour

- vm peer vanishes mid-job (it will; it is ephemeral): its leases
  expire, jobs requeue elsewhere, its library entries point at a
  dead audio host until replication repair or entry expiry. if it
  was the only holder of some artifacts, those tracks are gone and
  the ledger still says present — the worst failure mode in the
  whole design, because it is silent.
- network partition: both sides keep accepting enqueues and
  downloading (availability!), and reconcile on heal with duplicate
  downloads and possible tombstone conflicts (above).
- a peer walled by youtube: gossiped wall state routes its share
  to unwalled peers. this part works beautifully and is the entire
  point.

### verdict on p2p

p2p colocation is a real architecture and the wrong first build.
its hard parts — queue consistency, tombstone causality, artifact
replication/repair — are all in service of properties oz does not
currently need: no center, partition-tolerant writes, library
survival across peer death. what tonight actually needs is: *the
queue lives in one place, downloads happen in several places, wall
state routes around damage.* that is master/delegate. p2p becomes
interesting if delegates ever need to serve each other's libraries
or if the master box itself becomes the unreliable part. neither
is true today; ec2 is the most reliable machine in the fleet.

## 3. master/delegate (the spec)

one master: the existing pond on ec2, unchanged as the authority
for queue, library, ledger, delete, and the /add ui. delegates:
small outbound-only processes on other machines (cloudzy, the vm,
oz's laptop someday) that claim download jobs, run the same
download/tag pipeline the master's workers run, and upload finished
artifacts back. the master's own 3 workers become delegate-zero —
an internal delegate with the same claim/complete semantics — so
there is one code path for "a job got downloaded," not two.

design constraints, stated up front:

- **additive only.** every delegate endpoint is new; the frozen
  1.0.0 api contract does not change. a pond with zero delegates
  behaves exactly as 1.3.1 does.
- **outbound-only delegates.** delegates poll the master; the
  master never connects to a delegate. this is what makes the vm
  and a laptop behind nat viable delegates with zero inbound
  plumbing.
- **delegates are untrusted-ish.** a delegate credential can claim
  jobs and submit artifacts for jobs it holds. it cannot enqueue,
  delete, read the library, or see jobs it didn't claim. a leaked
  delegate token costs some wasted downloads, not the library.
- **the artifact return is the protocol.** claiming is easy;
  shipping a finished mp3 back with metadata, verifying it, and
  registering it atomically is the design. most of this spec is
  that.
- **programmatic-first, as always:** delegate state, wall state,
  and routing are data the master renders (status api, /add ui,
  phone-width included from the start), not log lines someone
  greps.

### 3.1 delegate lifecycle and auth

an operator (passcode session or machine bearer, existing auth)
creates a delegate:

```
POST /api/delegates            {"name": "cloudzy"}
→ 201 {"delegate_id": "dlg_…", "token": "…shown once…"}
```

the master stores only a sha256 hash of the token, the delegate's
name, created_at, last_seen_at, and a revoked flag. the token is
shown once at creation; losing it means revoke + recreate, never
recovery. `DELETE /api/delegates/{id}` (operator auth) revokes:
existing leases are left to expire, new claims get 401.

delegate requests carry `Authorization: Bearer <token>` over tls.
scopes are fixed by endpoint, not configurable per delegate in v1:
hello, heartbeat, claim, lease-renew, fail, artifact-upload,
complete. nothing else. in particular a delegate token presented
to `/api/enqueue`, `/api/delete`, or `/api/library.json` gets 401,
and the test suite asserts that.

the delegate announces itself on startup and after any reconnect:

```
POST /api/delegate/hello
{"version": "1.0.0", "sources": ["youtube", "soundcloud"],
 "concurrency": 2, "hostname": "cloudzy"}
→ 200 {"delegate_id": "dlg_…", "heartbeat_secs": 30,
       "lease_secs": 600}
```

`sources` is what the delegate is willing to fetch (a delegate
without suno credentials simply doesn't list suno). `concurrency`
is the delegate's self-imposed parallel-job cap; the master also
enforces its own per-delegate cap (§3.4) and the lower wins.

heartbeat every 30s, and piggybacked on every claim:

```
POST /api/delegate/heartbeat
{"load": 1, "disk_free_bytes": 15000000000,
 "wall": {"youtube":    {"state": "healthy", "streak": 0,
                          "cooldown_until": null},
          "soundcloud": {"state": "healthy", "streak": 0,
                          "cooldown_until": null}}}
→ 200 {"ok": true}
```

a delegate silent for 120s is marked offline in status; its leases
still expire on their own schedule (§3.2), because offline-for-2m
and dead are different things and the lease is the mechanism that
already handles both.

### 3.2 claiming work: leases

```
POST /api/delegate/claim   {"max_jobs": 2}
→ 200 {"leases": [
  {"job_id": "…", "lease_id": "…", "expires_at": "…",
   "source": "youtube", "origin_id": "V-I_m2S-ztw",
   "title": "…", "url": "https://www.youtube.com/watch?v=…",
   "album": "", "attempt": 1}]}
```

rules:

- only `queued` jobs are claimable; claiming moves a job to
  `downloading` and stamps {delegate_id, lease_id, lease_expires}.
- lease is 600s, renewable: `POST /api/delegate/lease/renew
  {"lease_id": "…"}` → new expiry. a delegate renews at half-life
  while a download runs. long tracks and slow egress are normal;
  expiry is for disappearance, not slowness.
- an expired lease returns the job to `queued` (attempt count
  unchanged — the job didn't fail, the delegate vanished) and the
  job is claimable by anyone, including delegate-zero.
- the claim payload is the minimum a downloader needs: source,
  origin id, title hint, url, album. no library data, no ledger,
  no other jobs.
- the master never offers a job whose source the delegate
  currently reports walled or in cooldown (§3.4), and a delegate
  may decline a lease it was offered by simply not renewing — but
  well-behaved delegates don't get offered work they can't do.
- claim is idempotent-ish by construction: a delegate that crashes
  after claiming and restarts just claims again; its old leases
  expire. no claim tokens to reconcile.

### 3.3 artifact return: upload, verify, register

the delegate runs the existing pipeline locally — yt-dlp download,
tagging, cover art, lyrics — producing the same finished mp3 the
master's workers produce, plus a cover jpg if found. then:

```
PUT /api/delegate/jobs/{job_id}/artifact
Authorization: Bearer <token>
X-Lease-Id: …
X-Artifact-Sha256: <hex>
Content-Type: audio/mpeg
<mp3 bytes>
→ 200 {"ok": true, "bytes": 5242880, "sha256": "…"}
```

```
POST /api/delegate/jobs/{job_id}/complete
{"lease_id": "…", "sha256": "…",
 "metadata": {"title": "…", "artist": "…", "album": "…",
              "duration": 213, "lyrics": "…",
              "synced_lyrics": "…"},
 "cover": {"sha256": "…", "bytes_base64": "…"} | null}
→ 200 {"ok": true, "status": "done", "library_id": "yt:…"}
```

semantics, precisely:

- upload is a single PUT, capped at 50mb (a 192k mp3 is ~1.4mb per
  minute; 50mb is a 35-minute track with headroom). no resumable
  chunking in v1: on a broken upload the delegate retries the
  whole PUT. artifacts are small and delegates are on real
  networks; resumability is a v2 luxury, noted in §6.
- upload is idempotent per (job_id, sha256): re-PUTting the same
  bytes after a network flake returns 200 without rewriting.
  different bytes for the same job under a live lease overwrite
  the staged file — the delegate is the only writer that lease
  allows, and `complete` pins the sha that counts.
- the master stages uploads outside the audio dir, verifies the
  sha256 against the header, and probes the file (ffprobe:
  decodable audio, duration sane vs metadata ±10%). a file that
  fails verification is rejected 422, the job stays `downloading`
  under its lease, and the delegate may retry or fail the job.
  the master never registers bytes it hasn't verified, and never
  trusts delegate-supplied filenames — the library filename is
  derived master-side from metadata exactly as today, sanitized
  the same way.
- cover art rides in the complete call as base64 (jpgs are tens of
  kb) rather than a second upload endpoint. if covers grow, this
  becomes a second PUT; the contract notes it as additive-change
  territory.
- `complete` is the atomic moment, under the same state lock the
  enqueue path uses: staged file renames into the audio dir,
  library entry appends, ledger entry flips/creates as present,
  job moves to `done`. all or nothing — a crash mid-complete
  leaves either a staged file with no library entry (cleaned up
  on startup, job still leased/queued) or a fully registered
  track. never a library entry pointing at a missing file.
- `complete` is idempotent: a delegate that doesn't see the 200
  retries; the master answers `{"ok": true, "status": "done"}`
  again without double-registering. the (job_id, sha256) pair is
  the dedup key.
- **tombstone race:** if the track was deleted (tombstoned) after
  the job was claimed — possible when a redownload job and a
  delete cross — `complete` checks the ledger at registration
  time. a tombstone newer than the claim wins: staged file
  discarded, job marked done with `discarded: "tombstoned"`,
  delegate acked 200. the delete was deliberate; a download that
  was already in flight does not get to undo it. (this is stricter
  than today's single-instance behaviour only in that the race is
  now wide enough to actually happen.)
- duplicate completion from two delegates (lease expired, job
  reclaimed and finished, original delegate finally uploads):
  first `complete` wins; the second gets
  `{"ok": true, "status": "already_done"}` and its staged bytes
  are discarded. wasted egress, correct library.

### 3.4 wall state and routing

each delegate runs the same circuit breaker the master runs today,
per source: 5 consecutive wall-signature failures → pause that
source 30m, doubling to 4h, one half-open probe job, success
resets. wall signature is the 1.3.1 definition (player-api 403 /
storyboard-only / format-unavailable with the api warning), and
the warning text rides back in the fail report (§3.5) so the
master's journal shows which egress hit which wall.

the master keeps the routing table: per delegate per source,
{state: healthy|suspect|walled|cooldown, streak, cooldown_until,
last_success_at}, fed by heartbeats and by fail/complete outcomes
(master-observed outcomes win over delegate-reported state when
they disagree — trust, but verify with receipts).

routing rules when a delegate claims:

- never offer a source the delegate is walled/cooldown on, except
  the single half-open probe when its cooldown expires.
- prefer offering work to healthy delegates; a delegate in
  `suspect` (1–4 wall failures) still gets work — tonight's wall
  arrived interleaved with successes, and starving a suspect
  delegate both wastes capacity and delays learning whether it's
  actually walled.
- **pace per delegate per source** to protect reputation, which
  is the whole point: default max 2 concurrent youtube jobs per
  delegate, 5s cooldown after each job (same as today's workers),
  plus jitter. burning cloudzy's fresh ip the way ec2's got
  burned — 75 downloads + 76 lookups in an evening, then 323 jobs
  hammering at 13/min — is the failure this section exists to
  prevent. bulk catalogs drain over hours, not minutes, and that
  is fine; they were never going to be listened to tonight.
- delegate-zero (the master's own workers) is in the same table
  with the same breaker. when ec2 is walled and cloudzy is
  healthy, youtube jobs flow to cloudzy and ec2 keeps doing
  soundcloud/suno. that sentence is the entire product.

`/api/status` gains (additive): `delegates: [{name, online,
sources, wall: {…}, active_leases}]`, and the /add ui renders it
phone-first: one line per delegate, wall state as a plain word
(healthy / walled until 03:12), because the operator question at
2am is "is anything downloading and if not why," answerable on a
phone without ssh.

### 3.5 failure semantics

```
POST /api/delegate/jobs/{job_id}/fail
{"lease_id": "…", "error": "…yt-dlp error + warning…",
 "wall_signature": true}
→ 200 {"ok": true, "disposition": "requeued" | "failed"}
```

- **wall failure:** job returns to `queued` immediately, attempt
  count unchanged, delegate-source streak increments (and may
  trip its breaker). the job is not poisoned; the egress is.
  another delegate can claim it on its next poll.
- **ordinary failure** (format genuinely unavailable, video gone,
  tagging crash): attempt count increments; job returns to
  `queued` until attempt 3, then lands in `failed` exactly as
  today, retryable from the ui. oz's rule — failed downloads
  retry on resubmit — is untouched; this is about not letting one
  delegate's bad day or one poison track loop forever.
- **delegate disappearance:** lease expiry (§3.2). no fail call
  needed, no state to clean beyond the staged-upload sweep.
- **master disappearance:** delegates back off exponentially on
  claim/heartbeat failure, finish and hold any completed artifacts
  locally, and upload when the master returns (complete is
  idempotent, so holding is safe). a delegate holding artifacts
  for >24h logs loudly; it does not delete them. disk is cheaper
  than re-downloading against a possibly-now-walled source.
- every fail/complete/claim is audit-logged master-side with
  delegate name, job id, and disposition. when a track is missing,
  "which delegate had it and what did it say" is one grep.

### 3.6 what delegates run

one small program, same repo as the pond (it shares the download/
tag pipeline — forking that logic is how metadata drifts). python,
stdlib + the pond's existing requirements (yt-dlp, ffmpeg, node
for n-challenge). config is three env vars: master url, delegate
token, sources. youtube cookies are per-delegate (each egress
presents its own session; sharing one cookies.txt across ips is
asking youtube to correlate them). the vm delegate additionally
needs `--no-check-certificates` for its mitm proxy — a config
flag, loudly logged, never a default.

versioning: delegate reports its version in hello; master accepts
any delegate ≥ the protocol floor and says so in the hello
response (`min_delegate_version`), so a stale laptop delegate
fails with an explanation instead of weird 400s.

### 3.7 test plan (oz's cloudzy + vm test, adapted)

the workload is real: rucka's 323 failed entries, resubmitted via
batch enqueue once delegates exist. phases:

1. **unit/contract tests in the pond suite:** claim/lease expiry,
   complete idempotency, sha mismatch 422, tombstone race,
   delegate token rejected on operator endpoints, wall fail
   requeues without consuming attempts, duplicate completion
   first-wins. fake delegate in-process; no network.
2. **cloudzy delegate, one probe track.** install yt-dlp + ffmpeg
   + node, register delegate, claim exactly one rucka entry.
   this answers the open empirical question — is cloudzy's egress
   walled too? — before any bulk work. if walled, stop: the
   architecture is still right but the test fleet needs a
   different second egress, and po-token moves up the list.
3. **vm delegate, one probe track.** vm egress is known-unwalled
   (verified dec 11). proves the protocol end-to-end on a second,
   different-shaped machine (ephemeral, mitm proxy, no inbound).
4. **the 323.** batch-resubmit the full 327 list (classification
   filters the 4 present). delegates drain at paced rates;
   ec2's own workers sit out youtube while walled. success =
   323 done, library + ledger coherent, tracks findable in
   la.playa after rebuild, zero duplicate registrations.
5. **chaos, deliberately:** kill the vm delegate mid-download
   (lease expiry requeues, cloudzy finishes it); revoke a
   delegate token mid-drain (401s, leases expire, no stuck jobs);
   delete a track whose redownload is in flight on a delegate
   (tombstone wins, artifact discarded).

what this proves: protocol correctness, wall routing, artifact
registration, disappearance handling, on two genuinely different
egresses. what it does not prove: behaviour at 10 delegates,
residential-ip delegates (oz's laptop is a later, separate test),
or that youtube won't wall cloudzy at track 200 — pacing is a
mitigation, and the breaker + routing are what make a mid-drain
wall a slowdown instead of a 323-job failure.

## 4. comparison

| axis | p2p colocation | master/delegate |
|---|---|---|
| consistency | queue + tombstone causality are research-flavoured problems; partition duplicates burn egress | one writer; today's semantics unchanged |
| spof | none for queue/library; per-shard owner is a soft spof anyway | master (ec2) — already the spof for la.playa, library, everything |
| implementation size | membership + replication + repair + conflict rules: weeks, ongoing | ~6 endpoints + a delegate program sharing the pipeline: days |
| operational burden | every peer is a full pond to upgrade, back up, cookie-refresh | delegates are cattle: token + env vars, replaceable |
| security surface | every peer holds cluster-write trust + library copy | delegate token claims/submits only; leak is a nuisance |
| tonight's failure | routes around ec2's wall; also risks duplicate downloads and stranded artifacts on the vm peer | routes around ec2's wall; queue/library never move |
| scaling to n | gossip fine to ~10s; artifact replication cost grows | master claim throughput is trivially enough for 100s of delegates |
| oz's laptop | full peer: library copy, cluster credentials, must stay consistent while asleep | delegate: claims when awake, leases expire when it sleeps, holds nothing |
| migration | — | delegate protocol is a subset: a future peer is a delegate that also serves artifacts; nothing built here is wasted |

## 5. recommendation

build master/delegate (§3). it solves tonight's exact failure —
one walled egress stops being an outage — with the smallest
change to a service whose smallness is a feature, keeps every
existing guarantee (tombstones, dedup, delete, batch paging)
exactly as strong as it is today, and turns the vm and cloudzy
from "machines tacitus can ssh into" into named, revocable,
observable capacity. p2p colocation stays on the shelf as the
sketch above: if the master ever becomes the unreliable part, or
delegates need to serve each other's libraries, §2 is the starting
point and the delegate protocol is its first instalment, not a
detour.

sequencing: spec review (this doc) → relay to the pond chat,
which owns app.py → contract tests → delegate program → cloudzy
probe → vm probe → the 323. the scheduled wall re-probe keeps
running meanwhile; if ec2 unwalls first, delegates still get
built, because the next catalog re-walls it and everyone in this
document knows it.

## 6. open questions for oz

1. **pacing defaults:** 2 concurrent youtube jobs per delegate +
   5s cooldown drains 323 tracks in roughly 3–6 hours across two
   delegates. faster risks burning fresh ips; slower is safer
   and more annoying. is overnight-drain the right default shape
   for bulk catalogs?
2. **cookies per delegate:** each delegate needs its own youtube
   cookies export (desktop chrome). cloudzy + vm = two exports,
   refreshed every few months. acceptable operator burden, or
   should delegates try cookieless first and only add cookies
   where a source demands them?
3. **artifact upload resumability:** v1 retries whole PUTs
   (≤50mb). fine on wired boxes; a laptop delegate on flaky wifi
   would feel it. build chunked/resumable now or wait for the
   laptop delegate to exist?
4. **delegate-zero fairness:** when ec2 is healthy, should its
   own workers get first claim (zero transfer cost) or should
   load spread evenly to keep every egress's reputation warm and
   exercised?
5. **does the delegate program live in the retention-pond repo**
   (shared pipeline, one version number) or its own repo
   (independent releases, pipeline imported)? tacitus leans
   same-repo; oz's every-project-gets-a-repo rule pulls the
   other way.
