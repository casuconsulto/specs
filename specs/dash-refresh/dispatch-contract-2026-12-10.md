# dispatch + read-only — build contract (coordinator, Dec 10 2026)

Oz approved "build dispatch and the read-only view" Dec 10 2026 ~16:57 CST.
Sketch: `~/workspace/dash-refresh/dispatch-and-readonly-sketch-2026-12-10.md`.
This file is the contract every piece builds against. If a piece must deviate,
say so in its report — do not silently change a field name or route.

**CORRECTION — Dec 10 2026 ~21:57 CST (oz): the /view link is PUBLIC, no token at all.**
No token to view, no 401 for a missing token, no "invalid link" state. It is a
public read-only link to share to show someone what the dashboard looks like.
It presents the minimal necessary subset to reproduce the information on the
regular dash, minus the actions — same information (task groups, counts,
cad/pems, digest, github, weather, agenda), no dispatch section, no check-off/
edit affordances, nothing action-related or internal. The main authed view is
untouched (passcode gate, dispatch, check-off stay). The earlier token-gated
/view design (Dec 10 build) was wrong and is retired — do not re-add a token
to /view. Every token-gated /view clause below is superseded by this note.

## pieces + owners (parallel)

- A — tasks API (`~/workspace/tasks-api/`, EC2 :8005): dispatch fields,
  `POST /tasks/{id}/dispatch`, CORS + JSON auth mode, `fetch_tasks.py` passthrough.
- B — bidipoqo service (`~/workspace/wake-trigger/service/`, EC2 :8004):
  machine submit endpoint + token, restart, live verify.
- C — space UI (`your-muse-dash` artifact): dispatch box, inline report,
  polling, in-space sign-in, `DASH_READONLY` flag support in artifact JS.
- D — dashboard (`~/workspace/vercel-apps/dashboard/`): proxy routes,
  public read-only route, `build-shell.py` view variant, sync/deploy.

## shared names (do not rename)

