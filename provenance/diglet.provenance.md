# diglet — provenance

oz, main chat, 2026-12-24. discussion reached spec stage;
build dispatched same night.

- name: "diglet — as in an applet that digs" (oz).
- "a digital forensics tool that runs audits on a file based
  on its filetypes using a plugin or extension architecture
  to define both audit types, as well as file type semantics,
  and an audit is basically a combination of two or more of
  those things"
- "audit types may also be able to define the types of
  content that they are performed on. maybe files can
  advertise caps that define what sort of information they
  have, and audit types can advertise something similar,
  basically saying 'this audit requires information of this
  type from this type of source'"
- v1: "the first version of it is just something that you
  can drop any file into it and it can pull any sort of
  interesting information out of it based off of like what
  the extension is, what mime type it has or whatever and
  you can have like plugins or whatever for all of the
  individual whatever ones" + identify patterns in them.
- cli core, website drop-zone as thin skin, generalize to
  an api.
- stateless api: "in order for it to be processed it would
  need the files bytes but it wouldn't need to store it it
  would just need to run like process it and then
  immediately discard it"
- "don't shell out to anything I'd prefer that if
  everything that it does is done in actual code" — but
  "if there's a pre-existing library by all means use that.
  it doesn't need to be a clean room implementation of
  everything. it's just don't rely on external binaries...
  it's not like the RD-2000 it's not like Trackist"
- audit layer separate: "for the audit stuff and all that
  you can keep that like as a separate layer of the spec it
  doesn't need to be like folded into this part at all. I
  do want it to start out with like the idea of identifying
  capabilities though and advertising them even if nothing
  sees the advertising yet"

tacitus proposals accepted or unobjected in the same
discussion: magic-first identification with mismatch as a
pattern; caps from observation; normalized fact layer with
patterns over facts; worker-sandboxed parse; v1 format set
png/jpeg/wav/mp3/pdf/zip + generic.

placement resolved 2026-12-24: oz, "diglet.casuconsulto.click
for the interface" — standalone property, canonical host
named by oz. deployed same day via the driver, preview
channel, switch flipped to preview (no prod build).
