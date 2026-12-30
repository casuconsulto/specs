# casu transcribe

status: built 2026-12-30 slice 1.

provenance: [provenance/casu-transcribe.provenance.md](provenance/casu-transcribe.provenance.md)

language: javascript on bun, no new python. external binaries
(yt-dlp, whisper) are ecosystem-forced tools invoked as
subprocesses, never vendored.

## idea

`casu transcribe <url|id> [--lang l] [--out dir] [--adapter a]`
returns a transcript plus a sidecar manifest carrying provenance.
adapter dispatch table, unknown adapter fails loud:

1. `youtube-transcript` (default first): caption tracks from the
   watch page player response, timedtext json3. manual track
   preferred over asr in the requested language; language
   fallback is named in the manifest, never silent.
2. `yt-dlp-whisper` (fallback when no caption track, or forced
   with `--adapter yt-dlp-whisper`): local yt-dlp downloads
   audio, local whisper transcribes. binaries resolved from
   `CASU_YTDLP` / `CASU_WHISPER` or PATH; missing binary fails
   loud naming what is missing and where it looked. no silent
   degradation, no empty transcript passed off as success.

delegate-fetch's youtube-transcript kind remains the delegated
route when an instance is reachable; this verb is the local
route and does not depend on it.

## output

stdout json (or human text without --json): video_id, title,
adapter, language, track_kind (manual|asr|whisper), segments
[{start_s, dur_s, text}], transcript (joined text), manifest.

`--out dir` writes `<video_id>.txt` and sidecar
`<video_id>.transcript.json` (manifest + segments + sha256 of
the transcript text). manifest fields: source_url, video_id,
title, adapter, language, track_kind, fetched_at, segment_count,
transcript_sha256, tool versions when the whisper adapter ran.

## failure

unparseable url/id, no caption track and no fallback binaries,
non-200 upstream, empty segments: all fail loud with named
reason, exit nonzero. adapter loss (requested language absent,
asr instead of manual) is named in manifest.warnings.
