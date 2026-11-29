# recomp-launcher: asset manifest, folder scan, easy setup, store detection

## spec for markus

- date: 2026-11-28
- written by: tacitus, for oz
- project: recomp-launcher — the decomp / static-recomp catalog and native launcher
- live site: https://recomp.casuconsulto.click (vercel project ozmos/recomp-launcher)
- source project in drive: agent-projects/NEWPC/recomp-launcher/
- this spec lives in: agent-projects/NEWPC/specs/recomp-asset-manifest-spec-for-markus.md
- status: spec only. do not push to production. tacitus handles vercel deploys and hub routing.

if any file named in this spec is missing from the drive folder where it should be, stop and ask oz. do not invent the missing file, do not guess its contents, and do not substitute a file from another project.

## 1. goal

give the recomp-launcher a real asset system, so it stops telling the user "you need the original game files" in free text and starts doing what the best existing launchers do:

1. a per-game asset manifest in catalog.json — filename, size, sha-1 / sha256, accepted versions — instead of a free-text instruction alone.
2. a fulton-style folder scan — one rom folder setting, recursive scan, hash-match against the manifest, auto-assign each match to its game, report unlocked / wrong-version / missing per game.
3. a recomplauncher-style easy setup — guided first run, validate the hash before downloading or installing anything, run the game's own extraction in the background with progress.
4. store detection where it applies — steam / gog paths for sonic data.rsdk, diablo's mpq, caesar iii, daggerfall. n64 / ps2 roms have no store to detect, so do not pretend otherwise.

the legal line, unchanged: the launcher never downloads, hosts, or links to roms, isos, or game data. dumping guides only. that line is what lets fulton and recomplauncher exist at all.

## 2. what is new since the last spec

the live catalog at recomp.casuconsulto.click currently holds 10 games, and every release-artifact sha256 in it is blank. oz asked for a database of all available decomp projects and what each one needs to populate an asset manifest. that database is now built and ships with this spec, in the same drive folder (agent-projects/NEWPC/specs/):

- decomp-asset-manifest-database.json — 130 kb, schema_version 1, generated 2026-11-29T00:36:53Z. 37 games included.
- decomp-asset-manifest-database.md — 738 lines, human-readable companion, generated from the same data as the json, so the hashes cannot drift between the two.
- build_database.py — the single source the json and md are built from. regenerate after corrections with this script, do not hand-edit the json and md separately.

expected counts, so you can check you have the right files: 37 games included, 24 excluded / deferred, 28 needing verification before adding. 71 asset files recorded, 23 with at least one hash, 48 with none, only 2 with a sha256. no hash was invented anywhere — null means not published / not verifiable, with the source checked noted in the database.

the 10 games already in the live catalog are all in the database, with their artifact filenames and sizes carried over from catalog.json (2026-11-28) where the new research did not supersede them.

## 3. the database, in brief

included (37): zelda64recomp, 2ship2harkinian, shipwright, banjo-kazooie-recompiled, banjo-tooie-recompiled (two projects, vidanox and tooierecomp — see §6.5), perfect-dark, star-fox-64-recompiled, starship, sm64-port-render96 (build-only), dkr-r, mariokart64recomp, donkey-kong-64-recompiled, conker-bfd-recompiled, sonic-mania-decomp, sonic-cd-decomp, sonic-1-2-decomp, sonic-3-air (labelled source-port, not a decomp), jak-project, sonic-unleashed-recompiled, trx, openpete, crash2recomp, crash-bandicoot-launcher, ctr-native, sonic-1-megadrive-recomp, sonic-2-megadrive-recomp, spaghetti-kart, daggerfall-unity, devilutionx, augustus, julius, openmw, openrct2, openttd, openra, openxcom.

excluded / deferred (24): re3 / revc (take-two dmca, repo blocked, http 451), kirby 64 (no releases yet), diddy kong racing sp00nznet (in progress, crashes), perfect dark static recomp (no repo verified), banjo-tooie scurvy-dog (no version verified), sonic 3 & knuckles mstan (stalled a year), s1-port (no finished release), crash bandicoot c1 (borderline alpha, include only as alpha), sonic p-06 / vcmi / fheroes2 / gemrb / scummvm (engine remakes, not decomp/recomp), devilution raw (superseded by devilutionx), brutal-oxce (fork, not a separate upstream), decomp-only projects and recompiler toolchains (n64recomp, psxrecomp, etc. — tooling, not games), recomplauncher and fulton themselves (launchers, not games), and decomps whose playable artifact is a console build, not a native pc port.

