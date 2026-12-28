# history adapter

status: formalized 2026-12-28 from infra seed 7. slice 1 built same day in casu. provenance: `spec-provenance/history-adapter-provenance.md`.

## rule

one current ruling per topic; superseded rulings exist only in versioned history, never inline competing with the current body. history discovery is an adapter over existing repos first; repo restructuring only if adapter proves value.

## slice 1 surface

- `casu history grep <term> [--limit n] [--json]`: searches specs, kb, casu.
- current hits: tracked working-tree files, labeled current with repo/commit/date/path:line/snippet.
- historical hits: added/removed diff lines from git history (`git log -G`), labeled added/removed with repo/commit/date/path/snippet. removed lines are the superseded-ruling surface.
- dedupe across sources by normalized snippet + file basename (kb lives inside casu repo), occurrences and carrying sources named, most-current representative kept. omission never silent: total vs deduped counts both reported.
- limit bounds matching commits per source (default 50).

## later slices

superseded-by pointer where known, change-id linking across repos, doctor flag for inline superseded/competing entries in bodies, source selection privacy gate before any source beyond specs/kb/casu (recovery/health never leaves the room), panel section if usage warrants.

## open

subrepo restructuring vs adapter-only; memory/playbook as sources (privacy gate first); ranking beyond current-first/date.
