# hub contents proposal — 2026-11-22

proposal only. nothing built, nothing edited, nothing published.
sources: morning drive inventory (`~/workspace/goals/projects-hub/hidden_files/drive-inventory-2026-11-22.md`) + a read-only sweep of the corners it didn't cover in detail (`archive/` subfolders, the two `meta-2026-Nov-*` export folders, `untitled folder`, the glitch presets folder).
rule from oz: anything with actual files/deliverables must be **browsable** — a gallery, a reader, an explorer, a linked folder people can open — not just a descriptive entry. descriptive-only entries stay only where there's genuinely nothing to show.

## (a) what's already on the hub

live at https://projects-hub-ten-psi.vercel.app/, 13 entries, updated nov 22, 2026. 6 have real links, 7 are descriptive-only.

| entry | link | form |
|---|---|---|
| the orchestration system (featured) | none | descriptive only |
| lyrics and recordings database | https://lyrics-database-chi.vercel.app | live app |
| suno explorer | https://muse.ai/s/suno-explorer-go6xtlugu1xsa/tECsYxePIgvqaK3VUOpq5jLFCSVlksmHokEbfpbAuE8 | live app (all-tracks rebuild, 2,881 songs, in progress) |
| barback | https://rhymecrafter.vercel.app | live app |
| ipa playground | https://ipa-playground.vercel.app | live app |
| living wiki explorer | https://living-wiki-explorer.vercel.app | live app (19 branches, 2,099 entries, 936 readable, 32 art plates) |
| the yung innanet archive | https://github.com/kayos-archive/yung-innanet-archive/ | repo link (internet archive release planned) |
| half duplex | none | descriptive only |
| paradox engine | none | descriptive only |
| watch dogs 2 radio mod | none | descriptive only |
| the wrench mask | none | descriptive only |
| email without a phone | none | descriptive only |
| writing and essays | none | descriptive only |

gaps in what's already there: the writing and essays card has no reader behind it (the essays exist — see §b2). the living wiki explorer shows 32 art plates because plate 06 was missing — it isn't anymore (see §b1). the orchestration system card is the featured entry and still has nothing to open.

## (b) proposed additions — 11

each one is browsable or has a concrete browsable form. folder ids where known; `archive/` is `1eFSU577H16g14U962cKFwii8czJgiO6p`.

### 1. art plates gallery — 33 plates, complete set
- what: the numbered art plates, 01–33, each an image + a meta.md note.
- where: `RAG / The Living Wiki / creative / art / visual / plates` (living wiki folder `1Nou2p82H6VBOWMt-JWPDmm4hCkfiv4Rq`). 3 loose plate jpgs at plates/ level.
- **new find: plate 06 exists.** `archive/generated/06-hell-oh-crown` holds `image.jpg` + `meta.md` — the missing plate 06 lives in archive, not in plates/. with it the set is 33/33, and the living wiki explorer's "32 art plates" count is one short. `archive/generated/10-stacked-totem-gear` is an empty folder stub, not a second copy of plate 10.
- browsable form: image gallery — grid of plates, click for full image + meta text. needs: dedupe check on the doubled folder names (09–13 listed twice in the morning inventory), pull plate 06 in from archive/generated, export images + meta.md into a static gallery. this is the single most browsable thing in drive that isn't on the hub yet.

### 2. essays & compendiums reader
- what: 24 docs + 20 .md in `Essays & Compendiums` (living wiki branch), plus the compiled `topology_of_the_signal` master compendium epub.
- where: living wiki branch, folder `1Nou2p82H6VBOWMt-JWPDmm4hCkfiv4Rq`.
- browsable form: reader pages — one page per essay, list + search. needs: export docs/.md to html (same pipeline as the night packets, §b3). this gives the existing "writing and essays" hub card something to open.

### 3. night packets — 22 finished posts
- what: 22 finished night-packet essays (`.md` + a csv manifest) in the living wiki `Night Packets` branch. the `Night Packet — Topic Queue` (40 items) is backlog, not posts — not included.
- where: living wiki, folder `1Nou2p82H6VBOWMt-JWPDmm4hCkfiv4Rq`.
- browsable form: a posts/blog section — one page per packet, newest first. needs: .md → html export, same reader as §b2. the hub already wants to be a multimodal blog/log; these are the posts.