Dispatch fields on a task (all nullable except state when set):
- `dispatch_state`: null | `queued` | `working` | `ready` | `done` | `error`
  (`ready` = needs oz's call, report attached; `done` = verifiably complete)
- `dispatch_job_id`: bidipoqo event id, e.g. `bp-20261210-...`
- `dispatch_report`: short text, latest worker report (shown inline on the item)
- `dispatch_updated_at`: ISO UTC timestamp of the last dispatch write

## A — tasks API

- New columns on `tasks`: `dispatch_state TEXT`, `dispatch_job_id TEXT`,
  `dispatch_report TEXT NOT NULL DEFAULT ''`, `dispatch_updated_at TEXT`.
  Migration: `ALTER TABLE` if missing, at `db()` startup (same pattern as
  the existing `CREATE TABLE IF NOT EXISTS`).
- `GET /tasks`, `GET /tasks/{id}`, `GET /tasks/export` include the four
  fields. `PATCH /tasks/{id}` accepts `dispatch_state` (validated against
  the five values), `dispatch_report`, `dispatch_job_id` (write auth only),
  each write logged to history.
- `POST /tasks/{id}/dispatch` (write auth: tasks session cookie OR Bearer
  session token — both already supported by `authed_write`):
  - Body: `{ "instruction": "<oz's text, required, max 2000 chars>" }`.
  - Atomic gate: if the task's `dispatch_state` is `queued` or `working`,
    return 409 `{"ok": false, "error": "dispatch already active"}`.
    (That is the rate limit: one active dispatch per item. Record any
    further limit you add; do not add an hourly cap unless the 409 proves
    insufficient — keep it to the one-active rule for now.)
  - Sets `dispatch_state=queued`, clears `dispatch_report`, logs history
    action `dispatched` with the instruction as note.
  - Then submits the job (see below) and stores the returned id in
    `dispatch_job_id`. If the submit fails, rolls the state back to
    `error` with a report of the failure and returns 502.
  - Response: `{"ok": true, "task": <task>, "job_id": "bp-..."}`.
- Job submit (server-to-server, EC2 loopback): `POST
  http://127.0.0.1:8004/api/bidipoqo/submit-machine` with
  `Authorization: Bearer <BIDIPOQO_SUBMIT_TOKEN>` (read from env per
  request, never logged, never in a file other than the EC2 service env)
  and body `{ "text": "<freeform message, see template below>" }`.
  Returns `{"ok": true, "id": "bp-..."}`. Retry once on a network error
  only; never submit twice for one dispatch.
- CORS: add `CORSMiddleware` allowing origin `*`, methods GET/POST/PATCH,
  headers `Authorization`, `Content-Type`. No credentials (Bearer only).
  All routes still require auth; CORS alone grants nothing.
- JSON auth mode: `POST /tasks/auth` with `Accept: application/json`
  (or `?format=json`) returns `{"ok": true, "token": "<session token>"}`
  instead of the redirect+cookie, so the space can mint a Bearer token
  after oz types the passcode. The passcode itself is never stored by
  the client. (Cookie flow unchanged.)
- `fetch_tasks.py` (`~/workspace/dash-refresh/fetch_tasks.py`): pass the
  four dispatch fields through into the emitted dash item JSON, verbatim.
- Deploy: `./deploy.sh` per `~/workspace/tasks-api/README.md`, restart
  `tasks.service`, curl-verify live (`/tasks/health`, a `GET /tasks/<id>`
  with the read token showing the new fields). Commit on the tasks-api
  working branch; say which branch. Never force-push.

## B — bidipoqo machine submit

- New endpoint `POST /api/bidipoqo/submit-machine` in
  `~/workspace/wake-trigger/service/app.py`, same signing/storage code
  path as `/submit`, type hardcoded `freeform`, but:
  - Auth: `Authorization: Bearer <BIDIPOQO_SUBMIT_TOKEN>` (env var,
    timing-safe compare). No session cookie accepted here.
  - Text cap: 20000 chars (the dispatch message carries full item data;
    the web path keeps its 2000 cap).
- Token: generate a fresh random token (32+ bytes, hex). Write it to the
  EC2 bidipoqo service env AND to the EC2 tasks service env
  (`BIDIPOQO_SUBMIT_TOKEN=...`, mode 600 files, on the box — you own the
  value, do not print it, do not put it in chat, memory, or any repo
  file). Restart `bidipoqo` service after the env change; the tasks
  service reads it per request so no tasks restart is needed for the
  token alone (Child A restarts tasks for the code deploy anyway).
- Verify live: a machine submit of a one-sentence hello returns an id,
  the event shows in `pending`, and `GET /api/bidipoqo/status?id=...`
  reaches `ok`. Use a scratch message; it is a hello, not a dispatch.
- Commit on the wake-trigger working branch; say which branch.

## freeform dispatch message (composed by A, read by the worker)

The worker is a bidipoqo hook worker (full Muse instance, runs on the VM,
cannot send chat messages). The message below is the entire instruction
it gets — it must be self-contained. Template (A fills the brackets):

```
You are handling a dispatched task from oz's Muse Dash.
Dispatch job <job_id> for task <task_id>.

Task: <headline> (area: <area>, status: <status>, priority: <priority>, state: <state>)
Summary: <summary>
Details: <details>
Request: <request>
Latest history: <up to 5 recent history rows, "ts — action — note">

Oz's instruction: <instruction>

Do the work, or investigate it if you cannot do it directly. Rules:
- If you can complete the task, complete it — but only mark it done when
  the done-ness is verifiable from a live source or a file you can read.
  Never mark done on your own say-so.
- Never delete the task. Never change its headline or id.
- Write back through the tasks API with the bridge token. Read the token
  from ~/.config/tasks/bridge-token on this VM (read the file; never
  print the value, never put it in a result, a file, or a message):
  - When you start: PATCH https://api.casuconsulto.click/tasks/<task_id>
    {"dispatch_state": "working"} with Authorization: Bearer <token>.
  - When finished: PATCH the same URL with {"dispatch_state": "done",
    "dispatch_report": "<what you did>"} ONLY if the task is verifiably
    complete (and then also POST /tasks/<task_id>/check with a note), or
    {"dispatch_state": "ready", "dispatch_report": "<what needs to go
    next, and exactly what decision oz needs to make>"} if it needs oz.
  - On failure: {"dispatch_state": "error", "dispatch_report":
    "<what failed>"}.
- Also write your normal result to the spool as usual; the tasks API
  write-back is what the dash displays.
```

## C — space UI (your-muse-dash artifact)

- Dispatch box inside the item detail dialog (where "Continue with Muse"
  lives today). Per item: a suggestion line + a free-text textarea
  prefilled with the suggestion + a Dispatch button.
- Suggestion derivation (at render time, from the item's data only):
  - If `item.request` is present and does not start with "None" → use it.
  - Else if status is `waiting` → "check whether the thing this is
    waiting on has moved, and report back what changed."
  - Else if status is `needs_you` → "do the prep for this so oz only has
    to make the call — report back what the call is and what you recommend."
  - Else → "look at this task and either do it or report back what's
    blocking it and what should happen next."
- Confirm step (required): first tap arms a confirm panel ("this wakes a
  worker — send?") with Send / Cancel; only Send posts. A mis-tap must
  not dispatch.
- Submit: `POST https://api.casuconsulto.click/tasks/<id>/dispatch`
  with `Authorization: Bearer <token>` and `{"instruction": text}`.
  Token source: `localStorage['muse-dash-dispatch-token']`. If absent,
  the dispatch box shows a sign-in line instead: passcode input +
  "sign in" → `POST https://api.casuconsulto.click/tasks/auth?format=json`
  with `{"passcode": ...}` → store the returned token only (never the
  passcode). On 401, clear the stored token and re-show sign-in.
  On 409, show "a dispatch is already active for this item".
- Inline report: if the item carries `dispatch_state`/`dispatch_report`,
  render a dispatch block in the dialog (and a small state pill on the
  item row): `queued` / `working` / `ready — <report>` / `done — <report>`
  / `error — <report>`. `ready`/`done`/`error` are terminal for polling.
- Polling: while any visible item has state `queued`/`working`, poll
  `GET https://api.casuconsulto.click/tasks/<id>` (Bearer token) every
  15s, update the inline block in place, stop at a terminal state.
  No polling when nothing is active.
- `DASH_READONLY` flag: the artifact JS reads
  `window.DASH_READONLY === true` (set before the render sequence).
  When true, the artifact renders with NO action affordances at all:
  no dispatch box, no "Copy request" button, no "Continue with Muse"
  textarea, no Customize button/sheet. Navigation (expand/collapse,
  dialogs, crossword) stays. The flag must be respected by every render
  path, not just the dialog.
- Apply with `artifact.edit` on slug `your-muse-dash`. Verify in a live
  render: dispatch box + derived suggestion + free text on an item,
  confirm step, sign-in flow, inline report rendering with sample
  dispatch data, no console errors, phone width clean. Do NOT run a
  real dispatch from the artifact until A+B report live — the live
  end-to-end test is the coordinator's step. Commit nothing to a repo
  here (the artifact is the surface); record the edit in your report.

## D — dashboard

- New Vercel functions (same `_lib.js` auth pattern, `requireUi`):
  - `POST /api/dashboard/dispatch` `{task_id, instruction}` → calls
    `POST https://api.casuconsulto.click/tasks/<task_id>/dispatch`
    with `Authorization: Bearer <TASKS_BRIDGE_TOKEN>` (env, Config-type),
    returns the tasks API response verbatim. 401 without a dashboard
    session. Validates `task_id` (same `^[a-z0-9][a-z0-9\-_]*$`) and
    instruction (required, ≤2000 chars).
  - `GET /api/dashboard/dispatch-status?task_id=<id>` → `GET
    https://api.casuconsulto.click/tasks/<id>` with
    `Authorization: Bearer <TASKS_READ_TOKEN>` (env), returns
    `{"ok": true, "dispatch": {state, job_id, report, updated_at}}`.
    401 without a dashboard session.
  - `GET /api/dashboard/view-data` → the read-only data route. PUBLIC:
    no token, no dashboard session, no session cookie set, no 401.
    Returns `{ok: true, data}` exactly like `data.js`, but the minimal
    necessary subset to reproduce the information on the regular dash —
    same information (task groups, counts, cad/pems, digest, github,
    weather, agenda), minus anything action-related or internal. Must
    never accept the refresh token or the bridge token, and must never
    expose them or any dispatch/write affordance.
  - Add `TASKS_READ_TOKEN` and `TASKS_BRIDGE_TOKEN` as Config-type env
    vars (values from the VM files — read them from `~/.config/tasks/`
    at deploy time only, never print or store them elsewhere). Note:
    `vercel env pull` redacts Secret-type vars as `[SENSITIVE]` — use
    `--type config` when adding, same as the Dec 6 dashboard lesson.
- Read-only shell: `build-shell.py` emits a second file `view.html`
  from the same fresh export, identical shell but:
  - `window.DASH_READONLY = true` set before the render sequence,
  - no passcode gate at all,
  - data loads from `/api/dashboard/view-data` (public, no token).
  - Add a `vercel.json` rewrite: `/view` → `/view.html`.
  - `view.html` must contain no token, no `DASHBOARD_` env names, no
    gate markup. The dispatch JS may exist in the file (flag-gated) but
    no dispatch affordance may render when the flag is on.
- View link: the shareable link is `https://dashboard.casuconsulto.click/view`
  — public, no token. The Dec 10 token-gated view design (KV key
  `dashboard:view-token`, `?token=...` links, token rotation) is retired;
  do not generate, store, or accept a view token anywhere.
- Deploy set: `dashboard_sync.py` deploys `index.html + api/ + assets/ +
  .vercel/` from a temp dir — extend its allowlist to also copy
  `view.html` and `vercel.json`. (Edit the script, keep its log format.)
  Order: run the shell sync only AFTER Child C reports the artifact
  edit done AND a fresh export exists — `dashboard_sync.py` builds
  from the export file on disk and does not re-export (Dec 10 gotcha).
- Verify: root 200, gate present, data 401 without auth, 0 private
  strings in served HTML; `/view` renders the public read-only dash
  with NO dispatch box, NO copy-request, NO customize, NO check-off
  anywhere in the rendered DOM, and shows the same information as the
  regular dash (task groups, counts, cad/pems, digest, github, weather,
  agenda); `/api/dashboard/view-data` returns the data with no token
  and no session; a write attempt from the view (POST dispatch with no
  session) fails 401. Commit on the dashboard working branch; say which
  branch. Never force-push.

## standing rules for all pieces

- Commit frequently in every repo touched (every substantial change its
  own commit). Never force-push or rewrite history. Land on working
  branches; do not merge into main yourself.
- Never print, paste, or store a token/passcode value in chat, memory,
  a repo file, or a log. Token values travel only: env files (mode 600),
  KV, or direct tool input to the intended service.
- Verify live with curl (and the artifact render) before calling
  anything done. A deploy that was not curl-verified is not done.
- The passcode is recorded nowhere. Never ask oz for it, never invent it.
