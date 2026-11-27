# Journal watcher — spec

**Status:** spec only. No build, no Drive writes, no cron created.
**Decision:** oz, 2026-11-26 — the journal reader stays **static but automatic**. A watcher watches the Drive journal folder; when new entries land, it redacts them, rebuilds the reader, and redeploys to journal.casuconsulto.click. The only hard requirement is **minimal delay after he posts a new entry**.
**Live site:** https://journal.casuconsulto.click — 54 entries, 20,707 words, Oct 26–Nov 25, 2026, 21 writing days (stats.json, 2026-11-26).

---

## 1. The pipeline as it exists today (what the watcher automates)

Every step below is already proven by hand on the Nov 23 and Nov 25–26 rebuilds. The watcher changes who runs the steps, not the steps.

| step | today (manual) | watcher (automatic) |
|---|---|---|
| detect | tacitus notices a new doc, or oz says so | Drive folder list vs watermark state file (§4) |
| fetch | Drive CLI export to /tmp; sources untouched | same CLI, same rule (§5) |
| redact | read entry in full, replace names per person map, uniform bars | apply the codified rules + data lists (§6); **stall on anything uncertain** (§8) |
| verify | whole-word sweep for all redacted names → zero matches; bar counts recorded | same sweep, automated, deploy blocked on failure (§6.4) |
| stats + index | stats.json recomputed (`wc -w`, C.UTF-8); human/index.md regenerated | same, automated (§7) |
| rebuild reader | `build_static.js` in `~/workspace/vercel-apps/journal-reader/` regenerates `index.html` + one static page per entry under `entries/` from the corpus | same, driven by the cron worker (§7) |
| deploy | `vercel deploy --prod --yes --scope ozmos` from a temp dir named exactly the project name holding only the deploy files + `.vercel/` linkage (real CLI) | same (§7) |
| verify live | curl the live index + new entry page; confirm the entry text is present in the served HTML with no JS involved | same check, automated fetch (§7) |

**Key structural fact (decided Nov 26, 2026 — the no-JS rule):** the reader is a static site: one real page per entry under `entries/<slug>.html` plus a static `index.html`, all generated from the redacted corpus by the build script `~/workspace/vercel-apps/journal-reader/build_static.js` (Node; parses `~/workspace/journal-public/human/*.txt` + `stats.json` + `human/index.md`, verifies the parse against the embedded reader data, and aborts on any mismatch). The corpus text is still embedded as JS data in every page (search/filter keep working as progressive enhancement), but every entry's full text is also present as static HTML — a dumb client (links/w3m, JS off) reads the whole journal. The watcher therefore runs the build script, not `artifact.edit` (§10, open question 8 — decided).

**Drive folders (ids, copy verbatim):**
- journal root: `1jvBrIlEDCmQj1YuK5SIu7pdGh6RoSYvg`
- journal/human: `17b8bX9xOHTuyZiWsfCetgzM64Bg-20mu`
- journal/human/images: `196J7XtaYn-LC0TbQD_9zc_YCgNt3U5wh`
- journal/dialectical + journal/generative: listed for completeness in detection; new entries overwhelmingly land in human.

**Drive CLI pattern** (folder ids double-quoted inside the JSON — single-quoted ids return 400 Invalid Value):
```
/opt/hatch/bin/hatch_gws_cli drive files list --params '{"q":"<folder-id> in parents and trashed=false","fields":"files(id,name,modifiedTime)","pageSize":100}'
```
Google Docs are fetched with `drive files export` (mimeType text/plain); `.md` files with `drive files get --params '{"fileId":"...","alt":"media"}'`. Fetches go to a scratch dir; **Drive sources are never edited by the watcher**.

---

## 2. Where the watcher runs

A **cron agent job, interval-based**, owned by a goal. This is the shape that already works in this workspace:

- `space-recordings-import` — every 15 min, checks a drop folder, runs a pipeline, quiet when nothing is new, state files make re-runs idempotent, 3-strike failure rule before messaging oz.
- `queue-card-refresh` — every 1 h, Drive list vs watermark, rebuilds only on change, leaves the watermark untouched on failure so the next run retries.
- `recovery-meetings-refresh` — daily 00:05, fetch script → data file → `artifact.edit`, quiet on success.

The journal watcher follows the queue-card-refresh template most closely: poll Drive, compare against a watermark, do nothing when unchanged, rebuild only on change.

