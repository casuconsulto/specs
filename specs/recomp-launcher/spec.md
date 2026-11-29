# Project Spec: Lean Decomp/Recomp Launcher, Background Indexer & Web Catalog

## Goal

Build a decoupled, three-part system for managing native game decompilation and static recompilation releases on Windows (with CLI/TUI parity for PowerShell, Cmder/ConEmu, Quake-style drop-down terminals, and WSL interop), backed by Google Drive for personal save/library sync and a static `dist` bundle for `casuconsulto.click`.

## Non-Negotiable Architecture Rules

1. **Strict Separation of Scraping and Client:** The GUI/CLI launcher MUST NEVER scrape GitHub, GitLab, Codeberg, or upstream release pages directly. It only consumes a prebuilt `catalog.json`.

2. **Single Core Library:** All catalog parsing, archive extraction, process lifecycle tracking, save-state hashing/packing, and Google Drive API calls live in one shared core module. Both the Windows GUI and the CLI/TUI frontends call this core.

3. **Zero Third-Party Accounts:** Authentication uses only the user's own Google OAuth client (`drive.file` scope) with local PKCE loopback flow and OS credential-manager token storage.

4. **Standard `dist` Archive Deliverable:** The web front-end must follow the established `casuconsulto.click` packaging convention (matching *Cybernosis* and the *Rain World* tracker): emit a self-contained `dist/` directory and package it as a clean `.tar.gz` / `.zip` archive ready for Tacitus/Vercel subpath deployment without requiring build-step intervention.

## Stack Recommendation

* **Core + CLI/TUI + GUI:** Rust (`tauri` v2 for lean native WebView2 Windows GUI + standalone `recomp-cli` binary sharing the same `recomp-core` crate; `ratatui` optional for interactive terminal mode).

* **Background Indexer:** Standalone scheduled worker (Node/TypeScript, Python, or Rust CLI runnable via Windows Task Scheduler, Linux cron/systemd timer, or GitHub Action) that fetches upstream releases using ETag / `If-None-Match` caching and outputs a normalized `catalog.json`.

* **Web Front-End:** Self-contained static vanilla JS/CSS/HTML bundle (relative `./` asset paths, zero external CDN or Google Font dependencies, cleanly mountable at any `casuconsulto.click/<slug>/` subpath) fetching `./catalog.json` at runtime.

## Windows & WSL Interop Rules

* **Console Output:** Windows GUI binaries (`SUBSYSTEM:WINDOWS`) detach from console stdout by default. Either ship a companion console binary (`recomp-cli.exe` calling `recomp-core`) or attach to the parent console (`AttachConsole(ATTACH_PARENT_PROCESS)`) when CLI subcommands/flags are invoked.

