# casu pythonista — main spec

provenance: `../provenance/casu-pythonista.provenance.md`.

status: proposed spec set 2027-01-01. no build authorized;
`proposed/` is not build authorization. ratified specs move to
`pending/`, implemented specs move to `done/` only with acceptance
evidence. casu spec-system extension parked until corebump completes
one full proposed→pending→done cycle; files are source of truth.

a vendored casu module for pythonista: one client library every
pythonista script imports to interface with casu properties, instead
of reimplementing auth, http, cache, and error handling per script.
first consumer: queue explorer rich ui tapped from ios queue widget.

language: python (pythonista runtime, ecosystem-forced).
pythonista constraints verified from docs: python 3.10, requests
bundled, keychain module for secure storage, ui toolkit native,
url scheme entry. module uses stdlib + requests + keychain only;
no compiled dependencies.

## proposed

feature index: `proposed/casu-module/index.md` — dependency graph,
blocked/unblocked queue.

1. `proposed/casu-module/module-layout.md` — icloud layout, import
   surface. unblocked.
2. `proposed/casu-module/auth-pairing.md` — device-token pairing
   gate, keychain storage. unblocked.
3. `proposed/casu-module/http-cache.md` — get/post, last-known-good
   cache, as-of/stale. blocked on auth.
4. `proposed/casu-module/error-taxonomy.md` — offline/unauthorized/
   server/parse, never silent empty. blocked on http-cache.
5. `proposed/casu-module/property-addressing.md` —
   project/component@environment, generic call escape hatch.
   blocked on http-cache.
6. `proposed/casu-module/typed-reads.md` — queue/tx/progress/spec/
   status reads. blocked on property-addressing, error-taxonomy.
7. `proposed/casu-module/versioning-update.md` — module version,
   server-served update check. blocked on module-layout.
8. `proposed/casu-module/queue-explorer-consumer.md` — first
   consumer acceptance. blocked on typed-reads, versioning-update.

## pending

none. ratification is oz call per discrete spec.

## done

none. done requires acceptance evidence per spec.
