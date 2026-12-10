# media downloader — design

status: design-only, dec 9, 2026. no code written, nothing deployed.
this doc is the plan for extracting la.playa's downloader into its own standalone project.

## tl;dr

- the thing being extracted is the **service** (`tunes-add`): search, enqueue, queue, library, status, the youtube / soundcloud / suno downloaders, tagging, lyrics, rate limits, and the passcode gate. it becomes its own repo, headless.
- **decided (oz, dec 9, 2026; corrected dec 9, 2026): the downloader is the engine *and* the shape of its interface.** the /add screen — the omni-box, the search results, the queue display, the multi-select — belongs to the downloader project, not to la.playa. la.playa's /add just *is* that interface, or an embedded version of it. the omni-box is tied to the engine it drives, so they move together. the new project is therefore service + its interface, not a headless service.
- la.playa keeps consuming the service exactly the way it does today: `/add` talks to it over the api, and `build.py` pulls `/api/library.json` at build time. the only thing that changes on la.playa's side is which service url those two point at.
- spotify is a later addition, and it is a metadata-match download (spotify metadata, audio from youtube), not a download of spotify's files — there is no way to download spotify's files.
- the residential use case gets simpler under this shape: the program runs the service and its interface together on their intranet (decided dec 9, 2026) — the client question in §3.2 is mostly answered by the interface moving with the engine. §3.2's three options need re-reading under the new boundary (option 2, the standalone /add page, is now the shape, not one option among three).

## decided points

- **extraction boundary (corrected dec 9, 2026):** the service *and* its interface move out. the new project is the download/tag service plus the /add interface (the omni-box client: `assets/add.js` + the /add page). la.playa's /add is that interface, or an embedded version of it — it is not a separate player-owned client.
- **la.playa's role:** player + embed. `/add` in la.playa serves/embeds the downloader's interface and talks to the service over the api. the library rebuild keeps reading `/api/library.json`.
- **name:** decided (oz, dec 9, 2026): **retention-pond** — because that's where you capture a stream. the repo is `ozmos343/retention-pond`. "tunes-add" remains the service's internal name, not the project name.
- **spotify:** wanted, not yet scoped — §4 is the honest technical picture and a recommendation.

## 1. inventory — what the downloader is today

everything below was read from the actual code on dec 9, 2026. nothing here is invented.

### 1.1 the service (`tunes-add`)

- one file, `tunes-add/app.py`, 1,274 lines, version 1.1.2 on disk (1.1.1 live). python 3, stdlib only for the http layer (`ThreadingHTTPServer` on `0.0.0.0:8471`), three worker threads (`MAX_WORKERS = 3`).
- state is two json files in the service dir: `queue.json` (jobs) and `library.json` (completed downloads). there is no database, no migrations, no delete endpoint.
- runs on ec2 `54.204.96.124` as systemd unit `tunes-add.service` (`user=ubuntu`, `workingdirectory=/home/ubuntu/tunes-add`, `execstart=<venv>/bin/python app.py`, restart on failure). caddy reverse-proxies `add.casuconsulto.click` to `127.0.0.1:8471`.
- the repo copy lives at `~/workspace/vercel-apps/player/tunes-add/app.py`. the live service and the repo copy have drifted before (the fix pass on dec 9 had to re-sync them) — the extraction should end that by making the new repo the single home.

### 1.2 the api (this is the boundary — see §2)

| method + path | auth | what it does |
|---|---|---|
| `GET /api/status` | public | version, `max_workers`, disk totals/free/used + music-audio bytes, queue counts by status |
| `GET /api/library.json` | public | completed downloads, oldest first — the list la.playa builds from |
| `GET /api/login` | public | returns a message; the real login is the post below |
| `POST /api/login` | passcode in body | sha-256 compare; sets the session cookie on success |
| `GET /api/search?q=…&source=youtube\|soundcloud\|suno&offset=…&limit=…` | passcode session | search results, paged (10/page; offset cap 190). suno returns 501 — suno search is auth-gated, url paste is the supported route |
| `GET /api/queue` | passcode session | all jobs, newest first, with status + errors |
| `POST /api/enqueue` | passcode session | one job (`{source, id, title, url}`) or a playlist/set/album expansion (`{playlist_url}`); dedup by origin id; returns `{queued, skipped}` or `{status: "queued"\|"already"}` |
| `POST /api/retry` | passcode session | re-queues a failed job by `job_id` (only failed jobs; never exercised live) |

job lifecycle: `queued → downloading → tagging → done | failed`. the worker sleeps 2s when the queue is empty, 5s cooldown after each job.

