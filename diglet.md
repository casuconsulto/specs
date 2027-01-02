# diglet — file forensics applet, layer 0

provenance: `spec-provenance/diglet-provenance.md`.

status: layer 0 live at diglet.casuconsulto.click
provenance twin: provenance/diglet.provenance.md

## purpose

drop any file in; diglet identifies what it actually is,
extracts everything interesting its format carries, and
surfaces patterns across the extracted facts. layer 0 is
identification + extraction + patterns. audits are layer 1,
a separate spec, built on the capability vocabulary layer 0
defines and advertises from day one.

## shape

- core library, no external binaries. everything diglet does
  is done in code; libraries are allowed, shelling out is not.
- cli over the core, json out.
- stateless http api over the core: bytes in, report out,
  bytes discarded. no storage, no temp files, no content in
  logs. the drop-zone website is a thin skin over the api.
- parse step sandboxed: worker, no network, size and time
  caps. hostile files are the input class, not an edge case.

## identification

- magic bytes / mime sniffing first. extension is a hint,
  never the verdict.
- extension-vs-magic mismatch is a surfaced pattern, not an
  error.
- unknown files still get the generic extractor: hashes,
  entropy, strings, embedded-signature carving.

## plugins

a filetype plugin is an extractor plus a capability
advertisement. caps are advertised from observation — what
this file actually has — not from what the format could
carry. a png with no text chunks does not advertise text.

v1 formats: png, jpeg, wav, mp3, pdf, zip, plus the generic
fallback that runs on everything.

## capability vocabulary

structured caps, `domain:kind:source`, e.g.
`meta:timestamp:exif`, `meta:text:png-text`,
`structure:chunks:png`, `audio:stream:wav`,
`container:entries:zip`, `bytes:strings:generic`,
`bytes:embedded-signatures:generic`.

the vocabulary is the contract layer 1 audits will declare
requirements against: an audit states the information type
and source type it needs; a file states what it has; the
match decides whether the audit can run. layer 0 only
advertises. nothing consumes the advertisement yet, by
design.

## fact layer

extractors emit normalized facts, not format-shaped dumps:

```
{ kind, value, source, cap, offset? }
```

kinds include `hash`, `meta.timestamp`, `meta.text`,
`meta.number`, `structure.chunk`, `structure.entry`,
`audio.format`, `image.dimensions`, `string.url`,
`string.email`, `string.path`, `string.keylike`,
`bytes.entropy`, `bytes.embedded`. `source` names the
plugin and field the fact came from; `cap` ties the fact to
the capability that produced it.

## pattern layer

patterns run over facts + identity, never over raw format
internals:

- extension/magic mismatch
- timestamp disagreement between sources
- embedded file signatures at nonzero offsets (carving)
- trailing data after the format's logical end
- url / email / path / key-looking strings
- entropy spikes and near-maximal overall entropy
- metadata absence where the format normally carries it
- truncation: declared structure running past end of file

a pattern is a finding with evidence (the facts it rests
on), not a verdict. severity is a hint for ordering.

## report

one json object: identity (format, mime, extension hint,
match), size, hashes, caps advertised, facts, patterns,
per-plugin errors. a plugin that throws on a hostile file
degrades to an error entry; the report still ships.

## placement

standalone property with a stub casu module. canonical
host diglet.casuconsulto.click serves the preview build
(switch mode preview; no separate prod build exists);
diglet.preview.casuconsulto.click is the same unit.
deploys through the driver manifest; a prod flip is oz's.

## rom formats (2027-01-02)

gb/gbc, nes (ines + nes 2.0), snes, gba identification and
header extraction; bank/region classification by entropy and
fill. facts carry `fidelity`: observed (read straight out of
the image) vs inferred (heuristic that can be wrong — region
classes, snes header location, since snes has no magic and
the header is found by scored search over lorom/hirom
candidates with the checksum complement pair as the tell).
code/xref/call-graph analysis stays corebump's; the rom
extractors are pure functions over bytes in one module,
shaped to become a shared module between diglet and
corebump's analyzer rather than a second implementation.
custody unchanged: stateless, bytes discarded, no rom
retention beyond the holder's own file.
