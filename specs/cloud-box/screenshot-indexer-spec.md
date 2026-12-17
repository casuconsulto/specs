# semantic screenshot indexer — spec draft v0.1 (discussion-grade, not a build go)

oz, dec 16 2026 21:39 cst: "man i need to do a semantic screenshot indexer thing for
windows that triggers on all my screenshots. and turns them into urls in the up.
service."

status: spec only. oz has not said build. open decisions at the end are oz's.

## 1. what it is

every screenshot oz takes on the lenovo automatically becomes:

1. a url in the up service (`up.casuconsulto.click/img/<id>[/<name>.png]`),
2. a row in a semantic index: ocr text + vision description + embedding,
   searchable by meaning ("that error dialog from tuesday", "the deck crash"),
   not just filename/date.

the point is retrieval. screenshots are currently write-only memory: taken,
maybe pasted somewhere, then unfindable. this makes the pile addressable.

## 2. grounded facts this spec rests on (verified dec 16)

- up service: box, port 8005 behind caddy at up.casuconsulto.click. `/img`
  `/audio` `/txt`, image limit 10mb, sidecar metadata json, preserve-filename
  readable tail (`/img/<id>/my%20shot.png`, display-only, lookup by id).
  uploads are gated: hardchats flow is `GET /api/bouncer/upload-token` ->
  POST to up with token. **gets are unauthenticated: an up url is public to
  anyone who has it.** ids are unguessable-ish, but public-by-url is the
  semantics. this matters, see §7.
- lenovo ollama models today: lfm2:latest, phi4-mini:latest,
  liquid-lfm:latest, llama3.1:8b. **none is a vision model.** local vision
  means pulling one (moondream ~1.7gb, qwen2.5-vl:3b ~2gb, llava:7b ~4.7gb
  class) onto a cpu-only ryzen 5500u / 40gb box. feasible, slow-ish
  (seconds-to-tens-of-seconds per image), fine for async indexing.
- harness routes cloud vision already (gemini etc); local parked
  (ollama_first=false, explicit local calls work).
- casu-deck is the windows daemon (wpf, modules, palette, error reporting);
  local-agent is the gated harness (read-only resting state, grant-gated
  writes, exec layer building dec 16). deck owns windows-side presence;
  local-agent owns gated agent access. this indexer is oz's own automation,
  not agent access — that distinction drives §3.
- box is 1vcpu/961mb with memory caps on everything. index store must be
  light: sqlite, no vector db service.

## 3. capture trigger — where it lives

options:

a. **casu-deck module (recommended).** deck already runs always-on in oz's
   session, has palette/tray presence for pause toggle + status, and module
   seams. watcher + queue + uploader as a deck module; deck crash/restart
   loses nothing because the queue is on disk (§6).
b. standalone windows service / scheduled task. survives deck restarts, but
   no ui surface, another thing to install/update, and pause/denylist ux
   would need inventing. deck already solved presence.
c. local-agent job. wrong layer: local-agent is the gate between tacitus and
   the lenovo. oz's own screenshot pipeline shouldn't need grants to run, and
   routing it through the agent harness conflates "oz automation" with
   "agent access". local-agent later gets a read/search tool over the index
   under grant, that's the right seam.

sources watched (all three, dedupe by hash):

- `Pictures\Screenshots` (win+prtsc, win+alt+prtsc game bar variants land in
  `Videos\Captures` — include or not, config).
- snipping tool save folder (win+shift+s saves to Pictures\Screenshots on
  win11 when autosave on; clipboard-only when off).
- **clipboard image watch**: win+shift+s default is clipboard-only, and oz
  pastes screenshots into chat constantly — clipboard is probably the
  majority source. clipboard watch is also the most invasive (§7): it sees
  every image copied, not just screenshots. config: clipboard source on/off
  separately, default decision is oz's (open decision 2).

mechanics: filesystemwatcher + clipboard listener -> debounce (file size
stable across two polls, snipping tool writes non-atomically) -> sha256 ->
dedupe against index (same image re-copied/re-saved = same row, bump
last_seen) -> enqueue. foreground window title + process name captured at
trigger time (deck can read it; for folder events it's approximate —
screenshot may be seconds old by the time the file lands; record
`title_confidence: exact|approx`).