a library entry: `id` (`yt:<video-id>` / `sc:<track-id>` / `suno:<clip-id>`), `title`, `artist`, `album`, `duration` (seconds), `audio_url`, `cover_url` (or null), `added_at`, `origin_url`, `source`, `lyrics` (plain text or `""`), `synced_lyrics` (lrc text or `""`).

### 1.3 the downloaders

- **youtube:** `yt-dlp` (venv binary, version 2026.12.6) with oz's cookies (`cookies.txt`, mode 600 — his signed-in youtube session, exported from laptop chrome) plus the local ejs solver (`yt-dlp-ejs` 0.9.0) and the node runtime (v22.24.0). cookies beat the "sign in to confirm you're not a bot" wall; the ejs solver beats the n-signature challenge. `--cookies` + `--js-runtimes node` are applied to every yt-dlp invocation. downloads best audio, then ffmpeg to mp3 192k.
- **soundcloud:** same yt-dlp path. sets go through the playlist flat-extract path, with a trailing-slash normalisation (a set url without the slash resolves to 0 tracks) and one slash-appended retry.
- **suno:** the no-credit route, ported from `~/workspace/suno/bulk-download.mjs`. per clip: fetch the encrypted `.m4a` from `d2lwuy8qc234o3.cloudfront.net/1/clip/<id>.m4a`, post to `studio-api-prod.suno.com/api/mango/rights` for keys, unwrap with sha-256(`glt`) + aes-256-gcm (aad = clip id), aes-128-ctr decrypt, ffmpeg to mp3 192k with cover art when fetchable. no browser, no login, no suno credits. proven on oz's library and on a foreign public track. suno metadata (artist, title, album, date, genre, cover, origin url, lyrics) comes from the public clip api — the service writes the real artist, not a placeholder. dedup by clip id against the service library, the active queue, and the seed suno dirs (678 seed ids scanned).
- **url handling:** the pasted url's host is the authority on source — a suno/soundcloud/youtube url is never processed as whatever the ui dropdown happened to hold. supported inputs: bare suno clip id, `suno.com/song/<id>`, `suno.com/playlist/<id>`, `suno.com/album/<id>`, youtube video/playlist, soundcloud track/set.

### 1.4 tagging, lyrics, rate limits

- **tagging pipeline, in order:** native metadata first → acoustid fingerprint correction (fpcalc + acoustid key, score ≥ 0.7, with an artist guard that rejects a match on a cover by another artist) → musicbrainz text-search fallback (quoted phrases, artist guard, title guard at a 0.55 sequence ratio, score ≥ 75, one retry on http 503). never guesses: if nothing matches, native tags stand. the musicbrainz guards exist because of a real dec 9 incident — an unquoted query matched "one way home (smote remix)" for a track that was actually "bluebird".
- **id3** via mutagen: title/artist/album/date/genre in easyid3, origin url in a comm frame, lyrics in uslt. cover art saved as a `.jpg` next to the mp3.
- **lyrics:** suno lyrics come from suno metadata. youtube/soundcloud go through lrclib (plain + synced lrc, ≥ 1s pacing, tries the given artist/title then the `track - artist` swap). youtube auto-captions are a best-effort fallback. nothing is invented when no lyrics exist.
- **rate limiting:** 3 workers, 5s cooldown per worker after each job, per-host pacing (suno randomised 2–5s, lrclib ≥ 1s, musicbrainz 1s), 429/retry-after exponential backoff in the http helper and the yt-dlp paths (3 attempts). the live 429/backoff path is implemented but unexercised.
- **filenames:** `artist - title [origin-id].mp3` (+ `.jpg` cover), mode 644, sanitised (no `/ \ : * ? " < > |` or control chars, max 150 chars). sorted into `youtube/`, `soundcloud/`, `suno-added/` under `/home/ubuntu/music-audio`, served by caddy's file server at `audio.casuconsulto.click`.

### 1.5 auth

- one shared passcode per instance. the passcode itself is never stored; `.env` (mode 600) holds `passcode_sha256`, plus `session_secret` and `acoustid_key`. login posts the passcode, the service compares sha-256 digests, and on success sets a cookie: `tunes-add-session = hmac(session_secret, "tunes-add-session")`, httponly, secure, samesite=lax, 30-day max-age. there are no per-user accounts, no roles, no per-user state.
- cors is a hardcoded allowlist in `app.py`: `tunes.casuconsulto.click`, `audio.casuconsulto.click`, `player-phi-ochre.vercel.app`, `player-*.vercel.app`. the extracted service must make this configurable (see §2.3) — a residential instance's client origin is not in that list today.
- the service binds `0.0.0.0:8471` and relies on caddy + the passcode. binding `127.0.0.1` and proxying is the tighter posture and costs nothing — do it in the extraction.

### 1.6 the /add ui (the downloader's interface — moves with the engine)