**Goal ownership — open question for oz (§10.2).** There is no dedicated public-journal goal today. Candidates: a new goal (e.g. `public-journal-reader`), or the existing `journal-entry-capture-to-living-wiki` goal (but that goal's scope is capturing entries *into* Drive, not publishing them — stretching it would blur two jobs). State files live in the owning goal's `hidden_files/`.

---

## 3. Cadence — what "minimal delay" actually needs

Oz's only hard requirement is minimal delay after he posts a new entry. Honest numbers:

- A cron poll cannot beat its own interval. The runtime's interval cadence allows 5-minute steps (`every: 5m`).
- **Recommended: every 5 minutes.** That is the tightest sensible cadence — tighter (1m) risks overlapping runs, because a full run takes minutes, not seconds.
- Expected end-to-end latency per new entry: poll gap (0–5 min, average ~2.5) + run time (fetch ~1 min, redact + sweep ~1 min, build script ~1–2 min, Vercel deploy ~1–2 min, live verification ~1 min) = **typically 5–10 minutes, worst case ~15 minutes** from oz posting to the entry being live.
- A true push (Drive push notifications / watch channel firing the moment a doc lands) would cut the poll gap to near zero, but the runtime has no Drive webhook listener — the whole orchestration system polls (seneca every 5 min). Push is out of scope for v1; name it as a possible v2 if 5–15 minutes ever feels too slow.

**If 5–15 minutes is not "minimal" enough for oz**, the fallback is a manual trigger: he messages tacitus "new entry up" and the rebuild runs immediately. The watcher does not remove that option.

---

## 4. Detection

On each run:

1. List `journal/human/` (and dialectical + generative) via the Drive CLI pattern in §1. Record `id`, `name`, `modifiedTime` for every file.
2. Read the watermark: `~/workspace/goals/<owner-goal>/hidden_files/journal-watcher-state.json`, mapping Drive file id → `{name, modifiedTime, status}`. Status is one of `published`, `stalled`, `held`.
3. Compare. A change is: a **new Drive file id** (a new entry), or a changed `modifiedTime` on a known id (an edited entry).
4. **Match by Drive file id, never by name.** Drive holds duplicate-named docs (`2026-11-02-hi` ×2, `2026-11-03-perspective` ×2); the corpus disambiguates them as `-a` / `-b`. Name-only matching would confuse them.
5. If nothing changed, stop. No rebuild, no message — quiet, like the other maintenance crons.
6. If something changed, process each changed entry through §5–§7, then update the watermark.

**Edits to existing entries:** re-fetch, re-redact, rebuild — automatic. The redaction pass is re-run on the full new text, not diffed, so a name added in an edit is caught.

**Deletions / renames in Drive:** do **not** auto-remove from the public reader. Flag for tacitus review (open question 6). A deleted Drive doc may mean oz withdrew the entry — or a misclick. The watcher never silently un-publishes.

---

## 5. Fetch

- Export the changed Google Doc(s) as text/plain to scratch. Never write to Drive.
- **Empty doc → stall, don't publish an empty entry.** Two docs in the corpus were empty (image-only content): `2026-10-26-chantix-nic-cessation` and the second `2026-11-03-perspective`. Their content exists only as scans, which the reader does not show. An empty export means the entry needs a transcription decision — flag it (§8), don't ship a blank page.
- **New scans are out of scope for the reader.** Scans are hidden from the reader by oz's decision (Nov 23). The watcher must never add a scan to the reader. New scans (e.g. the 6 from Nov 24–25) go to a **durable staging path** under the owning goal's `hidden_files/` — not /tmp, which is wiped between runs — so oz can decide on cropping/redaction later. The watcher logs their arrival and stops there.

---

## 6. Redaction — the rules, codified as data

This is the load-bearing section. Oz's chat phrasing was "redacts all names in this directory" — **that is not literal**. Three names are cleared by him and must stay in, and several classes of names were never redacted. The watcher applies the existing rules with a cleared-names list, exactly as the Nov 23–26 passes did by hand.

### 6.1 The rule (oz, Nov 23, unchanged)

Redact or change the names of **any other people** — they haven't opted in. No redaction for anything about oz himself; his own name (oz / Gary) stays as-is.

### 6.2 The method (oz, Nov 23)

Every redaction is one uniform six-block black bar, `██████` — SCP style. No per-person tags, no roles, no length signal, so nothing can be correlated across entries. A bar replaces **only the name**; surrounding role text stays ("speaking with ██████ (my counselor)").

### 6.3 The data files the watcher reads

Three lists, stored as data (JSON) under the owning goal's `hidden_files/`, so a future clearance is a data edit, not a code change. **The redacted-names list must never be written into Drive or into the operating note (§9)** — it is the person map, and the private REDACTION-LOG.md is the only place it lives in full.

**a) `redacted-names.json` — names that always become bars.** The 23 names from the Nov 23 pass, minus the two since cleared (Nik, Tracy):
Taylor, Tina, John, Jeff, Anna, Ritchie, Patrick, Keith, Kevin, Mike, Jackie, Brooke, Aaron, Billy, Anthony, Brittany, Alex, Angelica, Edward, Pamela, Matthew Walton, Virginia, plus "Nick" (see below).