needing verification before adding (28): goldeneye pc port, dusklight (twilight princess), projectcane (sly cooper), totk recomps, demon's souls recomps, sonic riders recomp, redriver2, severed chains (legend of dragoon), twisted metal 1–4, ape escape / symphony of the night, marathon-recompiled (sonic 06), perfect dark zero, rayman 3 hd, wind waker hd / odyssey, ico, opence (halo), x-men 2 clone wars, crash 3 / spyro 2-3, ps2recomp showcase titles, god of war 1-2, timesplitters 2, shadow of rome, ghostship (harbourmasters sm64), chameleon twist / bomberman 64 / dr mario 64 / road rash 64 / beetle adventure racing, tomba / klonoa / vagrant story, savage wind (breath of the wild), xbox 360 recomps, crash wrath of cortex. full list with notes is in the database md under "needs verification before adding".

scope note: the pc set in the database is mostly engine reimplementations, not true decomps — only devilutionx is a real c-decomp there. the md flags that per project. oz's call whether to keep them in one catalog or split them into a separate bucket. do not decide that yourself.

## 4. asset manifest schema — add to catalog.json

add per-game `asset_manifest` beside the existing free-text `asset_instructions`. keep `asset_instructions` as the human sentence. do not remove any existing catalog.json field.

```json
{
  "id": "zelda64recomp",
  "asset_manifest": {
    "requires_user_assets": true,
    "asset_files": [
      {
        "filename_or_pattern": "Majora's Mask (USA) .z64",
        "size_bytes": 33554432,
        "sha1": "d6133ace5afaa0882cf214cf88daba39e266c078",
        "sha256": "efb1365b3ae362604514c0f9a1a2d11f5dc8688ba5be660a37debf5e3be43f2b",
        "md5": "2a0a8acb61538235bc1094d297fb6556",
        "crc32": "b428d8a7",
        "optional": false,
        "note": "US N64 release, any filename; other byte orders auto-converted"
      }
    ],
    "accepted_versions": ["US N64 1.0"],
    "extraction": "read-direct",
    "extraction_detail": "Read ROM directly at runtime — no separate extraction.",
    "generated_archive": null,
    "store_detection": {
      "detected": false,
      "paths": [],
      "note": "Console ROM, no store sells N64 ROMs."
    }
  }
}
```

field rules, from the database:

- `extraction`: one of `read-direct` | `build-o2r` | `build-otr` | `decompile-from-iso` | `copy-next-to-exe` | `point-at-folder` | `wizard` | `none` (no assets needed, e.g. openttd) | `build-time` (sm64 — assets baked at compile time).
- `generated_archive`: the file the port builds from the asset, or null — e.g. `mm.o2r`, `oot.o2r`, `oot-mq.o2r`, `sf64.o2r`.
- every hash field is nullable. null means "not published / not verified" — the launcher must treat a null hash as "cannot validate, prompt the user to verify by other means", never as "any file accepted".
- `store_detection.paths` are default install paths to check (steam / gog). empty when `detected` is false.
- release artifacts keep the existing catalog shape (`windows-x64` / `linux-x64`: `url`, `filename`, `size`, `sha256`, `executable_relpath`) — `sha256` stays null where the release does not publish one.
- key the folder-scan matcher on sha-1 (and md5 / crc32 where that is what the port checks), not on filename. one rom can serve two ports: majora's mask us → zelda64recomp + 2ship; star fox 64 us 1.1 → starfox64recomp + starship; banjo-tooie us → both tooie projects. the scan must report per game: unlocked / wrong-version / missing.
- the launcher must never move or delete the user's roms. scan, match, and point the port at them.

## 5. next steps, in order