* **Filesystem Placement:** Keep all game installations, extracted builds, and save directories on the native Windows filesystem (such as `%LOCALAPPDATA%\RecompLauncher\`) rather than inside `\\wsl.localhost\`, avoiding 9P filesystem overhead or UNC path issues in native `.exe` ports.

## Data Contracts

### 1. `catalog.json` Schema (Source of Truth)

```json
{
  "schema_version": 1,
  "generated_at": "2026-11-28T00:00:00Z",
  "games": [
    {
      "id": "zelda64recomp",
      "title": "Zelda 64: Recompiled",
      "source_system": "N64",
      "port_type": "static-recomp",
      "repo_url": "https://github.com/Zelda64Recomp/Zelda64Recompiled",
      "latest_version": "v1.2.1",
      "published_at": "2026-10-15T12:00:00Z",
      "requires_user_assets": true,
      "asset_instructions": "Requires legally dumped US v1.0 .z64 ROM",
      "artifacts": {
        "windows-x64": {
          "url": "https://github.com/Zelda64Recomp/Zelda64Recompiled/releases/download/v1.2.1/Zelda64Recompiled-v1.2.1-Windows.zip",
          "sha256": "<sha256-hex>",
          "executable_relpath": "Zelda64Recompiled.exe"
        },
        "linux-x64": {
          "url": "https://github.com/Zelda64Recomp/Zelda64Recompiled/releases/download/v1.2.1/Zelda64Recompiled-v1.2.1-Linux.tar.gz",
          "sha256": "<sha256-hex>",
          "executable_relpath": "Zelda64Recompiled"
        }
      },
      "save_paths": {
        "windows": ["%APPDATA%/Zelda64Recompiled/saves", "./saves"],
        "linux": ["~/.config/Zelda64Recompiled/saves", "./saves"]
      },
      "tags": ["n64", "action-adventure"]
    }
  ]
}
```

### 2. Google Drive Storage Layout (`RecompVault/`)

Use the non-sensitive `https://www.googleapis.com/auth/drive.file` OAuth scope so the app creates and manages a visible `RecompVault/` folder in the user's Google Drive:

* `RecompVault/catalog.json` (personal mirror or override catalog)

* `RecompVault/library.json` (installed versions, playtimes, custom launch args, pinned games)

* `RecompVault/saves/<game-id>/latest.json` (pointer to latest snapshot filename, SHA-256, timestamp, source hostname)

* `RecompVault/saves/<game-id>/<YYYYMMDD-HHMMSS>-<hostname>.zip` (rolling last 5 save snapshots per game)

## Component Deliverables

### Part A: Background Indexer (`indexer/`)

* Reads a curated `sources.json` manifest containing repo URLs, platform asset regexes, save path templates, and asset requirements.

* Queries GitHub, GitLab, or Codeberg APIs using optional auth tokens and a local `etag-cache.json` to stay well within rate limits.

* Emits a deterministic, sorted `catalog.json` plus a human-readable `catalog.diff.md` summary.

* Supports post-hooks to upload `catalog.json` to `RecompVault/` on Google Drive and drop updated `catalog.json` into the web catalog output or deployment queue.

### Part B: Windows GUI + CLI (`client/`)

* **GUI (Tauri v2):** Fast filterable library view (`All`, `Installed`, `Updates Available`), detail drawer (release notes, required user assets notice, save sync status, custom launch arguments), one-click install/update, and Google Drive auth status indicator.

* **CLI / TUI (`recomp-cli.exe`):** Native console execution in PowerShell, Cmder/ConEmu, and WSL supporting subcommands such as `list`, `install <id>`, `launch <id>`, `sync <id>`, `status`, and optional `tui`.

* **Save Sync Lifecycle:**

  1. **Pre-launch:** Fetch `latest.json` from Google Drive for `<game-id>`. If the remote snapshot is newer and its SHA-256 differs from local save state, snapshot local saves into `_local_backups/` before extracting the remote `.zip` archive.

  2. **Session tracking:** Launch the target executable, wait on process exit, and record session duration.

  3. **Post-exit:** Hash configured `save_paths`; if changes are detected, pack a `.zip` archive, upload it to `RecompVault/saves/<game-id>/`, update `latest.json`, and prune snapshots beyond the most recent 5.

* **Custom URI Handler:** Register `recomp://launch/<id>` and `recomp://install/<id>` under `HKCU\Software\Classes\recomp` so browser links can hand off directly to the local client.

### Part C: Public Web Catalog (`web-catalog/` -> `dist` Archive)

* Static single-page browser built for `casuconsulto.click/recomps/` using vanilla HTML, CSS, and JS with strictly relative (`./`) paths and zero external CDN/font dependencies.

* Fetches `./catalog.json` at runtime (keeping catalog data decoupled from UI bundle code) and provides instant search and filtering by `source_system`, `port_type`, and `requires_user_assets`.

* Displays version metadata, checksums, asset requirements, upstream repository/release links, and a `recomp://` launch/install action for users who have the local client installed.

* **Packaging & Handoff Boundary:** Anti-Gravity outputs a standalone `dist/` folder (`index.html`, `style.css`, `app.js`, `catalog.json`, optional `vercel.json`) packaged as `recomp-catalog-dist.tar.gz` (and `.zip`) alongside a brief `DEPLOY.md` manifest. Anti-Gravity does **not** push directly to production or modify hub routing; Tacitus handles extracting the `dist` archive into the `casuconsulto.click` subpath and linking it on the projects hub.

## Implementation Order

1. Define `sources.json` seeded with 8–10 decomp/recomp projects and build `indexer/` to output a working `catalog.json`.

2. Build `recomp-core` and `recomp-cli.exe` (download/extract, launch, save zipping, Google Drive PKCE OAuth + snapshot sync) and test from PowerShell and WSL.

3. Build the Tauri v2 Windows GUI on top of `recomp-core` and wire up `recomp://` protocol registration.

4. Build `web-catalog/`, package the `dist` tarball/zip (`recomp-catalog-dist.tar.gz`) with relative subpath routing, and stage it for Tacitus to deploy to `casuconsulto.click`.