- "Nick" is Nik — oz confirmed Nov 23 that Nick is Nik, his peer support specialist. The watcher treats "Nick" as the cleared name Nik, not as a redaction.
- Case-insensitive whole-word matching. "Matthew Walton" matches as a phrase; "Walton" alone also matches (the log's sweep covered both).
- New occurrences of these names in new entries are barred automatically, no human needed.

**b) `cleared-names.json` — names that stay in, by oz's explicit call:**
- **Nik** — peer support specialist, cleared Nov 23 ("fine to mention by name"). Covers "Nick" too.
- **Steve** — fellow Recovery Unplugged alum, cleared Nov 25, 23:08 CST. 6 sites un-redacted in the Nov 25 addendum.
- **Derrick** — fellow alum, cleared Nov 25, 23:08 CST. 1 site in the Nov 25 alumni entry. **Spelling unconfirmed** — oz (Nov 26) isn't sure of the spelling, isn't even sure that's his name. Kept exactly as written in the entry, with the "(Derrick? I think?)" marker. If oz learns the real name/spelling, the list is updated and the entry is re-processed.
- **Tracy** — counselor, cleared Nov 26, 10:00 CST. 5 sites restored verbatim across aa-bouldin, first-day-out, process-group-page-1, nondescript. Off the redacted list going forward.

**c) `never-redact.json` — names that were never redacted and never will be unless oz says otherwise:**
- Public / historical figures: Adam Neely, Karl Popper, Gandhi, William Cooper, Zeno, Hegel.
- "Markus" — the agent system's name / oz's graffiti-character alias, not another person in his life (3 mentions, left as-is per oz, Nov 23).
- Team names, brands, products, gear, stores (Chip-Faced, Nomads, ChatGPT, Gemini, Suno, microKorg, Steam, etc.).
- "tacitus" (the assistant, not a person). "My roommate" (never named — left as-is; the inference risk is inherent to the text, not fixable by redaction).

### 6.4 Verification (runs on every rebuild, deploy blocked on failure)

After redaction, case-insensitive whole-word sweep of the new/changed text for **every name in `redacted-names.json` → zero matches required**. This is the same sweep that verified the Nov 23 pass (25 names, zero matches) and the Nov 25 additions (27 names, zero matches). If the sweep finds anything, the run aborts: no rebuild, no deploy, state marked `stalled`.

### 6.5 The honest limit: new names the watcher has never seen

The Nov 23 pass worked because a human **read every entry in full** and judged each name in context. A watcher cannot do that judgment call. It can only do two things:

1. Apply the known lists (§6.3) deterministically.
2. Run a **candidate-name detector** over the new text — capitalized words / phrases in name positions that match neither list — and **stall on any hit**.