1. **catalog.json — add `asset_manifest` to the 10 live games first.** populate from the database json. do not change any existing field, do not drop `asset_instructions`, do not add the 27 new games to the live catalog yet — that is a separate decision for oz (see §6.6).
2. **folder scan.** one rom-folder setting, recursive scan, hash-match against the manifest (sha-1 first), auto-assign each match to its game(s), report per game unlocked / wrong-version / missing. do not move or delete user files.
3. **easy setup.** per-game guided first run: prompt for the disc image / game folder, validate the hash before downloading or installing anything, run the game's own extraction in the background with progress (`.otr` / `.o2r` generation, iso decompile), and if something is missing say the exact filename and link the dumping guide — do not just fail.
4. **store detection.** check default steam / gog paths for the pc-native entries only (sonic `data.rsdk`, diablo `diabdat.mpq`, caesar iii, daggerfall). n64 / ps2 roms have no store to detect.
5. **web catalog.** the catalog page at recomp.casuconsulto.click should show, per game, whether its assets are validated / missing / unverifiable — driven by the same manifest, not by a second copy of the data. how that surfaces on the web side (the web catalog has no access to the user's disk) is for you to propose in the build, not to guess at silently: a reasonable shape is per-game manifest display plus the launcher deep-link, but say what you are doing in the build notes.
6. **rebuild the dist the usual way.** the project already has build-dist.js in agent-projects/NEWPC/recomp-launcher/ — it copies web-catalog into dist/ and packages recomp-catalog-dist.tar.gz and .zip, plus DEPLOY.md. follow that, do not invent a new packaging shape. hand the rebuilt dist back in drive the same way as before (dist/ + both archives in agent-projects/NEWPC/recomp-launcher/), and tacitus redeploys and verifies. do not push to production yourself.

## 6. gaps and decisions — oz's call, not yours

do not fill these in by guessing. each one needs oz, or a verified source, before it lands in the catalog:

1. **no published hash for any `data.rsdk` or any ps2 `.iso`.** upstream publishes none. the launcher cannot validate those by hash until someone builds a community hash list from known-good steam installs, or the projects' own runtime checks are reused.
2. **shipwright's full hash list.** `docs/supportedHashes.json` (19 sha-1 entries) returned http 503 on 2026-11-29. only 6 representative sha-1s are in the database. fetch that file (or https://ship.equipment/) before cataloguing the remaining ntsc-u 1.1/1.2, ntsc-j, pal mq, gc mq and debug variants.
3. **release artifact filenames / sizes / sha256 for most projects.** github text fetch does not expose release asset lists. fill these from the github api (`api.github.com/repos/<owner>/<repo>/releases/tags/<tag>`) or a live check of each release page — do not guess filenames. worst affected: banjo / banjo-tooie, starfox64recomp, starship, dkr-r, mariokart64recomp, dk64, unleashedrecomp, trx, openpete, crash2recomp, openmw, openxcom.
4. **conker version conflict** — v0.1.7 in one listing, v1.4.7 in another (possibly a separate fork). needs a live release check.
5. **banjo-tooie duplication** — two public projects (vidanox, wesleytakatsu/tooierecomp) share one rom hash; the second carries an ai-assisted caveat and a public disassociation from the n64: recompiled team. oz's call which one (or both) to list.
6. **perfect dark static recomp** — exists in listings, no repo url / version verified. needs its own check; do not merge with the perfect dark pc port.
7. **augustus linux 4.0.0 artifact** — filename in the existing catalog (`augustus-4.0.0-linux.AppImage`) could not be confirmed in the sources checked; current linux users are on dev / unstable builds.
8. **openxcom** — no usable tagged release (last tag 2014); the catalog should point at oxce (forum-distributed) or nightly builds, and the oxce repo url needs one more verification pass.
9. **steam app ids** — only sonic mania (584400) verified. sonic cd (original steam) and sonic origins app ids not verified.
10. **scope call (see §3)** — engine reimplementations in the pc set: one catalog, or a separate bucket? oz decides.
11. **new games in the live catalog?** the database has 37 games, the live site has 10. do not add the other 27 to the live catalog until oz says so — the manifest work in §5.1 is for the 10 live games first.

## 7. what good looks like, from the existing launchers

these are the models the database was built against. borrow the behaviour, not the branding:

- **shipwright / 2ship (libultraship):** first launch asks "no o2r files — generate?", looks for roms in the folder, offers the ones it finds, otherwise opens a file dialog, validates size and crc against known values, then builds the `.o2r` locally.
- **zelda64 / banjo recomp launchers:** file picker, sha-1 check, wrong dump refused with an explanation. rom read directly, no extraction.
- **fulton:** point at a rom folder once, it recognises each game by hash, puts the right file where the port expects it, tells you which games they unlock and whether a port needs a different version. never moves or deletes your roms.
- **recomplauncher (elripalda, tauri/rust):** easy setup — point it at your disc image or game folder and it does the rest, finds files even a folder off, tells you which files to look for if something is missing, checksum-verified installs from the developer's own github release. "has no game files and never downloads any."
- **devilutionx:** auto-detects the mpq from a gog install since v1.3.0; shareware `spawn.mpq` is a legal demo fallback.
- **daggerfall unity:** setup wizard, point at your daggerfall folder, turns green when valid — and the game is freeware, so the files can actually be fetched. the only clean exception of that kind in the set.

## 8. files

- this spec: agent-projects/NEWPC/specs/recomp-asset-manifest-spec-for-markus.md
- database json: agent-projects/NEWPC/specs/decomp-asset-manifest-database.json
- database md: agent-projects/NEWPC/specs/decomp-asset-manifest-database.md
- database builder: agent-projects/NEWPC/specs/build_database.py
- project source: agent-projects/NEWPC/recomp-launcher/ (client/, indexer/, web-catalog/, dist/, build-dist.js, DEPLOY.md, package.json)
- original spec: decomp_recomp_launcher_spec.md (in drive, search "decomp_recomp_launcher_spec")
- live catalog data: https://recomp.casuconsulto.click/catalog.json (10 games, 2026-11-28)

if the database files are not in agent-projects/NEWPC/specs/ alongside this spec, ask oz — do not rebuild them from memory, and do not work from the workspace copy on tacitus's machine, which you cannot see.
