# usb secret escrow — spec

status: current rules only. provenance: shaped with oz 2026-12-30,
spec + build authorized same day; v2 entry model, monthly
bitwarden backup, semi-automated export ritual, private-key
convenience door, and portable bitwarden (two-artifact backup:
official password-protected export + local database read
inside escrow) ruled by oz 2026-12-30 in the s.krow chat.
deniability explicitly not a goal.

## purpose

oz's 1.8gb usb (lanyard drive) as secret escrow: every
long-lived secret, selectively retrievable, useless to a finder.
primarily disaster recovery; secondarily a general secret store
(api keys and the like) operated by hand. not a runtime secret
source for services or agents.

## drive layout

- partition 1 `ESCROW1`, ~64mib, fat32, near-empty: interface
  binaries (windows/mac/linux), watcher installers, readme.
  this is the on-mount apparatus; manual double-click fallback
  on any machine.
- partition 2 `ESCROW2`, remainder, fat32: `escrow.age`
  (encrypted bundle), `wrap-passphrase.age`,
  `wrap-recovery.age`, optional `wrap-ssh-<fp>.age` key-door
  wraps + `keys.json` (plaintext key fingerprints/dates),
  `config.json` (non-secret metadata), `escrow.marker`.
  nothing secret readable without authn.
- partitioning is a script oz runs himself: dry-run by default,
  refuses non-removable or >16gb targets, prints exact layout,
  requires typed confirmation. never run by tacitus against a
  real drive without oz present and confirming.

## crypto construction

- master key: age x25519 identity generated at enrollment.
  bundle = tar.gz of `index.json` + version blobs +
  `MANIFEST.sha256`, age-encrypted to the identity's
  recipient.
- wrapped config plaintext (json): master identity + totp
  secret. parallel doors wrap it: age scrypt under oz's
  passphrase, age scrypt under the recovery phrase, and one
  `wrap-ssh-<fp>.age` per enrolled ssh ed25519 key (wrapped
  config age-encrypted to the public key via
  `filippo.io/age/agessh`). `<fp>` = first 16 chars of the
  openssh SHA256 fingerprint, filesystem-safe form.
- totp (rfc 6238, sha1, 30s, 6 digits, ±1 step) is the authn
  layer on the passphrase door; passphrase-derived key does
  the unwrapping. both required for passphrase unlock.
- private-key door: dedicated escrow keypair (never oz's main
  ssh key), private half on a trusted machine
  (`%LOCALAPPDATA%\escrow\escrow-key` windows,
  `~/.local/share/escrow/escrow-key` linux/mac). possession is
  the factor: key unlock asks no passphrase and no totp, so
  drive + that machine together open escrow prompt-free
  (watcher `list` included); either alone opens nothing.
  passphrase-protected key files prompt hidden. wrong key / no
  matching wrap: same generic refusal as wrong passphrase.
- minting/revoking doors (`add-key`/`remove-key`) requires
  passphrase+totp unlock, never key unlock: a stolen key
  cannot mint or revoke doors. revocation deletes the wrap.
  `keys.json` plaintext index leaks door count + fingerprints
  + added dates, nothing else; `list-keys` is no-authn.
- recovery rewrap drops all ssh wraps (indexed and stray) and
  reports the count: recovery implies loss/compromise, doors
  are re-minted deliberately.
- recovery phrase: 12 words from a 128-word list (84 bits,
  scrypt-stretched). shown once at enrollment in a mode-600
  output file for oz to store in bitwarden, then delete.
  recovery unlock bypasses totp and forces re-enrollment of
  passphrase + totp.
- plaintext exists only in process memory during an operation;
  pull emits exactly the requested value. no temp plaintext,
  except the bitwarden export temp file during
  `backup-bitwarden`, deleted on every exit path.
- wrong passphrase, wrong totp, or wrong key: refuse, no
  partial output, no distinction in error text between doors.

## interface (go, single binary per os, no admin, no driver)

commands: `enroll`, `status`, `list [provider|provider/name]
[--all]`, `push provider/name [--from file] [--note text]
[--status s]`, `pull provider/name[@vN] [--to file|--stdout|
--clip]`, `rollback provider/name <vN>`, `set-status
provider/name <active|retired|compromised> [--note text]`,
`add-key --generate [--out path]` / `add-key --pub <file>`,
`remove-key <fingerprint-or-prefix>`, `list-keys`,
`backup-bitwarden`, `bw list [search]`, `bw get <search>
[--field password|username|totp|notes|uri] [--stdout]`,
`verify`, `recover`.
drive location: `--p2 <path>` flag, else auto-detect by
`escrow.marker` in sibling/standard mount locations.
unlock door: `--key <path>` explicit, else default key
location if a key sits there, else passphrase + totp;
`--passphrase` forces the passphrase door. passphrase via
no-echo prompt; totp via prompt. env overrides
(`ESCROW_PASSPHRASE`, `ESCROW_TOTP`, `ESCROW_KEY`) exist for
automation and tests, documented as weaker.

initial contents: `~/workspace/secret-escrow/` bundle, seeded
as v1 entries (first path component = provider, remainder =
name, single-component files under provider `general`).

