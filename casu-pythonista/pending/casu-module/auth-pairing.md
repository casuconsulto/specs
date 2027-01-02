# auth — device-token pairing gate

status: pending, ratified by oz 2027-01-01 seq. dependencies: none.
awaiting work; unblocked.

expectations: same pairing model as scriptable adapter. module
generates device secret, requests pairing code from casu api,
oz relays code, approval mints hmac-signed device token scoped
read (write scope separate, explicit). secret + token stored via
pythonista `keychain` module only — never icloud files, never
script source, never logs. token attached as bearer on every
request. revoked/expired token surfaces as unauthorized error,
re-pair flow callable `casu.pair()` returning pairing code for oz
relay. device identity distinct from scriptable device.

acceptance: unauth request 401 named unauthorized; paired device
read succeeds; revoked device 401; keychain absence triggers pair
flow not crash; secret/token absent from icloud folder listing and
module source (grep proof).

evidence loop pass 1 (2027-01-01): casuconsulto/casu-pythonista
fb1a2ae. live throwaway proof against prod: enroll issued
pairing code, pending status false, casu scriptable approve,
complete_pairing minted token, paired manifest read ok
(status 1.0.1), revoke, revoked read named unauthorized 401.
unauth manifest 401, health configured true. unit tests:
keychain absence pair-not-crash, secret/token absent from
source grep. residue device-bound: real pythonista keychain
pairing eyeball, secret/token absent from icloud listing.
stays pending until device evidence.

device evidence 2027-01-01 23:45 cst: oz ran install_casu in
pythonista, pairing code relayed, `casu scriptable approve`
approved pythonista device, `casu.complete_pairing()` printed
True on device. real keychain pairing eyeball satisfied.
acceptance now met except secret/token absent from icloud
folder listing (grep proof) — keychain-only by design, source
grep already clean, but icloud listing itself not inspected.
stays pending on that named residue only; done on icloud
listing evidence.
