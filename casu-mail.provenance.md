# casu mail — provenance

- brief: parent relay 2026-12-31, build casu mail javascript/bun
  spec kb slice1: server ingest s3 ses store/index read/search/send
  api scoped auth draft gate, casu mail list/read/search/send/status,
  mcp connector scoped. tests && gated commits push deploy verify
  live send verified recipient only.
- context verified before build: kb/auth 2026-12-31 ses production
  denied, sandbox verified-recipients only, resend recovery mailer,
  inbound mx pending freelance chat. ses sender env exists
  ~/.config/casu/aws/ses-sender.env (us-east-1,
  auth@casuconsulto.click). no aws cli on vm, sigv4 in-module.
- inferences labeled in spec: draft gate = send only from draft +
  confirm; verified allowlist env; mcp python ecosystem-forced.
