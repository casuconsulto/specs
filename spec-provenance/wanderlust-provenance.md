# wanderlust — provenance

created 2026-12-28 doctor campaign wave 1. extracted provenance lines from spec body; body carries current rule only going forward.

- auth is the casu shape: passcode bootstrap/fallback (sha256 hash in env, rate-limited), passkey enrollment only from a session, discoverable passkey login, per-host rp equal to the private host, resident key required, transports internal+hybrid, rp name = host, user name/display name `oz@<host>`, user handle `sha256('oz:'+rp)[:16]`, challenge bound to purpose and rp, counter regression refused.
