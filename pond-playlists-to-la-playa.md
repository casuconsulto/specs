# downloaded playlists become la.playa playlists

provenance: `spec-provenance/pond-playlists-to-la-playa-provenance.md`.

oz, 2026-12-22 15:50–15:52 cst: submit the two youtube playlists
tacitus made (mexican starter 48, thrown + sanguisugabogg 22) to
retention pond, and make them playlists in la.playa. architecture
correction, oz's words: "la.playa automatically do that as the
pond's job is downloading music, playlists are la.playa's job."

## boundary

- pond (retention-pond) downloads music. it records download
  facts only: which source playlist a track came from, its name,
  url, position, and the playlist's total size. no playlist
  logic, no ordering decisions, no la.playa concepts.
- la.playa owns playlists. it derives a playlist from those
  facts automatically: name, order, membership. no manual
  create/add step for a downloaded playlist.

## pond: source-playlist facts (additive, 1.9.0)

enqueue accepts an optional top-level `playlist` object on every
shape: `{name, url?, id?}`. validation: name 1..200 chars after
trim; url/id optional strings ≤500. invalid shape is a 400, never
silently dropped (a caller who meant to name a playlist must not
lose it quietly).

- playlist_url expansion: when the caller supplies no `playlist`,
  pond derives it from the expansion itself — youtube/soundcloud
  flat entries carry `playlist_title` / `playlist_id` (yt-dlp);
  suno playlist/album already yields its name. derived url is the
  submitted playlist_url. a search-results expansion is not a
  playlist: no derivation when the url is a search.
- batch entries: caller supplies `playlist` explicitly (this is
  the path for private playlists pond cannot expand: known track
  list + name/order from the caller).
- every queued job is stamped
  `source_playlist: {key, name, url, position, total}` where
  position is the 1-based index in the submitted expansion
  (before dedupe filtering, so order survives skips), total is
  the expansion size, and key is a stable identity:
  `<source>:<playlist id>` when an id is known (explicit id,
  yt-dlp playlist_id, suno uuid, or `list=` param parsed from
  url), else `<source>:name:<sha256(name)[:16]>`.
- jobs already queued/present/deleted are not re-stamped by a
  resubmit (dedupe unchanged); a track already in the library
  from an earlier un-stamped download keeps no stamp. resubmit
  of the same playlist is idempotent: same key, same positions.
- on completion the stamp persists onto the library entry
  (`source_playlist`, same shape) on both the master and
  delegate registration paths, and rides into history with the
  job. library endpoints return it as-is (additive field).
- tombstones unchanged: a deleted track in a resubmitted
  playlist stays deleted and skipped; it simply never appears
  in the la.playa playlist.

## la.playa: derived downloaded playlists

- `_system-playlists.js` gains a grouping: tracks carrying
  `source_playlist` group by `key` into
  `sys:dl:<key>` playlists named `source_playlist.name`,
  ordered by `position` (ties/missing position fall back to
  library order). these are system playlists like sys:artist:*:
  derived live from the merged library, no kv, appear as soon
  as the first track lands, fill in as more land.
- partial state is honest: playlist metadata carries
  `track_count` (present) and `total_count` (source total).
  listing shows present count; when total > present the ui may
  show `present/total`. no placeholder rows for pending tracks
  (they have no playable id yet); the count is the signal.
- dedupe rule unchanged: identical track sets list once.
  downloaded playlists sort before artist groupings in priority
  (a named playlist oz submitted outranks a derived artist set
  with identical membership), after the source aggregates.
- build.py passes `source_playlist` from added entries into
  data.json tracks so the baked snapshot derives the same
  playlists as the live library. ssr live merge must pass the
  field through untouched.
- casu-deck module: same library data, same sys: ids (parity
  rule). deck-side derivation is a follow-up in the deck repo
  if it does not already consume /api/player/playlists; the web
  player + api is the source of truth either way.

## the two playlists (proof)

1. probe: submit mexican playlist_url to pond. pond holds
   youtube cookies; if they are oz's, the private playlist
   expands. if expansion fails (private, anonymous), fall back
   to batch entries from the known track list with explicit
   `playlist: {name, url, id: PLGJe0fOpLLlQ}` — never fabricate
   a track list; if no list can be recovered, say so and stop
   at the shell.
2. same for thrown + sanguisugabogg (PLMZNfu5X_I0M).
3. youtube drain needs a youtube delegate (master is
   soundcloud/suno only; vm delegate offline since dec 14,
   queue already 91). starting the existing vm delegate is
   part of making downloads land; pacing/circuit breaker
   respected, one probe entry first.
4. proof: pond counts (queued/skipped_present/skipped_deleted/
   truncated), then la.playa /playlists listing contains both
   names with present/total counts, order matching source
   positions for landed tracks. preview deploy only; canonical
   flip is oz's call.

## non-goals

- no playlist editing/sync back to youtube.
- no retroactive stamping of the existing library (gmcfosho /
  rucka batches predate stamps; a backfill from
  retention-pond-playlists lists is a separate, oz-called job).
- pond never creates, names, or orders la.playa playlists
  beyond recording the facts above.
