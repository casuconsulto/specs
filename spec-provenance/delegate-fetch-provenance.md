# delegate-fetch provenance

twin of `delegate-fetch.md`. body states the current rule;
decisions, dates, and inference labels live here.

## decisions (oz, 2026-12-28)

source of truth: `~/workspace/response-queue/README.md`,
acquire/delegation section, recorded the same day. summary of
the ratified decisions the spec formalizes:

- acquire is delegable: youtube blocks datacenter ips (ec2
  first, vm now), transcript fetch routes to a delegate on a
  residential connection (lenovo via local-agent/bidipoqo was
  the first shape named) instead of sitting owed. blocked
  acquire is a routing problem, not a retry-later problem.
- delegation needs no approval: sending a job to a delegate is
  asking for a very specific, constrained type of work — the
  adapter's payload schema and caps are the scope, and scope is
  the control. no per-job card, no standing-grant renewal.
  installing a new capability on the laptop, or widening an
  adapter's scope, is the oz decision; jobs inside an installed
  adapter are not.
- generic fetch service with kind adapters: one fetch service,
  each source kind its own registered adapter constrained to
  its source shape. the adapter registry is the scope: unknown
  kind fails loud, no arbitrary-url kind, adding a kind adapter
  is widening scope (oz decision).
- media download generalizes mu /dl: the downloader omnibox —
  url + format auto|video|audio|image|text, yt-dlp/gallery-dl,
  ssrf guard, size caps. /dl becomes one consumer of the fetch
  service. public only (inherited from /dl's own rule).
- initial kinds: youtube-transcript, article-text, media.
- deployment: the service is installed in every place it should
  run, delegate library wired into it; on receiving a job an
  instance may delegate to another instance from the delegate
  list. delegates can delegate, but never the same job back to
  the delegating source — envelope carries the visited chain,
  no bounce-back, hop cap. machines named: vm, ec2, cloud,
  lenovo (flyusa-32), someday macbook.
- routing: capability + wall state filter the candidate
  instances, preference order prioritizes among the survivors.
- job lifecycle: async jobs, subscribe for result — submit
  returns a job id, completion pushes to subscribers, result
  artifact + hash.
- tailnet abyssinian-hops, oz-created; vm + lenovo (flyusa-32)
  + cloud connected, verified 2026-12-28. instance auth:
  tailscale presence is the auth; enrollment is installing on a
  tailnet machine.
- failure taxonomy: pond's classes + circuit breaker pattern
  adopted in general — wall re-delegates without consuming
  attempts and trips per-instance-per-source breaker, permanent
  fails immediately with reason, transient consumes attempts
  to cap; kind adapters classify source errors into shared
  classes.
- install/update: instances self-update from releases, version
  advertised in capability list — updating what's deployed is
  edit, commit, push, release; instances converge themselves.
  self-update carries the local-agent guardrails: hash-verified
  artifact, staged swap, boot health check, rollback on
  failure, downgrade refused unless rollback.

## relation to delegate-system / delegate-extensions

- delegate-system.md (ratified 2026-12-23, thin-core amendment
  2026-12-24) keeps relay + discovery, the three-layer auth for
  general delegate compute, and the approval-bound extension
  shape. delegate-fetch amends it for scoped fetch jobs only:
  no per-job approval, transitive delegation between instances,
  tailnet-presence auth instead of token ceremony. amendment
  section added to delegate-system.md 2026-12-28 pointing here.
- delegate-extensions.md approval binding stands unchanged for
  publishing/side-effecting capabilities (youtube-upload).
  fetch is read-only public acquire; that distinction is the
  reconciliation, stated in the spec body.
- breaker numbers (5 consecutive, 30m doubling to 4h cap,
  half-open probe, 900s exclusion) and failure-class shape are
  delegate-system's consumer-pattern numbers, reused so the
  estate has one breaker dialect. pond is the ancestor of both.

## tacitus inference, unratified

- origin class (`oz|public-consumer`) and per-instance origin
  acceptance, residential machines oz-only: needed so /dl as a
  public-facing consumer does not spend laptop egress, which
  delegate-system's oz-only invariant forbids. oz ratified /dl
  as consumer and no-approval delegation; the origin mechanism
  is tacitus's reconciliation, ratify or replace at build.
- hop cap 4, attempt cap 3, concurrency defaults (2, lenovo
  1), queue-by-default routing policy: proposed numbers, listed
  as open calls in the body.
- media caps inherited from casu-dl/dl.py as read 2026-12-28:
  300mb max download, 150s timeout, ssrf guard shape, format
  set. 24mb attach cap stays consumer-side.
- slice order, casu verb name `fetch`, registry slug
  `delegate-fetch`, audit-line shape, inline-small-results cap:
  tacitus shape, no oz ruling behind them.
- article-text result shape (markdown + stated metadata) and
  youtube-transcript result shape: drafted from response-queue
  acquire needs, not separately ratified.

## surfaces (oz, 2026-12-28)

- artifact-service surfaces pattern generalizes: any service
  producing an artifact (paste, go/minifier, delegate-fetch
  as reference implementation) gets a service api core, a
  casu verb to trigger it, and a casu-mcp module to trigger
  it programmatically from inside a conversation. paste's
  surfaces section landed the same day citing this concept.
- tri-surface library direction: declare operations once,
  generate api/cli/mcp surfaces where possible; specialized
  services vendor an adapter/extension for what generation
  cannot express; casu modules/submodules carry the
  extensions casu reads.
- `casu delegate list` enumeration verb: delegates +
  capabilities. fetch triggerable from casu and from mcp;
  mcp fetches are oz-origin.
- state at writing: v0.1.0 released, vm instance live on
  loopback (all three kinds), owed transcripts fetched and
  filed; flyusa-32 unreachable (local-agent 502), cloud/ec2
  instances not installed. status line in the body corrected
  from "nothing built" accordingly.

tacitus shape, unratified: tool names (`fetch_submit` etc.),
extension version-mismatch failure mode, slice 5 placement,
artifact-dump guard wording. the pattern, the library
direction, the enumeration verb, and oz-origin mcp fetches
are oz's; the names are drafting.

## language + library shape (oz, 2026-12-28 16:53 cst)

- language rule: nothing new in python unless oz explicitly
  says so or python specifically benefits, justification
  stated; go and javascript primary; build briefs name the
  language. delegate-fetch's python stands, no rewrite —
  the rule is forward-looking, and its python default was
  the unspecified-slot failure the rule names.
- tri-surface library: schema-first; js/bun and go libraries
  primary; python only as a retrofit shim for existing
  python services, not a first-class target. declaration in
  code, manifest generated (oz tapped that option).
- inventory `~/workspace/response-queue/tri-surface-inventory.md`
  (read-only, 2026-12-28) informs the section: sensitivity
  tiers, dry-run/apply declared, draft-forced writes,
  token-scope notes, async job + subscribe, doctor/list
  generated free; elicit/vault already tri-surface; go the
  smallest complete retrofit (mcp module only missing);
  stateful/other-people surfaces stay hand adapters;
  2026-12-23 dismissals still bind.