### 4. epub shelf — ~28 unique titles
- what: the epub library, scattered across drive. `archive/books/`: ~22 epubs (terran curriculum vols 1–2, hitchhikers field guide to knowledge vols I–III in several variants, terran compendium of insolent facts vol 1, the nocturnal engine ozmos night compendium, excursions in vogon verse vols 1–2, excursions in ozmosian poetics, vogon suno analysis, ozmos philology, panoramic dialectical commentary master edition, exegesis of the warthog, the externalized mind clinical field guide days 30_45, steganography compendium, ozmos log exhaustive critical monograph). `archive/books/epub/`: 9 more, mostly the OMCEU / ozmos municipal complex series (the_omceu_144_anomalous_dossiers, the ozmos municipal complex, omceu grand civic extended universe encyclopedia, ozmos grand civic epic, ozmos municipal complex epic, omceu encyclopedia extended, omceu encyclopedia, ozmos municipal complex, steganography compendium dup). plus 13 excursions in vogon verse vols in `creative/music` and the 2 hitchhikers guide to the DSM-5 vols in living wiki `projects/compiled`.
- where: `archive/books/` (+ `epub/` subfolder), living wiki `creative/music`, living wiki `projects/compiled`.
- browsable form: a downloadable epub shelf — cover/title list, click to download the epub. needs: dedupe pass (several titles exist in multiple builds/variants; steganography compendium appears twice), then a static file list. no reader build needed — browsers and epub apps open the files.
- flag: `the externalized mind clinical field guide days 30_45` reads clinical — see §c, don't shelf it without oz's call.

### 5. glitch presets pack — 69 presets + the engine
- what: the glitch engine and its preset library. the presets folder is `1wwqmjpfvtuVDzaye52F1zihPXngRg4be` (parent `1HEx7LMtystdnZO9jjwi-l3DXKMO2TVTr`), holding **69 `.glitch` files** — the morning inventory said 47, the actual count is 69, matching `all_69_presets.zip`. names like `halftone_autopsy`, `jpeg_last_rites`, `two_bit_apocalypse`, `the_choir_inverts_at_midnight`, `meat_fax`. alongside them: `glitch_engine.js`, `glitch_engine.py`, `glitch.py`, `presets.py`, `build_presets.py`, `presets_data.js`, `all_69_presets.zip`, and `dblue_Glitch_v1305.zip` (2010, a vintage glitch plugin). a second folder also named `presets` (`1vF4KA7I7x6xgdR1AN1n3mx-K6Yk1r8tm`) holds only `synths.py` — a stray, not the library.
- browsable form: a preset browser — list of 69 presets with names, click to download the `.glitch` file (or the whole zip), plus the engine code on view. needs: confirm the `.glitch` file format is self-explanatory or add a one-line readme per preset from `presets_data.js`; the zip is already the download. this is the most "oz" artifact in the sweep — his own glitch language as usable files.

### 6. ozmos videos shelf — 18 mp4s
- what: his own music videos in `archive/music/ytqueue`: OC#1–OC#9, `science & violence`, `parallax.drag`, `hi i'm oz`, `impartial`, `how to write song [feat. Gemini]`, and others — 18 mp4s.
- where: `archive/music/ytqueue`, under `archive/` (`1eFSU577H16g14U962cKFwii8czJgiO6p`).
- browsable form: video gallery — thumbnail grid, click to play. needs: check overlap with the ozmos youtube channel (160 videos) first — several of these may already be public there, in which case link the youtube versions instead of re-hosting 18 mp4s. if any are unreleased, hosting the mp4s is the only way to show them.

### 7. early recordings 2009 — 7 tracks
- what: the `Glitch` folder (`10Q0ttB4UyG5qhoBs4VBB2ADRv-IqBXz4`), 7 mp3s from november 2009: `it broke apart`, `soldjar`, `this is guitar string`, `i wait for you here`, `glitchin' out`, `ghawhat`, `anxiety`. plus `glitchy goats.mp3` (2009, two copies loose in drive).
- browsable form: a small audio player shelf — track list, click to play. needs: almost nothing — a static page with audio tags. earliest recordings in drive; a natural companion to the glitch presets.

### 8. the 👁️ shelf — 63 mp3s
- what: the 👁️ (eye) backup folder in `archive/music/`: ~63 mp3s, ytcracker remixes and kayos tracks (`käyos.mp3`, `waiting4pizza`, `baw`, `type0`, `mdma`, `tweek the tweaker`, `ytcracker robot city rmx`, `how it works out`, `call me noam chomsky`, and more).
- where: `archive/music/👁️`, under `archive/` (`1eFSU577H16g14U962cKFwii8czJgiO6p`).
- browsable form: audio shelf with a track list and player. needs: a dedupe pass first — `baw` appears 5 times, `waiting4pizza` 4 times, `all up in da club` and `type0` twice each — and an overlap check against the yung innanet archive (193 tracks) and the watch dogs 2 radio mod picks, since several of these are kayos/ytcracker tracks that may already live there. some titles reference drugs; that's the music's own titles, not health material about oz — but flag it in the build notes anyway.