## v2 entry model

- entry identity is `provider/name`; value is an opaque blob.
  multiple secrets per provider are separate entries,
  differentiated by metadata: freeform note, status
  (`active|retired|compromised`, default active), created date.
  structured per-provider fields are a non-goal.
- versions append-only: each has number, added date, sha256,
  size. push never overwrites; identical content to latest is
  a no-op (metadata changes still apply). pull defaults to
  latest, `@vN` selects a version. rollback promotes an old
  version by appending it as the new latest; history,
  including mistaken pushes, stays visible.
- no delete path in the interface. retirement is a status;
  wipe + re-enroll is the only escape hatch.
- bundle internals: `index.json` + `blobs/<provider>/<name>/
  v<N>` inside the age-encrypted tar.gz, manifest covers all.
  a v1 flat-file bundle migrates to seeded v1 entries on
  unlock, persisted on next save.
- push value: hidden prompt on a tty, stdin fully when piped,
  or `--from file`. pull value: clipboard by default where a
  clipboard tool exists (value via stdin, never argv), else
  stdout with a stderr warning; `--to` writes mode 600.
  placement after pull is manual.
- list: entry, version count, latest date, size, fingerprint
  (sha256 prefix), status, note; retired/compromised hidden
  unless `--all`. `list provider/name` is version history.
- status stays no-authn metadata only; nothing from inside
  the encrypted bundle (entry count, backup age) is exposed.

## monthly bitwarden backup + portable bitwarden

- two artifacts per backup, same ritual run, both-or-neither:
  (1) `bitwarden/vault-export` — password-protected
  encrypted-json export, importable into any bitwarden
  account, opaque to escrow (never decrypted on read);
  (2) `bitwarden/local-db` — local database normalized from
  a plain json export taken in the same run, stored inside
  the age-encrypted bundle, versioned like every entry.
  both exports must succeed and parse before anything is
  pushed; any failure leaves the bundle unchanged, so the
  two artifacts never describe different vault states.
  plain-export temp file is plaintext vault contents in a
  mode-700 temp dir, deleted on every path.
- cadence monthly. on any successful unlock, a missing or
  >30-day-old backup prints one plain line to stderr; never
  blocks the command.
- `backup-bitwarden` is a semi-automated ritual oz fires
  himself: escrow unlock, master password prompt, export
  password prompt (confirmed), `bw unlock` (master password
  via env to child only, session via `BW_SESSION`), `bw sync`,
  both exports to temp files in a mode-700 temp dir, push
  both + save once, delete temps, `bw lock`. failure before
  the pushes leaves the bundle unchanged; temp deletion and
  lock happen regardless. missing `bw` is a named error with
  an install hint. the plain export omits `--password`
  (that flag forces encrypted output in the bitwarden cli);
  the encrypted export's envelope is checked
  password-protected before it may occupy the official slot.
- known exposure: `bw export` takes the export password only
  as `--password` argv, briefly visible in the process list.
  master password and session never touch argv.
- fully unattended export is rejected: it would require the
  master password stored machine-readable, a standing
  exfiltration path for the whole vault.
- export password is distinct from the escrow passphrase and
  guards only the official backup file. recovery phrase in
  bitwarden plus bitwarden backup in escrow is a circle
  broken by the passphrase, which opens escrow with no
  bitwarden involvement.
- encrypted-json exports exclude attachments (zip export
  only); accepted gap unless oz rules otherwise.

### portable bitwarden (read-only)

- `bw list [search]` / `bw get <search> [--field
  password|username|totp|notes|uri] [--stdout]` read the
  local database: drive + binary, no phone, no account
  login, no network, no `bw` cli on the machine.
- escrow unlock (any door) is the only gate; no
  export-password prompt on the read path — oz's explicit
  convenience trade. the vault joins escrow's posture:
  drive + enrolled-key machine opens passwords/totp codes
  prompt-free. the official backup remains
  password-protected for import.
- snapshot honesty: every `bw` command prints the local-db
  age (`bitwarden backup is N days old`, stderr). read-only,
  no edit/sync back; changes land at the next backup.
- list shows name/type/username, never passwords; search is
  case-insensitive substring over name+username+uri. get
  defaults to password + clipboard (stdin to clip tool,
  never argv/printed); `--stdout` warns on stderr. totp
  computes the current code from the stored seed (bare
  base32 or otpauth uri, digits/period/algorithm honored;
  steam seeds named-unsupported). exact name wins;
  ambiguous lists matches, exits nonzero, copies nothing.
- missing local-db with official backup present (pre-feature
  backup): named error, re-run `backup-bitwarden`. missing
  both: run-backup-first error.

## watcher

go binary `escrow-watch`: polls mounts for `ESCROW1` marker,
on appearance launches the interface. linux: systemd user
unit (vm, macbook). windows: scheduled task at logon
(lenovo), gui-subsystem binary, no console window. with a
default-location key door enrolled, the launched `list` opens
prompt-free. no watcher = manual launch from partition 1,
identical flow.

## non-goals

hidden volumes / deniability, bootable os, usb gadget
hardware, cloud sync of the bundle, storing oz's passphrase
or recovery phrase anywhere in the estate.
