# delegate extensions

provenance: `spec-provenance/delegate-extensions-provenance.md`.

status: slice 1 building 2026-12-24. extends `delegate-system.md`
(thin core: relay + discovery). canonical flips, deploys, lenovo
installs, and first real publishes are oz's calls, never implied.

provenance: [provenance/delegate-extensions.provenance.md](provenance/delegate-extensions.provenance.md)

## idea

tacitus triggers an action on a delegate machine (first: youtube
upload of a file already on the lenovo) by publishing a structured
payload, and gets structured results back. the workflow guarantees
presence — generate, oz reviews on the laptop, oz okays, tacitus
sends the payload, the laptop executes, the result returns — so the
system optimizes for immediacy, not store-and-forward. offline
queueing stays the relay's job (delegate-system.md), not the
extension's.

## layers

1. **delegate core** (exists): transport, identity, presence,
   capability advertisement/query, approval binding, opaque
   payloads. core never learns extension vocabulary.
2. **extension**: a capability's vendored language — verbs, payload
   schema, valid requests, result shape, control surface. plugged
   into agent and consumer without core changes.
3. **infra shell**: host that collects extension control surfaces.
   frame, nav, auth, theme tokens, mount point only. each extension
   renders its own piece in its own shape; the shell must not grow
   shared templates/status enums that flatten extensions into rows.

## extension contract

an extension is a directory with a manifest:

```json
{
  "name": "youtube-upload",
  "version": "0.1.0",
  "capability": "youtube-upload",
  "verbs": ["upload", "validate"],
  "payload_schema": "schema/upload.schema.json",
  "result_schema": "schema/result.schema.json",
  "worker": "worker.py",
  "control_surface": {
    "pane_id": "youtube-upload",
    "title": "youtube upload",
    "entry": "pane.html",
    "data": "state.json"
  },
  "approval": "required",
  "idempotency": "ledger"
}
```

rules:

- payloads are structured fields only, never shell strings or argv
  supplied by the caller. the worker maps fields to its own argv.
- unknown fields refuse. missing required fields refuse. validation
  errors are result data (`status:"refused"`, named reason), not
  crashes.
- every verb has a dry-run/validate path that exercises schema,
  file presence, and argv construction without side effects.
- results are data: `{status, idempotency_key, spec_hash, ...}`
  with extension-specific fields. progress is relay messages.
- credentials stay on the delegate machine; only the worker touches
  them; they never ride payloads, results, or logs.

## approval binding

publishing capabilities are approval-gated, load-bearing:

- tacitus renders a proposal: the exact job spec, human-readable.
- oz approves that proposal. approval records
  `{spec_hash, approved_by:"oz", approved_at, proposal_id}` where
  `spec_hash` is sha256 of the canonical-json spec.
- the dispatched envelope carries spec + approval. the worker
  recomputes the hash and refuses on mismatch, missing approval, or
  approval older than its ttl (default 24h).
- dry-run/validate needs no approval; it has no side effects.
- approval binds to what was shown: any field change is a new
  proposal, new hash, new approval.

## idempotency

- every job carries `idempotency_key`. the worker keeps an append
  ledger keyed by it; a repeat key returns the recorded result
  instead of re-executing.
- ledger write precedes result reporting. a crash between execute
  and report replays as the recorded result, never a second run.
- extension-level dupe guards (e.g. youtube_links) layer on top;
  they do not replace the ledger.

## first extensions

### youtube-upload

verbs: `validate`, `upload`. spec fields: `file` (path on the
delegate), `title`, `description`, `playlist` (id or empty),
`synthetic` (bool), `made_for_kids` (bool, default false),
`keep_private` (bool, default false), `suno_id` (optional,
record-keeping), `idempotency_key`. worker runs the existing
uploader (`C:\Users\oz\tools\yt\yt_upload.py` on the lenovo) with
argv it constructs; channel verification stays in the uploader.
result: `{status, video_id, url, privacy_status, playlist_added,
spec_hash, idempotency_key}`. daily-limit and processing failures
surface as named result states, not worker crashes.

### kinesys-render (proof of generalization)

verbs: `validate`, `render`. spec fields: `playbook`, `audio`,
`out`, `seed`, `idempotency_key`. slice 1 ships manifest + schema +
validate only; render execution is a later slice. its existence in
the same contract — different fields, different result, different
pane — is the generalization test.

## infra shell mounting

- extensions register `control_surface` in their manifest; the
  shell mounts `entry` at `pane_id`, passes theme tokens + auth
  context, and stops there.
- pane data comes from the extension's own state file/endpoint,
  shaped by the extension.
- shell contract stays thin by rule: mount point, identity, theme
  tokens. shared components are opt-in libraries, never required
  shapes.

## casu stub

new infra piece, born visible: casu verb namespace `extensions`
(list/doctor) + doctor debt-by-name until wired
(`delegate-extensions: worker not installed on lenovo`,
`delegate-extensions: infra pane not mounted`), infra viewer entry
per standing rule.

## slices

1. contract + youtube-upload worker (dry-run end-to-end) +
   kinesys-render manifest/validate + trigger cli + pane
   registration stub + casu stub debt. no real upload.
2. lenovo install under grant; dry-run against the real file;
   infra pane mounted in preview.
3. first real upload on oz's approved proposal; result writes back
   to youtube_links.
4. kinesys-render execution; more extensions as workflows demand.

## open questions usage will answer

- approval ttl and whether batch proposals (several jobs, one
  approval) are wanted.
- pane data freshness: poll, push, or on-open.
- whether trigger should ride delegate relay only, or also
  local-agent exec as a fallback rung.
