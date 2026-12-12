# dev preview environment

oz, dec 11 2026. vercel free tier caps at 100 deployments/day
across everything; we burned it in one day of shipping. previews
move to our own box: no quota, rsync, seconds. production stays
where it is until ssr migration decides otherwise.

## shape

- host: cloudzy box (`cloud.casuconsulto.click`, 172.86.85.253),
  caddy on 443, one site block per preview host.
- url: `https://preview.casuconsulto.click/<project>/`
  (A record -> 172.86.85.253, added dec 11 2026; porkbun dns
  is tacitus's job, recorded in AGENTS.md). legacy
  `https://cloud.casuconsulto.click/preview/<project>/` keeps
  working. apps must be prefix-aware either way (trackist:
  `previewPrefix()` in js/player.js strips/re-adds `/<project>`
  on the preview host and `/preview/<project>` on cloud).
- per-project vhost: `https://<project>.preview.casuconsulto.click/`
  (oz, dec 11 2026 evening). one wildcard A record
  `*.preview.casuconsulto.click` -> 172.86.85.253 at porkbun
  covers every project label, present and future — no dns step
  when adding a project. the vhost is root-shaped, same url
  structure as production, which is what lets vercel routing
  middleware transparently proxy a canonical url to staging
  (preview/prod toggle, vercel stays the router). caddy gets an
  explicit site block per project vhost (cert per hostname via
  the normal challenges; unknown labels resolve but have no
  site block, so they get no cert and no service). the shim
  maps hostname -> prefix via `--host-prefix HOST=` (empty =
  root); prefixed paths on the vhost redirect to root form.
  trackist is the first instance.
- layout on box: `/srv/preview/<project>/dist/` staged site,
  shim beside it, systemd unit `preview-<project>.service`,
  loopback port per project (trackist: 8010). caddy:
  `preview.casuconsulto.click` proxies `/<project>/*` per
  project, everything else 404s; `cloud.casuconsulto.click`
  proxies only legacy `/preview/*`, everything else 404s.
- static projects serve as-is. function projects run a small
  shim implementing the same handlers (trackist:
  `tools/preview-server.py`, stdlib python — the box has no
  node — porting `api/song.js` og injection exactly, same
  song-data.json). preview tests the real server path, not a
  static approximation.
- `x-robots-tag: noindex, nofollow` on every preview response.
  public enough for link-unfurl testing; passcode gate per
  project when a preview should not be public (not built yet).
- previews are never canonical: og:url points at production,
  share urls generated in preview carry the preview host+prefix
  so nobody shares a preview link by accident.

## deploy

one command per project, in its repo:

    tools/deploy-preview.sh

stages the same file set as production, rsyncs to
`/srv/preview/<project>/`, restarts the unit, curl-verifies a
known-good page, prints the preview url. idempotent, `--delete`
so removed files actually leave.

## adding a project

1. pick a loopback port, note it here when taken: trackist 8010.
2. shim or static root under `/srv/preview/<project>/`.
3. systemd unit `preview-<project>.service`, restart on failure,
   runs as tacitus, binds 127.0.0.1 only.
4. caddy: add `/<project>/*` handle under
   `preview.casuconsulto.click` proxying the project port, plus
   an explicit `<project>.preview.casuconsulto.click` site block
   proxying the same port (wildcard dns already resolves it);
   back up `/etc/caddy/Caddyfile` before editing,
   `caddy validate`, graceful reload, verify existing sites
   (up.casuconsulto.click) still answer.
5. `tools/deploy-preview.sh` in the project repo, curl check
   included (prefix url and vhost url). app must tolerate the
   `/<project>` prefix (and legacy `/preview/<project>`) in
   routing, canonical/share urls, and asset base, and serve
   root-shaped on its vhost.

## limits

1gb ram box shared with bouncer/up/harness: previews are small
static+shim services, keep them that way. preview is for
verification, not load. when the vercel limit resets, production
deploys resume; preview stays as the fast lane.