correction (oz, dec 9, 2026): this ui belongs to the downloader project. it moves with the engine, and la.playa's /add is that interface, or an embedded version of it — it is not a player-owned thin client.

- the omni-box, already built in the player repo (`build.py` emits the page shell, `assets/add.js`, 637 lines, holds all the logic). one input + one go button. a pasted url (or a bare suno clip id) is queued as a download — the service sorts out the source from the host. plain text searches youtube **and** soundcloud in parallel and shows the two result lists separately, paged 10 at a time with a load-more button per section. suno is link-only (the 501 + a visible hint). multi-select mode picks several results across both sections and queues them all at once — queue-only, deliberately not playlist creation. the download queue shows live with retry buttons for failed jobs; a disk meter polls `/api/status` every 30s; the passcode gate prompts once and stays logged in on the device.
- the "recently added" list live-fetches the service's public `/api/library.json` (newest 50), so a download shows up right away instead of waiting for the next rebuild; rows play inline through the player's row registry.
- the service url is baked into the page at build time as a `data-service` attribute, from the same env var `build.py` uses to fetch the added list (`add_service_url`, default `https://add.casuconsulto.click`). the ui takes the url as config and nothing else — that is what makes it portable (see §3.2).
- dependencies of the /add page on the rest of la.playa: the shared header/drawer/now-playing bar/full-screen player/queue sheet (`player_chrome()`), the shared `style.css`, `index-player.js` for inline playback of recently-added rows, and the spa init/destroy hooks (2s queue poll, 30s disk poll). the search/queue/download logic itself depends on none of that.

### 1.7 what stays in la.playa (does not move)

- the player itself: the static site, the 1,232-track library build, the seed library (626 soundcloud + 606 published suno from oz's own collections), playlists, recaps, play counting (30 seconds of actual play), the suno match / share-to-remix, the single-page shell, media session.
- `build.py`'s `load_added()`: it fetches `{add_service_url}/api/library.json` at build time, caches it to `added.json`, asserts the entry shape, maps entries to tracks (`yt-` / `sc-` / `suno-` slugs), and dedups against the seed ids. it stays — only the url it points at changes.
- the rebuild cron `tunes-add-rebuild` (every 15 min, hash-gated on `library.json`): rebuilds and redeploys the player only when the completed-download list changes.

### 1.8 dependencies (what an install actually needs)

from the live venv + system tools, dec 9, 2026. there is **no requirements.txt today** — the venv is the only record. writing one is step one of the extraction.

| need | what runs today | notes |
|---|---|---|
| python | 3.12.3 | stdlib http server; no web framework |
| yt-dlp | 2026.12.6 | venv binary; needs frequent updates — youtube changes break old versions |
| yt-dlp-ejs | 0.9.0 | local n-signature solver; node runtime required |
| node | v22.24.0 | the js runtime yt-dlp-ejs shells out to |
| ffmpeg | 6.1.1 | mp3 transcode + cover conversion |
| fpcalc | (system) | acoustid fingerprinting |
| mutagen | 1.48.1 | id3 tagging |
| pycryptodome | 4.7.0 | the suno decrypt (aes-gcm + aes-ctr) |
| requests | 2.34.2 | present in the venv (the app itself uses urllib) |
| youtube cookies | `cookies.txt`, mode 600 | oz's signed-in session; expires, must be re-exported from laptop chrome — a phone cannot export cookies |
| acoustid key | `.env` | free registration, email-based; optional — tagging falls back to musicbrainz without it |
| disk | — | mp3 192k runs ~4–8 mb per track; 1,000 tracks ≈ 5 gb. the box showed 13.6 gb free during the dec 9 check |

## 2. extraction shape — the service becomes the project

### 2.1 the boundary

the new repo contains the service, everything it needs to run, **and its interface**. la.playa keeps the player and embeds the interface.

**moves to the new repo:**
- `app.py` (the whole service, verbatim to start — see §5 step 1)
- `requirements.txt` (new — generated from the live venv; there is none today)
- `Dockerfile` + `docker-compose.yml` (new — §3.1)
- `tunes-add.service` (the systemd unit, as the bare-metal path)
- a caddy snippet (the reverse-proxy block for the service host + the file-server block for the audio dir)
- `.env.example` (placeholder values only — never real secrets)
- the /add interface: `assets/add.js` + the /add page shell in `build.py` (the omni-box client) — it moves with the engine, because the interface is tied to what it drives. la.playa's /add becomes an embed of this (mechanism tbd — iframe, shared build, or the page itself served from the downloader's repo; see §3.2).
- `README.md` (install + operate, written for a non-developer operator — §3.3)
- `cookies.txt` is **not** in the repo. it is per-instance operator config, created at install time (see §3.1). same for `.env`.

