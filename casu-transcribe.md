# casu transcribe

status: built 2026-12-30 slice 1; fetch-wrapper refactor same day.

provenance: [provenance/casu-transcribe.provenance.md](provenance/casu-transcribe.provenance.md)

language: javascript on bun, no new python. external binaries
(yt-dlp, whisper) are ecosystem-forced tools invoked as
subprocesses, never vendored.

## idea

`casu transcribe <url|id> [--lang l] [--out dir] [--adapter a]`
returns a transcript plus a sidecar manifest carrying provenance.
the verb is a wrapper around the casu fetch module and decides
the route default itself:

1. `fetch-youtube-transcript`: delegate-fetch kind
   `youtube-transcript` artifact via src/fetch.js submit/wait/result.
2. `youtube-transcript`: local innertube ios caption tracks,
   timedtext json3; manual preferred over asr; language fallback
   named in manifest, never silent.
3. `fetch-media-whisper`: delegate-fetch kind `media` audio
   artifact, local whisper post-process.
4. `yt-dlp-whisper`: local yt-dlp audio, local whisper.

`--adapter <name>` forces one route; unknown fails loud. every
route failure is named in manifest.warnings / the final error.

fetched media is transient: temp dir deleted on success AND
failure. transcript + sidecar are retained (`--out`). a local
file input is transcribed in place (`local-whisper`) and never
deleted.

fallback defaults are existing estate tools, env overrides win:
yt-dlp `~/workspace/tools/yt-dlp` (`CASU_YTDLP`), whisper venv
python `~/workspace/suno/whisper-venv/bin/python`
(`CASU_WHISPER_PYTHON`) running `src/transcribe_chunks.py`
(`CASU_TRANSCRIBE_CHUNKS`, ecosystem-forced python, stdlib wav
decode around the faster-whisper/av incompatibility), model
`~/workspace/models/whisper-base` (`CASU_WHISPER_MODEL`).
`CASU_TRANSCRIBE_NO_DEFAULTS=1` disables defaults (tests).
missing tool fails loud naming what is missing.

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
