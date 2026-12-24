# delegate extensions provenance

- oz, 2026-12-24 ~14:52-14:57 cst, hal.dll chat: tacitus should be
  able to trigger youtube upload locally on the lenovo by publishing
  a message; laptop receives, triggers upload, sends details back.
  generalized beyond youtube: delegate extensions, each vendoring
  its own language; control surfaces collected in infra but rendered
  per-extension, not one generic admin panel. workflow guarantees
  laptop presence (review happens there), so no offline design.
- tacitus reconstruction same chat (core dumb, extension = verbs/
  schema/result/surface, shell = host not template, approval binds
  to hashed spec, idempotency ledger); oz confirmed: "yeah i think
  you got it basically... once it's built and it starts running i'll
  start to get a better feel for what's missing."
- verified existing pieces 2026-12-24: delegate repo thin core
  (relay/enumeration, handler seam `RegisterHandler`, echo +
  render-stub builtins); casu `delegate` verb observation-only;
  infra panel = casu panel.js; youtube-upload yt_upload.py +
  yt_driver.py, lenovo copy C:\Users\oz\tools\yt\ with credentials;
  local-agent live (list-tools answered), proposals via casu-mcp
  local endpoint only.