### 9. SOP-PBJ-001: ultimate peanut butter and jelly assembly protocol
- what: a single drive-root doc, modified nov 22, 18:14 — a deadpan procedure doc for making a pb&j. the joke lands because it's written like a real SOP.
- where: drive root.
- browsable form: one reader page. needs: export the doc to html. cheapest addition on this list; the hub's "seriously silly" register in one document.

### 10. agent-projects explorer — make the featured card open something
- what: the orchestration system's 35 subfolders (`brain`, `hypr-harness`, `NEWPC`, `ipso-fable`, `assessment`, `queue`, `paradox-engine`, `skills`, `lib`, `innovator`, `ay-guy`, `agy-router`, `gemini`, `kronos`, `interop`, `signal-relay`, `queue-watcher`, `markus-web`, `moshe`, `udp`, `mobile-games`, `dawa`, `eval`, `q`, `logs`, `disk-service`, `eitri`, `charon`, `bin`, `agents`, `miscellanea`, `bounty`, `shared`) + 8 manifest .md files. the hub's featured card describes this system and links nowhere.
- where: living wiki `agent-projects`, folder `1Nou2p82H6VBOWMt-JWPDmm4hCkfiv4Rq`.
- browsable form: a per-agent file browser — one page per subsystem with its readme/manifest and file list, or a linked drive folder people can open. needs: a manifest-first export (each subfolder's index/readme + file tree); the queue folder's live items are working state, not showcase material — exclude the live queue. this is the only addition that turns the hub's headline project from a description into something to explore.

### 11. living wiki explorer extensions — small branches as nodes
- what: the small structured branches the explorer doesn't surface yet: `motifs` (13 .md), `notes` (9), `identity` (8), `hypotheses` (8 .md + `2plus1_audits/` 22 items), `technomancy` (5), `methods`, `templates` (4). plus `creative/audio` (near-empty, skip) and `tarot` (about + index only, skip).
- where: living wiki, folder `1Nou2p82H6VBOWMt-JWPDmm4hCkfiv4Rq`.
- browsable form: new nodes inside the existing living wiki explorer, not new hub entries. needs: explorer build update, no new content decisions — this material is already public through the explorer.

## (c) needs oz's decision

- **journal — candidate pool only, per-entry check.** 40 human entries (2026-10-26 → 2026-11-19) + 1 generative doc, in `journal/` (`1jvBrIlEDCmQj1YuK5SIu7pdGh6RoSYvg`), plus 80 handwritten page photos in `journal/human/images/`. most entries are recovery/health-adjacent by title alone (aa-*, chantix, iop, alumni, coping-skills, anxiety-bomb, bowling-folliculitis). the non-recovery-looking titles are the candidate pool: epistemic-integrity, intention, perspective, communication, musings-desires, consistency, pumpkin-patch, history-shows, nolo, empowerment, puer-aeternus, behaviors, hi. **nothing auto-includes** — titles don't prove content is safe, and the handwritten photos are the same entries. tradeoff: the journal is the most personal writing in drive; publishing even the safe-looking ones is a real disclosure call, and it's his to make entry by entry. the dialectical word-of-the-day corpus is recovery: exclude unless he says otherwise.
- **assessment / markus dossier.** 19 items in living wiki `assessment` — claims, evidence, alignment, session log, inventory, resume extraction, mirror-calibration proposal, characterography, markus system spec. it's a self-assessment built to test his own self-portrait. tradeoff: it's the most rigorous thing in the wiki and the most personal; public or not is entirely his call.
- **lyrics database hub link.** the link is already live on the hub, but oz clarified nov 22 it's mostly a private oz↔tacitus interaction tool, not a public showcase — he chose "keep it up for now." tradeoff: keep the link, or pull it and let the suno explorer be the public music face.
- **deviantart archive — 234 items.** `creative/music/deviantart-photoshopphreek` (folder `1bR7h5akh-oMGm9ZwM5rWDh32lhJepM5v`), da-001…da-232 posts. tradeoff: old DA posts, a real archive of early work — but it's 234 items of 2010s-era material that may not match what he wants the hub to show now.
- **malformedxmlelement.com — 5,141 files.** his old site backup, mostly 2010–2011 code. tradeoff: it's a code archive, not hub content as-is; the old-code-review chapters already cover it as a project. browsable form would be a code browser or the review chapters, not a hub gallery.
- **instagram glitch art — 105 #glitchart posts.** NOT in drive — `creative/art/visual/glitch/` holds only an index.md. tradeoff: the glitch art is core to his visual identity and the hub's whole aesthetic, but it's browsable only via instagram or a future import. importing 105 posts is a real job; linking out to instagram is free.
- **the externalized mind clinical field guide days 30_45** (epub, in `archive/books/`). reads clinical; don't put it on the epub shelf without his call.
- **suno backup emoji folders.** `archive/music/suno/` holds 4 subfolders (colloib, 🤫🫥🤫, 🎸🧠, 🤔) — backup mirrors, 🤔 alone is 471 mp3s. no new hub entry: the suno explorer already covers the library. listed here only so nobody re-proposes them.

## (d) never include

- forensics / matthew walton report and files; dia recovery kit; daily quit log; recovery unplugged award photo; any medical/financial/ID material.
- `archive/misc`: 1 adult video file. `archive/backups`: `secure messages.zip`, `assessment_backup_20261112.tar.gz`, `malformedxmlelement.tar.gz`, `my kits.zip` — backups, not browsable.
- `archive/photos`: 20 images, mostly recovery-adjacent journal art (aa-bouldin, cigarette-progress, dxm-art, anon-recovery-critique, higher-power-critique, process-group, reflection, creativity pages) + one graffiti photo — not a set for the hub.
- `archive/docs`: 13 stray wiki-ish docs (voice card — internal; cognitive architecture / epistemic stress-testing session summary + full transcript; dialectical synthesis: architecture of the local locus; the history of our tribe: hominini; 2+1 capture 2026-11-09 clinical analgesic triad; steganography compendium; ozmos-master-index-146-superseded; track-151-entry-thirteen-das-gift.md; "lol credz, credz lol (SPECIMEN).csv") — mostly duplicative of wiki branches, no separate hub entry.
- `archive/generated`: test files (test2–test5.md, scratch_test_1), empty `sigils`, 1 colab notebook (`untitled0.ipynb`), empty `10-stacked-totem-gear` stub — not content. (plate 06 in the same folder IS content — see §b1.)
- the two `meta-2026-Nov-*` export folders (`1VZV6OWBLaj-UjJ-3UJIsnd-JU-R2KsFa`, `1txhknsFtce_jaPdbrUyHE1XRAR3FKgTU`): only empty `facebook-ozmos343-2026-11-20-*` / `-11-17-*` folder shells. nothing browsable. confirmed empty.
- `untitled folder` (`1kvN-HfG5_B6eMyRv4RKOqYX1O0XA6-gt`): empty.
- drive-root `to trash/` (plates duplicates) and the redundant wiki-root `assessment/` folder: oz deletes these himself; not hub content.
- journal/dialectical word-of-the-day corpus: recovery, excluded (see §c).

## (e) suggested build order — browsable artifacts first

1. **art plates gallery** (§b1) — the obvious first gallery; pull plate 06 in, dedupe 09–13, export. completes the living wiki explorer's count to 33 too.
2. **night packets + essays reader** (§b2, §b3) — one reader pipeline, two content sets; gives the hub its blog/log and the writing card something to open.
3. **epub shelf** (§b4) — dedupe, then a static file list. no reader build.
4. **glitch presets pack** (§b5) — list + zip download; near-zero build.
5. **ozmos videos shelf** (§b6) — after the youtube overlap check; re-host only what's unreleased.
6. **early recordings + 👁️ shelf** (§b7, §b8) — two small audio pages; 👁️ after its dedupe + overlap check.
7. **SOP-PBJ-001** (§b9) — one page, whenever; good palate cleanser between bigger builds.
8. **agent-projects explorer** (§b10) — biggest build; manifest-first export, live queue excluded.
9. **living wiki explorer extensions** (§b11) — fold the small branches into the existing explorer.
10. **decision items** (§c) — only after oz answers; journal entries one at a time, never in bulk.

## notes for the build

- the hub is a static page (`~/workspace/ts-spaces/projects-hub/index.html`, artifact slug `projects-hub`); new browsable sections are either new static pages linked from hub cards or extensions of existing live apps (living wiki explorer, suno explorer). nothing here needs a database.
- counts to trust: 69 presets (not 47), 33 plates (with 06 recovered), ~28 unique epubs after dedupe, 18 ytqueue mp4s, 7 early mp3s, ~63 👁️ mp3s before dedupe.
- the suno explorer rebuild (all 2,881 tracks) is already in progress — don't duplicate it; the 👁️ and ytqueue shelves are the only music additions that aren't covered by it.
