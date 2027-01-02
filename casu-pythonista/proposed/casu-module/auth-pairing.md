# auth — device-token pairing gate

status: proposed. dependencies: none. unblocked.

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