## 4. upload

- auth: reuse upload-token flow? that token is minted by bownser api for
  hardchats sessions. cleaner: dedicated long-lived indexer credential
  scoped to POST /img only, stored in windows credential manager / dpapi,
  revocable server-side, never in repo. up service change: accept scoped
  bearer for /img, rate-limit it.
- url shape: existing `/img/<id>` + preserve-filename tail with a generated
  name (`2026-12-16-2139-deck-error.png` — date + slug from ocr/description
  once indexed; initial upload may precede indexing, so either upload after
  index (url late) or rename-tail later (tail is display-only, so a later
  sidecar update can change it without breaking the id url). spec: upload
  immediately with timestamp name, update sidecar slug when description
  lands.
- sidecar metadata (extends existing sidecar): captured_at, source
  (folder|clipboard|backfill), app/process, window title, dimensions,
  sha256, ocr_text, description, tags, index_version, privacy class (§7).
  ocr/description in sidecar means up service alone can serve a dumb search;
  the real index (§5) mirrors it.
- retention/delete: delete = remove file + sidecar + index row, from deck
  palette and web ui. no auto-expiry by default; optional age-based prune
  is oz config, off. disk math: png screenshots ~200kb-2mb; 20/day = ~10gb/yr
  worst case on a 24gb box disk shared with everything. webp transcode on
  upload (lossy q90, typically 5-10x smaller, visually identical for ui
  screenshots) with original kept only if oz configures it — open decision 4.
  box disk is a real constraint, not a hypothetical.

## 5. semantic index

pipeline per screenshot, async, each stage independently retryable:

1. **ocr**: local. windows.media.ocr (built-in, free, decent) or tesseract.
   ocr text is the highest-value signal for ui screenshots and it never
   needs to leave the lenovo. do this stage local unconditionally.
2. **vision description**: one paragraph + tags + "what app/screen is this".
   where it runs is the privacy/cost/quality tradeoff:
   - cloud (gemini flash class via harness): best quality, ~free at this
     volume, but the image itself leaves the lenovo to a third party.
   - local ollama vision model: nothing leaves, quality lower, cpu seconds
     per image, one more model resident/pull. async queue makes latency
     irrelevant.
   - hybrid: local by default; cloud only for rows oz explicitly escalates
     ("describe better") from search ui.
   recommendation: hybrid with local default — screenshots contain anything
   (recovery, chats, credentials on screen), and "triggers on all my
   screenshots" + cloud-by-default is exactly the shape that leaks something
   eventually. open decision 3.
3. **embedding**: over ocr+description+title+tags concatenated. local
   embedding model via ollama (nomic-embed-text class, small) or cloud.
   embedding of text that already left (if cloud vision) is moot; if local
   vision, keep embedding local too — embeddings leak content.
4. **store**: sqlite on box (next to up files; index and urls co-located,
   search works when lenovo is off) with fts5 over ocr/description/title +
   embedding blobs, cosine in-process (thousands of rows, brute force is
   fine, no vector extension needed at this scale). lenovo keeps the queue
   + a local mirror of rows it produced for offline search in deck.
   sqlite file is the backup unit; nightly copy into existing backup flow.
5. **search surfaces**, in order:
   - deck palette: type query, thumbnails + url copy. primary.
   - web ui at a casuconsulto.click subdomain (auth-gated, unlike up urls):
     grid, search, delete, privacy class toggle, escalate-to-cloud button.
   - mcp tool via casu-mcp (`screenshots_search`) so tacitus can find
     "that screenshot" when oz references one — read-only, returns url +
     description; this is where it pays rent in chat.
   - tcpbot: skip. channel posting screenshots is a share action, not
     search; oz pastes the url himself. revisit only if oz asks.

## 6. queue / failure / offline

- durable on-disk queue on lenovo (sqlite or append-only jsonl + files):
  states captured -> uploaded -> ocr -> described -> embedded -> done,
  each transition persisted. deck restart, lenovo sleep, box down, wifi
  gone: resumes, exponential backoff, no lost screenshots, no duplicates
  (sha256 idempotency key end to end; up upload accepts client-supplied
  idempotency key so retry-after-timeout doesn't double-upload).
- original file is never moved/deleted by the indexer. folder screenshots
  stay where windows put them; clipboard images are written to a local
  archive folder (that's new retention of clipboard content — §7).
- poison rows (corrupt png, 40mb capture) park in failed state with reason,
  visible in deck status, one-click retry/discard. never wedge the queue.

## 7. privacy gates — the section that decides if this is safe to run

screenshots may contain anything: recovery material, other people's
messages, tokens on screen, sab. standing rule: that material does not
leave the room. an auto-uploader to public-by-url storage is in direct
tension with it, so the design defaults safest-that-still-works:

- **privacy classes per row**: `private` (index local only: ocr/description
  on lenovo, no upload, no url), `url` (uploaded, public-by-url), `shared`
  (oz explicitly pasted/posted it). default class is open decision 1.
- **auto vs confirm**: oz said "triggers on all my screenshots". three
  shapes: (i) fully auto upload+index; (ii) auto index locally, upload on
  oz confirm (deck toast/palette queue, one keystroke); (iii) auto upload
  but url withheld/private-class until oz flips it — requires up service
  auth-gated get for private class, which doesn't exist today.
  recommendation: (ii) as default with per-app auto-approve list oz builds
  over time (deck/terminal/browser-yes, messenger/mail-no), because (i)
  publishes first and regrets later, and a screenshot of the wrong window
  is public-by-url the second it lands. but this is oz's call — he said
  "all", and friction is the enemy of the tool existing at all.
- **per-app denylist** (process name + window-title patterns): denylisted
  captures are skipped entirely or forced private-class. seed suggestions:
  password managers, banking, messenger/mail clients — oz edits.
- **pause toggle**: deck tray/palette, timed pause (15m/1h) + indefinite,
  visible state. private mode = capture nothing, queue nothing.
- **clipboard source** separate toggle, default off until oz opts in;
  clipboard sees copied images from anywhere, not just screenshots.
- **what leaves the lenovo**, explicit: image -> box (up) if class=url;
  image -> cloud vision only if oz picks cloud/escalates; ocr/description/
  embedding -> box index. nothing else, no telemetry.
- **up url guessability**: flag for oz — ids today are short-ish random;
  fine for chat-shared images, weaker for an archive of everything. options:
  longer ids for indexer uploads, or auth-gated get with signed urls for
  private class. spec recommends longer ids minimum, signed-url private
  class if shape (iii) chosen.
- delete must actually delete: file, sidecar, index row, embedding. and a
  "purge everything from app X / before date Y" bulk operation, because
  regret arrives in batches.

## 8. backfill

existing Pictures\Screenshots (+ captures) scanned once, same pipeline,
class=private by default regardless of live default (old pile, unknown
contents), oz promotes in bulk from web ui after eyeballing. rate-limited
so backfill doesn't starve live captures or hammer vision. count/size
report before starting; oz confirms scope.

## 9. slices (if/when oz says build)

1. deck module: folder watcher + dedupe + queue + upload + url clipboard
   toast. no index. proves trigger+upload, smallest useful thing.
2. ocr local + sqlite index on box + fts search in deck palette.
3. vision description (local model pull) + embedding + semantic rank.
4. web ui + mcp search tool + privacy class management + backfill.
5. clipboard source (only on explicit oz opt-in after 1-4 soak).

each slice: tests (dedupe, debounce, queue resume, denylist, class gating —
the privacy gates get red-first tests, they're the load-bearing part),
deck edge build auto-trigger per standing rule, up service changes via
driver manifest.

## 10. open decisions for oz

1. **auto vs confirm**: fully auto upload, or auto-index + confirm-to-upload
   (recommended), or upload-private-until-flipped (needs up auth work)?
2. **clipboard source**: on, off, or later? (recommend later, slice 5.)
3. **vision**: local-only (pull moondream/qwen2.5-vl class), cloud gemini,
   or hybrid local-default + escalate (recommended)?
4. **storage**: webp transcode (recommended, box disk) vs png originals?
5. **public-by-url ok** for auto-uploaded screenshots, with longer ids?
   or is auth-gated get a prerequisite?
6. backfill old screenshots folder, and roughly how far back?