**stays in la.playa:**
- the /add *route*, which embeds or serves the downloader's interface (mechanism tbd — see above)
- `build.py`'s `load_added()` + `added.json` cache
- the rebuild cron `tunes-add-rebuild.sh`
- everything else in the player repo

the one file that needs care is `app.py` itself: it currently hardcodes la.playa-specific things — the cors allowlist (§1.5), `audio_host = https://audio.casuconsulto.click`, the audio root `/home/ubuntu/music-audio`, and the seed dirs (used only for suno dedup against oz's seed library). the extraction turns each of those into config (env vars with the current values as defaults), so the service runs identically for oz and differently for anyone else. the seed-dir dedup becomes optional: an instance with no seed library just doesn't set `seed_dirs`, and suno dedup falls back to the service library + active queue.

### 2.2 the api contract (frozen — this is the promise)

the api in §1.2 **is** the contract. it does not change in the extraction. write it down in the new repo's readme as the versioned contract (call the extracted service v1.0.0, with a changelog note that it descends from tunes-add 1.1.2), and keep it stable while the move happens. anything new (spotify, export, delete — §3.4, §4) is additive: new endpoints or new fields, never a breaking change to an existing one. la.playa's client and build depend on exactly these shapes:

- `GET /api/library.json` → list of entries with `id, title, artist, album, duration, audio_url, cover_url, added_at, origin_url, source, lyrics, synced_lyrics`. `build.py` asserts `id, title, artist, duration, audio_url, source` are present and `source ∈ (youtube, soundcloud, suno)`. a new source (spotify) extends that set — `build.py` needs the one-line update when spotify lands, and the slug prefix map needs a `spotify → sp-` entry.
- `POST /api/enqueue` → `{queued, skipped}` for playlists, `{status: "queued"|"already", queued, skipped}` for singles. the client shows the service's error strings verbatim, so error text is part of the contract in practice — keep them human-readable.
- `GET /api/search` → list of `{id, title, uploader, duration, thumbnail, url}`. paged via `offset`/`limit`. the 501 for suno search is contractual too (the client shows the paste-a-url hint because of it).
- `GET /api/queue` → jobs with `job_id, source, origin_id, title, origin_url, album, status, error, added_at, finished_at, tag_source`.
- `GET /api/status` → `{version, max_workers, disk: {total_bytes, free_bytes, used_bytes, music_audio_bytes}, queue: {queued, downloading, done, failed}}`.

one contract wrinkle to fix during extraction: the service currently answers search errors as `{error: ...}` with a 200-or-other status, and the client has to inspect the body. that's fine, keep it — but document it, because a new client author will trip on it otherwise.

### 2.3 auth between la.playa and the service, and between the service and anyone else

- **oz's instance:** nothing changes. la.playa's `/add` is built with `add_service_url = https://add.casuconsulto.click`, the passcode stays the same, the session cookie stays the same. the service keeps running on the same ec2 box, same unit, same caddy block.
- **another instance:** the operator sets their own passcode at install (a setup step that hashes it into `.env` — the repo must never contain a real hash), their own `session_secret`, and their own cors allowlist (env var, comma-separated origins — replacing the hardcoded list). the client they use is la.playa's /add built with *their* service url (see §3.2 for how that works in practice), or any client they build against the documented api.
- **what the passcode model does and doesn't do:** it keeps strangers from queueing downloads on your box. it does not give per-user accounts, it does not hide the library (see §3.5), and anyone holding the passcode can make the box download arbitrary urls and write files. that is the right weight for a single-operator tool run by a program's staff — it is not a multi-user service, and the doc should say so plainly rather than letting someone assume otherwise.
- **the session cookie is per-origin.** la.playa's /add on `tunes.casuconsulto.click` and a residential client's /add on another origin hold separate logins. that is expected; each client logs in once per device and the cookie lasts 30 days.

## 3. packaging for the residential use case

the motivation, in oz's words: in residential they handed out mp3 players and put music on them, but had to use all these different services to download it. he wants to give them one tool that does all of it.

### 3.1 who runs it and how

the program's staff run their own instance. that is the model: one instance per program (or per house), operated by staff, not by residents. the residents never see the tool — they get the finished mp3 players.

**install story — recommend docker first, systemd second.** ship both; docker is the primary path because it is the only one that is one command to reproduce.

- **docker (recommended):** one image — python 3.12, ffmpeg, node, fpcalc, the venv deps — plus a compose file with three volumes: media (`audio_root`), state (queue/library json + tmp), and config (`.env`, `cookies.txt`). `docker compose up -d` and the service is listening; caddy (or the compose file's own reverse proxy) terminates tls. the image must include node, because the youtube ejs solver shells out to it — a python-only image silently breaks youtube.
- **bare metal (documented, proven):** exactly what runs today — venv + pip install from `requirements.txt`, apt ffmpeg/node/fpcalc, the systemd unit, the caddy block. this is the fallback for a host where docker isn't available, and it is already proven on the ec2 box.
- **decided (oz, dec 9, 2026): the residential shape is an intranet service.** the program runs it on their own local network — a mini-pc or old laptop in the office, reachable at a local address on the lan. no public domain, no tls needed on the lan (caddy's automatic tls is for public deploys), no vps bill, nothing exposed to the internet. staff open the client from the office network. this is the primary deployment for the give-back. the vps / public shape above stays as the option for anyone who wants it reachable from outside. the intranet shape also softens the privacy note (§3.5): on a lan the audience is the office, not the internet — though the library is still public-by-url to anyone on that network, so the choice in §3.5 still stands, it just matters less.

**what the host needs:** a machine that is on when downloading (a cheap vps, an old laptop, a mini-pc in the office — not a phone), ~5 gb of disk per 1,000 tracks plus headroom, and a domain or ip with tls. caddy handles the tls automatically; the compose setup should include it rather than leaving the operator to figure out certificates.

**config surface (the whole of it):** `.env` with `passcode_sha256`, `session_secret`, `acoustid_key` (optional), `audio_root`, `cors_origins`, `seed_dirs` (optional, usually unset); `cookies.txt` (the operator's own youtube export); port. a setup script that generates the passcode hash + session secret from a typed passcode is worth the 30 lines — it is the difference between "edit these three secrets into a file" and "run this and paste the result".

### 3.2 the client question — mostly answered by the interface moving with the engine

correction (oz, dec 9, 2026): the downloader ships its interface with it, so a residential instance gets service + interface together. option 2 below is now the shape; options 1 and 3 are the earlier headless framing, kept here for the record.

because the new project has no ui of its own, a residential instance needs a client, and the client is la.playa's /add. there are three ways that works; they are not equal.

1. **they run their own la.playa instance, pointed at their service.** build the player with `add_service_url=https://their-service` and they get /add plus, as a bonus, a whole music player for the downloaded library. cost: they also get the entire player build — the seed library, the kv play stats, the vercel deploy — most of which they don't need. heaviest option, but it is the only one that works with zero new code.
2. **they run just the /add page, pointed at their service.** the page is separable: the shell (`build.py`'s `add_html`) + `assets/add.js` + the styles the page uses. it can be built as a single static page and served from any static host (or from the service host's caddy). cost: a small extraction job — the page currently leans on the player's shared header, stylesheet, and player chrome for inline playback of recently-added tracks. a standalone build would carry a minimal header and lose inline playback (rows would link to the mp3s instead), which for the residential use case is fine — staff don't need to audition tracks in a player, they need to queue them. this is the recommended option.
3. **they use oz's /add on tunes.casuconsulto.click, pointed at their service.** this does not work as the code stands: the service url is baked in at build time, one build = one service. making it work would need a service-url setting in the ui (a `?service=` param or a settings field, stored in localstorage) — a real but small feature, and it would let one /add drive many services. it also means oz's player is the front door to someone else's box, which couples their operation to his deploy. not recommended as the primary path; worth building only if option 2 turns out to be more work than it looks.

whichever option is picked, the cors allowlist on their service must include the client's origin — that is why §2.3 makes it env-configurable. and the client needs no code changes for the passcode: it posts to the service's `/api/login` and holds that service's cookie.

### 3.3 what a non-technical operator actually does

the ui is the easy part. the operator's job, in order:

1. open the client, log in once with the passcode (stays logged in on that device for 30 days).
2. type an artist/song, or paste a youtube / soundcloud / suno / (later) spotify link. tap queue. repeat — multi-select queues several at once.
3. watch the queue; failed jobs show an error and a retry button.
4. when the downloads are done, the files are in the media folder as tagged mp3s with cover art: `artist - title [id].mp3`. copy them onto the mp3 players (usb / drag-and-drop).

**what the operator has to keep alive (the honest part):** the host has to be on; the disk has to have room (the client shows free disk on the page — that meter matters more for them than for oz); the youtube cookies expire every few months and must be re-exported from a desktop chrome (a phone cannot export cookies) — when youtube downloads start failing, stale cookies are the first thing to check; `yt-dlp` needs updating when youtube changes (a `pip install -U yt-dlp` + restart, or a fresh image pull); the service needs a restart after config changes. none of this is hard, but it is *someone's* job, and the readme should say so in a short "operator's checklist" rather than pretending the tool runs itself.

**two small additions the residential workflow needs (not built yet):**
- **bulk export.** today the only way to get files off the box is one mp3 at a time through caddy's file server (each track's `audio_url` is a direct link). staff filling a dozen mp3 players need a "download everything as a .zip" — a server-side zip endpoint (`GET /api/export`, streaming a zip of the library, or per-source zips) plus a button in the client. this is the single most valuable addition for the residential use case and it is small.
- **delete.** there is no delete endpoint and no delete button in the ui today; cleanup is manual (stop the service, edit the json, delete the media, restart). staff will queue a wrong track. a `POST /api/delete` (removes the library entry + the mp3/jpg) plus a button is a small, obvious addition.

**two more things worth adding for operators who aren't oz:**
- **cookie health on the status page.** a check the operator can run from the ui ("test youtube") that does one cheap yt-dlp fetch and reports whether the cookies are still valid — so "youtube downloads are failing" gets a yes/no answer instead of a guess.
- **clean names for mp3 players.** the `[origin-id]` suffix in filenames is load-bearing for the service (it is how dedup and cleanup find files), but cheap mp3 players sort by filename and the suffix is noise. the export zip should offer clean names (`artist - title.mp3`) — a display concern only, the files on disk keep their ids.

### 3.4 what the residential instance does not get (and doesn't need)

- the seed library (oz's 626 soundcloud + 606 suno tracks) is la.playa's, not the downloader's. a residential instance starts empty and grows only by what staff queue. the suno seed-dedup has nothing to dedup against there, which is why it becomes optional config (§2.1).
- no playlists, no recaps, no play counting — those are player features, not downloader features. the downloader's library is a folder of tagged mp3s; the player is a separate concern.
- no la.playa account, no drive, no suno library. the only credentials a residential instance needs are its own passcode, its own youtube cookies, and (optionally) its own acoustid key.

### 3.5 the privacy note (say it plainly)

today, `/api/library.json` is public by design (la.playa's build needs it without a login), and the mp3s are served by caddy's file server with no auth. anyone who knows the service's url can list the library and fetch any track. for oz's instance that is acceptable — the library is his own published music. for a residential instance it means the downloaded music is effectively public to anyone who can reach the url. if the program wants the downloads private, the fix is to serve the audio through the service behind the session cookie (or caddy basic auth) instead of the open file server — a real change, not a default. the doc should make the operator choose, not discover it.

## 4. spotify — future extension, not v1 (oz, dec 9, 2026)

**scope decision: spotify is a stretch goal. it is out of the initial extraction.** v1 is the service as it exists today (youtube / soundcloud / suno) in its own repo, with la.playa still the client. this section exists so the extension point is designed in, not bolted on later — but nothing in it is built in v1.

### 4.1 the honest picture

spotify offers no download api. spotify premium's offline files are a drm-encrypted cache, not files you can copy. so "downloading from spotify" always means one of two things, and the doc should not pretend otherwise:

- **route 1 — metadata-match (spotdl-style).** spotify's api supplies the metadata (title, artist, album, art, lyrics where available, isrc, duration); the audio is found and downloaded from youtube / youtube music via the existing yt-dlp path, then tagged with the *spotify* metadata. this is what spotdl (spotdl/spotify-downloader, actively maintained, v4.6.0 in 2026) does. it works without premium. quality is the audio source's quality: ~128 kbps from youtube music free, up to 256 kbps with youtube music premium. it is a match, not the original — the wrong version, a live cut, or a cover can come back instead of the track.
- **route 2 — stream capture.** the streamed audio itself is recorded — either by a client-protocol tool (zotify, built on librespot, which speaks spotify's own client protocol and pulls the actual stream at up to 320 kbps ogg vorbis), or by plain audio capture (recording what plays, in real time). oz's point stands: if you can stream the audio you can generally get it. but the costs are real: zotify needs a spotify premium account per instance, uses unofficial client credentials that break when spotify rotates them, and is squarely against spotify's terms; plain capture is real-time (a 4-minute song takes 4 minutes to capture) and manual. neither is something to build a give-back tool on without going in with eyes open.

neither route is "downloading spotify's files". both are workarounds with different trade-offs, and the doc marks both as later.

### 4.2 how it would fit (when it lands)

- **new source, same shape.** `spotify` joins `youtube | soundcloud | suno` as a fourth source in `/api/search` and `/api/enqueue`. search = spotify api search (paged, like the others). enqueue = a spotify track/album/playlist url, expanded to tracks via the spotify api — the same expansion pattern the suno playlist path already uses.
- **recommended route: metadata-match first.** it reuses everything the service already has: the queue and workers, the yt-dlp download path (with the cookies + ejs solver already in place), the tagging pipeline (spotify metadata becomes the "native" tags), and the lyrics path (lrclib already covers it). the new code is thin: a spotify api client (client-credentials flow, ~100 lines with raw requests or spotipy) for search + playlist expansion, and a match step that picks the youtube candidate. spotdl stays a reference implementation, not a dependency — shelling out to the spotdl cli per job would double the tagging work and bring a second yt-dlp invocation with its own quirks.
- **what it needs:** a spotify developer app (client id + secret, client-credentials flow). note the 2026 restrictions: spotify has tightened developer-mode access — new apps now effectively need a premium account behind them and face limits on how many users can share one client id. the operator creates their own app; the credentials live in `.env` next to the acoustid key. no user login, no premium needed for the metadata-match route.
- **match risk, and the mitigation.** the failure mode is a wrong song with right-looking tags. mitigations, in order: duration check (spotify's `duration_ms` vs the youtube candidate's duration, within a few seconds — the service already reads duration for the lrclib lookup, so the plumbing exists); prefer candidates whose uploader/title contain the artist; and surface the match in the queue (show the matched youtube title next to the spotify title) so a wrong match is visible before the file lands. a "review matches" step for spotify jobs is worth designing in — a wrong match in a residential library is worse than a missed one.
- **dedup gap to close when spotify lands.** today dedup is by origin id: a spotify download and a youtube download of the same song are different origin ids, so the service would happily download both. the bridge is the isrc: store it on the library entry when the metadata has one (spotify always does; musicbrainz often does) and dedup on isrc where present.
- **stream capture stays a no for v1 and probably forever for this project.** if match quality ever proves unacceptable, revisit — but the premium-account-per-instance requirement and the credential fragility make it a bad fit for a tool handed to a residential program. the doc records the option, it doesn't recommend it.

## 5. migration path — from today to the extracted project

order matters. each step leaves la.playa working.

1. **freeze the contract (§2.2) and write it down.** the api shapes are the promise; everything after this step is measured against them. no code change yet.
2. **new repo, verbatim copy.** `app.py` copied as-is, plus `requirements.txt` (generated from the live venv: yt-dlp, yt-dlp-ejs, mutagen, pycryptodome, requests), the systemd unit, the caddy snippet, `.env.example`, and a readme. no behaviour change. version it as the new project's 1.0.0, with a changelog note that it descends from tunes-add 1.1.2. verify: the copy runs the existing test downloads and the jsdom suite passes against it.
3. **config-ify the la.playa-isms in `app.py`.** cors allowlist → env var (comma-separated origins). `audio_host`, `audio_root`, `seed_dirs` → env vars with the current values as defaults. bind `127.0.0.1` instead of `0.0.0.0`. verify: oz's instance behaves identically (same urls, same queue, same library); the service still answers on `add.casuconsulto.click`.
4. **the /add client learns to point anywhere (small, in la.playa).** today the service url is baked at build time from `add_service_url` — that already works for a second instance (build with a different url). the only addition worth making now is documenting it: a residential deploy is "build the /add page (or the player) with `add_service_url=https://their-service`". the `?service=` / settings-field option (§3.2 option 3) is *not* built in this step — it is deferred until someone actually needs one /add to drive many services.
5. **the standalone /add page (option 2, §3.2).** extract the page shell + `add.js` into a single static page that can be served from any static host, with a minimal header and no inline-playback dependency. verify: it drives oz's service end to end (search, queue, retry, disk meter, recently-added) from a different origin — which also proves the env-configurable cors list works.
6. **cut la.playa over (a no-op, deliberately).** la.playa's `add_service_url` and the rebuild script's `service` var keep pointing at `https://add.casuconsulto.click`. the service doesn't move in this migration — only the repo does. the cutover is a config confirmation, not a deploy: point the vars at the new repo's deployment and verify `/add` still works and the rebuild cron still sees `library.json`. if the service ever moves hosts later, the state to carry is `queue.json` + `library.json` + `cookies.txt` + `.env` — copy those four and no job or download is lost; the mp3s themselves move with the audio dir (or stay put behind the same `audio.casuconsulto.click`).
7. **verify the whole loop, the way dec 9 did it.** service `/api/status` answers; one test download per source (youtube, soundcloud, suno) completes with tags + lyrics + cover; `/add` shows them in recently-added; the rebuild cron picks up the library change and the player redeploys; stats untouched (86 plays / 22,498 seconds is the dec 9 baseline — test listens get cleaned by exact-value lrem, same as always). then clean the test tracks out fully (service library + queue + media + generated pages), same as the dec 9 cleanups.
8. **then, and only then: the residential additions.** bulk export zip (§3.3), delete endpoint (§3.3), cookie-health check (§3.3), clean export filenames (§3.3). these are small and they are the difference between "a tool oz uses" and "a tool staff can operate" — but they come after the extraction is stable, not during it.
9. **spotify (§4) after that.** only when the extraction + residential additions are stable, and only the metadata-match route unless oz says otherwise.

### what can move first, what must move together

- the repo copy (step 2) can happen any time — it changes nothing live.
- the config-ification (step 3) and the standalone /add page (step 5) are independent of each other; either can land first.
- the la.playa cutover (step 6) must come after step 3, and it must be verified with the step-7 loop before anything else changes.
- nothing in steps 2–6 touches the seed library, the player build, or the rebuild cron's logic — only the service url vars.

## 6. open questions for oz

- **name:** decided (oz, dec 9, 2026): **retention-pond** — because that's where you capture a stream. the repo is `ozmos343/retention-pond`. "tunes-add" remains the service's internal name, not the project name.
2. **who hosts the residential instance?** decided (oz, dec 9, 2026): the program runs it themselves as an intranet service on their own network — a box in the office, reachable on the lan. no vps bill, nothing public. oz's own instance stays on the ec2 box.
3. **which client option (§3.2)?** recommended: option 2, the standalone /add page pointed at their service. option 1 (their own full la.playa) works with zero new code but drags the whole player along. option 3 (oz's /add driving many services) needs the service-url setting built first.
4. **file privacy (§3.5)?** is the library + mp3s being public-by-url acceptable for a residential instance, or should audio go behind the session cookie? the default today is public.
5. **spotify route (§4)?** when it lands: metadata-match (recommended) or stream capture? and is spotify search + download in scope at all, or just spotify *links* (paste a spotify url, get the tracks)?
6. **does the service stay on the current ec2 box?** it shares the box with the gigglebitch api and bidipoqo. oz's instance can stay put; a residential instance is a separate deploy either way.
7. **passcode model?** one shared passcode per instance is the current design. is that right for staff use, or does the program need something friendlier (e.g. a login link, or no passcode on a box that only staff can reach)?

## appendix

### a. file map (what lives where today)

| thing | where it lives now | where it goes |
|---|---|---|
| service | `~/workspace/vercel-apps/player/tunes-add/app.py` (repo copy); live at `/home/ubuntu/tunes-add/app.py` | new repo, root |
| queue / library state | `/home/ubuntu/tunes-add/queue.json`, `library.json` | stays with the service instance (per-instance state, never in the repo) |
| cookies | `/home/ubuntu/tunes-add/cookies.txt` (mode 600) | per-instance config, never in the repo |
| secrets | `/home/ubuntu/tunes-add/.env` (mode 600) | per-instance config; repo gets `.env.example` only |
| venv | `/home/ubuntu/tunes-add/venv/` | replaced by `requirements.txt` + docker image |
| systemd unit | `/etc/systemd/system/tunes-add.service` | new repo |
| caddy | `/etc/caddy/Caddyfile` (`add.` reverse proxy + `audio.` file server) | snippet in the new repo |
| /add client | `build.py` (page shell) + `assets/add.js` (logic) | stays in la.playa; standalone build (§5 step 5) is a second artifact from the same source |
| library consumer | `build.py` `load_added()` + `added.json` + `tunes-add-rebuild.sh` | stays in la.playa |
| suno route (origin) | `~/workspace/suno/bulk-download.mjs` | reference only — the service already carries the port |

### b. env vars (the full config surface, post-extraction)

| var | today | post-extraction |
|---|---|---|
| `passcode_sha256` | `.env` | unchanged — set by the setup script at install |
| `session_secret` | `.env` | unchanged — generated at install |
| `acoustid_key` | `.env` | unchanged — optional, operator registers their own |
| `audio_root` | hardcoded `/home/ubuntu/music-audio` | env var, default as today |
| `audio_host` | hardcoded `https://audio.casuconsulto.click` | env var, default as today |
| `cors_origins` | hardcoded list in `app.py` | env var, comma-separated |
| `seed_dirs` | hardcoded suno seed dirs | env var, optional, usually unset |
| `spotify_client_id` / `spotify_client_secret` | — | later, §4 only |
| `port` | hardcoded 8471 | env var, default 8471 |

### c. fragility worth knowing before handing this to anyone

- the suno no-credit route depends on suno not closing the `/mango/rights` endpoint or changing the encryption. it works today; it is not a contract with suno.
- youtube downloads depend on oz's (or the operator's) cookies and on `yt-dlp` being current. youtube changes break old versions — the venv's yt-dlp was days old on dec 9, which is the right posture, but it means the operator (or the image) has to keep updating.
- soundcloud and lrclib and musicbrainz are all third-party services with their own rate limits and outages; the service already handles 429s and retries, but a bad day upstream looks like "the tool is broken" to a non-technical operator. the status page + cookie-health check (§3.3) are the mitigation.
- none of this is a reason not to do it. it is a reason to ship the operator's checklist (§3.3) with the tool, and to keep the service small enough that one person can understand it — which is exactly what the extraction preserves: one file, stdlib http, json state.