**On any uncertain name, the watcher stalls and flags. It never publishes an unredacted name.** This is the core safety rule, and it means the watcher is not fully hands-off: the first time a new person appears in the journal, a human (oz, or tacitus with oz's call) decides cleared-or-redact, the lists are updated, and the entry goes out on the next run. The watcher automates the known-names case and the rebuild; it escalates the judgment case. That trade is the price of the privacy rule, and the spec does not pretend otherwise.

Open design point for build: how good the candidate detector needs to be (simple capitalized-word heuristic vs. something smarter) — §10, open question 3.

---

## 7. Rebuild + deploy

1. Write the redacted text into the public corpus at `~/workspace/journal-public/human/<file>.txt` (same naming as today: `YYYY-MM-DD-topic`, `-a`/`-b` for duplicate-named docs).
2. Recompute `stats.json` (`wc -w` under C.UTF-8 per file; bars are not words — same method as today) and regenerate `human/index.md` (54 entries today; the stale Nov 12 index listing 35 was already fixed by hand on Nov 23 — the watcher regenerates it every rebuild so it can't go stale again).
3. Rebuild the reader with the build script: run `node build_static.js` in `~/workspace/vercel-apps/journal-reader/`. It parses the corpus (text, meta block, telemetry section per entry), verifies the parse against the reader data already embedded in `index.html`, and aborts on any mismatch instead of shipping a wrong page; then it regenerates `index.html` (static list + first entry rendered) and one static page per entry under `entries/<slug>.html`. A genuinely new entry is built from the corpus with a derived title and an empty scan list, and the script prints it for human review — titles especially are editorial and the header line in a `.txt` is often not the display title. The script is idempotent (safe to re-run). No `artifact.edit`, no hand-editing of a space's artifact directory.
4. Deploy with the real Vercel CLI: copy only the deploy files (`index.html`, `entries/`) plus the `.vercel/` linkage into a temp dir named exactly `journal-reader`, and run `vercel deploy --prod --yes --scope ozmos` from there, project `journal-reader` (`prj_vckzYhcb9NIf8lt2w4qj0v95l0Z4`, team ozmos). Keep the `.vercel/` linkage in the source dir afterwards. `build_static.js` itself is not deployed.
5. **Verify live before reporting success:** fetch the live index and the new entry's page from journal.casuconsulto.click with curl and confirm the new entry's title and text are present in the served HTML with no JS involved, the entry count / word total match stats.json, and the redaction bars are present as `<span class="redact">`. (The JS-enhanced version is checked separately by running the page's own render code against the static HTML; a live browser session is not part of the automated check.)
6. Update the watermark (`status: published`, new modifiedTime, current time as `last_rebuild`).
7. Quiet on success — no message to oz. The entry just appears.

---

## 8. Failure handling — stall, never publish

| failure | watcher does |
|---|---|
| candidate/uncertain name (§6.5) | stall the entry, mark `stalled` in state, **message oz once** in the main chat with the candidate name + entry, asking cleared-or-redact. Later runs stay silent while stalled. Once oz answers, the lists are updated and the entry publishes on the next run. |
| redaction sweep finds a known name (§6.4) | abort the run, no deploy, mark `stalled`, message oz once (this should never happen — it means a list or the redactor broke). |
| empty doc (§5) | stall, flag for transcription decision. |
| fetch failure (Drive/CLI error) | leave the watermark unchanged so the next run retries; no message on a single failure. |
| build script failure | leave the watermark unchanged so the next run retries; no message on a single failure. |
| deploy failure | leave the watermark unchanged; the previous Vercel deployment stays live, so the site is never left broken. No message on a single failure. |
| same failure on 3 consecutive runs | message oz once in the main chat with the error (same 3-strike rule as space-recordings-import). |
| Drive deletion / rename (§4) | do not auto-remove; flag for tacitus review. |

**The invariant, in one line:** the watcher may fail to publish, but it may never publish an unredacted name, an empty entry, or a broken reader.

---

## 9. The Drive index.md operating note

Oz's idea: an addition to the index in the journal Drive folder stating how the folder operates — a redacted copy is maintained, names are redacted, and the watcher does it.

**⚠️ Flag: writing this to Drive needs oz's explicit confirmation first (standing rule: confirm before any Drive write). The text below is a draft only — nothing has been written.**

**Second flag — the current index.md is wiki-generated.** The journal root `index.md` in Drive was generated 2026-11-12 as part of the living-wiki full-index coverage. Appending a hand-written section to a generated file is fragile: the next wiki index regeneration could clobber it. Two options:

- **(a) Append to `index.md`** (oz's original phrasing) — and teach the wiki index generator to preserve a marked section. Needs a generator change.
- **(b) A separate file, e.g. `HOW-THIS-FOLDER-WORKS.md`, in the journal root** — no generator change, nothing to clobber, same discoverability for anyone opening the folder. Recommended.

**Draft text** (for either location; lists cleared names only — the redacted-names list must never appear in Drive):

> # How this folder works
>
> This is oz's journal — handwritten pages (as Google Docs plus scans) and formalized dialectical / generative writing. The originals here are unredacted.
>
> A redacted public copy is maintained automatically. A watcher checks this folder every 5 minutes; when a new entry lands, it publishes a redacted copy to the public journal reader at journal.casuconsulto.click. Names of other people are replaced with a uniform black bar (██████). Nothing about oz himself is redacted.
>
> These names are NOT redacted, by oz's explicit call: Nik (peer support specialist), Steve and Derrick (fellow Recovery Unplugged alumni), Tracy (counselor). Public and historical figures are not redacted either.
>
> If a new name appears that the watcher doesn't recognize, it holds the entry and asks oz whether to clear the name or redact it — it never publishes a name it isn't sure about.
>
> Scans (the handwritten photos in human/images/) are not published by the watcher. Oz decides about scans separately.
>
> The full redaction record lives with oz, not in this folder. Do not edit this note without checking with oz first.

---

## 10. What oz needs to approve before build

1. **Cadence** — 5-minute polling, ~5–15 min end-to-end. Is that "minimal delay" enough, or does he want a manual "publish now" trigger as well?
2. **Goal ownership** — new goal for the public journal reader, or stretch the existing capture goal?
3. **Candidate-name detection** — how the watcher spots unknown names (§6.5). Simple heuristic is enough to start, but it will stall more often (false positives on capitalized words that aren't names). Smarter detection means fewer stalls but more build work.
4. **Stall messaging** — message oz once per stalled entry (recommended — it's his call), or batch stalls for tacitus to triage first and only bother oz when tacitus can't decide?
5. **Scans** — watcher ignores new scans entirely, or stages them durably under the goal's `hidden_files/` and logs their arrival?
6. **Deletions** — if a doc disappears from Drive, auto-remove it from the public reader, or always flag for review? (Spec recommends flag.)
7. **Operating note** — append to the wiki-generated `index.md` (needs a generator change) or a separate `HOW-THIS-FOLDER-WORKS.md` (recommended)? And the explicit go-ahead for the Drive write itself.
8. **Build path — DECIDED Nov 26, 2026 (the no-JS rule): a build script, not `artifact.edit`.** `~/workspace/vercel-apps/journal-reader/build_static.js` generates per-entry static pages + a static index from the corpus (`~/workspace/journal-public/`), deployed via the Vercel CLI (§7). The single JS-rendered `index.html` via `artifact.edit` is retired for this reader: it left the whole journal unreadable with JS off. The corpus stays the source of truth for entry text/meta/telemetry (verified against the embedded reader data on every build); the reader data in `index.html` remains the source for the fields the corpus does not carry (display titles, date/day labels, scan lists, two hand-written telemetry one-liners).
9. **Derrick spelling** — still unconfirmed; the cleared list keeps "Derrick" as written. No action needed unless oz learns the real name.

## 11. Open questions (no decision needed before build, but recorded)

- Should the watcher also cover `dialectical/` and `generative/` for new entries, or human only? (Spec includes them in detection; they're formalized corpora, so new arrivals are rare.)
- The 6 Nov 24–25 scans were staged in /tmp, which is wiped between runs. The watcher spec requires durable staging (§5) — but whether those 6 scans survive, and whether oz wants them cropped/staged at all, is still his call from Nov 25.
- Push notifications (Drive watch channel) as a v2 if 5–15 minutes ever feels too slow.
- The "Keith and Brooke ... become an item" sentence (§6 of the redaction log) is still an open question for oz — keep or cut. It doesn't block the watcher; it only matters if that entry is ever re-processed.
- "Markus" stays as-is unless oz says otherwise (one-line change).

## 12. Non-goals

- Not a live Drive-direct reader (the queue-viewer pattern). Oz picked static-but-automatic.
- No Drive writes by the watcher, ever — except the operating note, and only after oz's explicit confirmation.
- No scan publication, no scan redaction by the watcher.
- No changes to the redaction rule itself. If oz clears or re-redacts a name later, the data lists are updated and affected entries are re-processed on the next run.
- No auto-delete from the public reader.

---

## Sources grounded in

- `~/workspace/journal-public/` — redacted corpus (54 entries), `stats.json` (20,707 words), `redact_to_bars.py`, `human/index.md` (regenerated, 54 entries), `REDACTION-LOG.md` §§1–10 (private; the person map stays there and is **not** reproduced in this spec beyond the cleared names oz has already made public by his own calls).
- `~/workspace/vercel-apps/journal-reader/` — deployed `index.html` (162 KB, v10, Nov 26 16:12), `.vercel/project.json` (journal-reader, team ozmos).
- Cron patterns: `queue-card-refresh` (hourly, Drive-list vs watermark), `space-recordings-import` (15 min, state files, 3-strike rule), `recovery-meetings-refresh` (daily 00:05, fetch → artifact.edit).
- Drive folder ids from the workspace record (journal root / human / images).
