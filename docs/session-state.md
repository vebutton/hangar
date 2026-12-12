# Session State — Archaeology

> Backward-looking detail: thread-by-thread work, decisions and reasoning, ruled-out
> paths, commits, memories banked. The forward-looking brief lives in CLAUDE.md ->
> Session State. Consult this file on demand when depth is needed.

## 2026-11-25 / 26 — VPS access brief (T-PLANE-01)
- Wrote the reusable prompt `docs/prompts/vps-access-brief.md` (commit 6b422ce) and ran
  it in the co-tenant project. Brief returned (repo + live box) and kept in `collateral/`.
- Recorded the scrubbed pattern in `docs/vps.md` and the specifics in `CLAUDE.local.md`.
  Closed T-PLANE-01.
- Decisions: Hangar runs under its own `hangar` user with a new passphrase-protected key.
  Add swap before deploying (4 GB recommended; the operator said 2 or 4). The operator
  applies the pending OS updates and reboot first and confirms the co-tenant gateway
  comes back.
- Raised: put the VPS on the operator's tailnet (open question in `TODO.md`).
- Noted for the box owner: root key login, NOPASSWD sudo, unencrypted key (Unscheduled).

## 2026-11-26 — Box prepared; Quadlets decided (T-PLANE-02/03/09)
- Operator applied OS updates + reboot and added a 4 GB swapfile; co-tenant gateway
  confirmed back. Operator created a passphrase-protected key on the Mac.
- Via the existing login user: created `hangar` (uid 1001, subuid range, lingering,
  key-only), installed Podman 4.9.3 + netavark/aardvark-dns/passt/uidmap. No reboot
  needed. Verified a `hangar` login and rootless `podman info` (netavark, overlay,
  cgroup v2, Quadlet user generator present).
- Plane's Podman Quadlets page turned out to be Commercial Edition only. Options weighed:
  Commercial free plan + Plane's installer (A), CE + our own Quadlets (B), CE +
  podman-compose (C). Chose B: native boot and restart, per-service memory caps,
  localhost binding we control, and the repo fully reproduces the deploy. Cost: we
  translate the compose file and re-check it on upgrades.
- Read CE v1.5.1 (released 2026-11-25) `docker-compose.yml` + `variables.env`; findings
  in `TODO.md` → T-PLANE-04 detail.

## 2026-11-26 (cont.) — Quadlets drafted (T-PLANE-04)
- Read the CE v1.5.1 image internals: the proxy's Caddyfile routes by service name
  (web/space/admin/live :3000, api :8000, plane-minio :9000). The api, worker and beat
  entrypoints wait for the db and for migrations themselves.
- Box checks: memory controller delegated to `hangar` (systemd 255); `envsubst` present.
- Drafted `deploy/` (Quadlets, `plane.target`, env example + templates, `install.sh`,
  `plane.sh`), `scripts/deploy.sh` and `docs/deploy.md`. Decisions: per-container
  `--memory` caps instead of systemd `MemoryMax=` (RabbitMQ sizes itself from the
  visible limit); per-service env files rendered with envsubst; Postgres
  max_connections 200; proxy on 127.0.0.1:8090 only.
- Gotcha: the Bash tool runs zsh, where unquoted `$var` doesn't word-split. It broke a
  multi-volume loop; fixed by hand.
- Not yet validated on the box and not committed; waiting on the operator's OK to run
  `scripts/deploy.sh`.
- Ran `scripts/deploy.sh` with the operator's OK. Three fixes along the way: the
  placeholder check matched the example's comment line; the env-var regex skipped names
  with digits (`AWS_S3_*`); macOS tar xattr warnings (now `--no-xattrs
  --no-mac-metadata`). Quadlet 4.9 accepted the migrator's `Type=oneshot`. The proxy
  publishes `127.0.0.1:8090:80`. All env files are 0600 with nothing unresolved.
  The only generator warning is the harmless missing `/etc/containers/systemd/users/1001`.
  Closed T-PLANE-04. Added the memory-cap tuning to T-PLANE-05's done criteria.
- First start (T-PLANE-05), with the operator's OK: pulled 10 images in 46 s (four
  services share plane-backend) and started `plane.target` in ~2 min. API and space
  answered ~35 s after the units went active (the api entrypoint runs
  register/configure/collectstatic first). All routes 200, `/uploads/` 403 (bucket
  present). Cold-start memory ~0.8 GB in total, no restarts; gateway untouched.
- The operator OK'd restarting the co-tenant gateway for that occasion only; a gateway
  restart or reboot still needs an OK each time (`docs/vps.md`).
- T-PLANE-06: the operator created the admin account (company "Hangar") and the
  workspace, and disabled public sign-up. Workspace slug in `CLAUDE.local.md`. In
  v1.5.1, API tokens live at Settings → Profile → API tokens
  (`/settings/profile/api-tokens/`).
- T-PLANE-07: token in the macOS keychain (`hangar-plane-api-key`). `scripts/plane-mcp.sh`
  wraps `uvx plane-mcp-server@0.3.7 stdio`. Registered at user scope (operator's choice:
  the pilot runs from another repo). The first connect timed out (30 s) while uvx
  downloaded; after warming, connected with 33 tools. REST check: `/api/v1/users/me/` 200.
- Created `.atlas/overview.md` (gitignored; slug `hangar`, visibility public, role_fit
  ic + ai-lead). One [NEEDS]: proof link after T-PLANE-08.
- Session closed 2026-11-26. Next: T-PLANE-08 in a fresh session (MCP tools load at
  start).

## 2026-11-28 — Smoke test passed; Tailscale started (T-PLANE-08)
- T-PLANE-08 passed: project `SMOKE`; SMOKE-1 created, updated and closed through the
  `plane` MCP tools (commit `660e0b7`). `docs/mcp.md` now notes `MCP_TIMEOUT` and the
  `/mcp` reconnect.
- Later session: the `plane` MCP server failed to connect at start (tunnel down). Nothing
  was changed. Confirmed for the record that Hangar uses Plane's official
  `plane-mcp-server` (local stdio), wrapped only by `scripts/plane-mcp.sh`.
- The operator started installing Tailscale to replace the SSH tunnel. Cut-over steps are
  in CLAUDE.md → Session State.
- Session closed 2026-11-28.

## 2026-11-28 (cont.) — Tailscale cut-over (T-PLANE-11); restart bug (T-PLANE-10)
- The operator joined the VPS to the tailnet and set up `tailscale serve` (HTTPS on the
  tailnet name → `127.0.0.1:8090`, tailnet only). So the proxy bind stays as it is.
- With the operator's OK: backed up `plane.env`, set `WEB_URL`/`APP_DOMAIN` to the tailnet
  origin and `CORS_ALLOWED_ORIGINS` to tailnet + `http://localhost:8090` (tunnel kept as
  fallback), re-ran `install.sh`. Gateway untouched.
- `plane.sh restart` didn't restart anything (containers still had their 11-26 start
  times and the old env). Restarted the 12 services by name instead → T-PLANE-10.
- Verified over the tailnet: UI routes, `/live/health` and CORS preflight (`/auth/sign-in/`)
  OK; REST with token 200. Operator logged in; a PNG attachment uploaded.
- A `.txt` attachment failed: 400 at the presign step, the `ATTACHMENT_MIME_TYPES` check
  (hardcoded in `plane/settings/common.py`; `text/plain` is listed, so the browser sent
  some other type; not captured). `.tar.gz` worked. Noted in `docs/mcp.md`; not pursued.
- MCP re-registered at user scope with `-e PLANE_BASE_URL=<tailnet URL>` (hostname kept
  in `CLAUDE.local.md`). Verified with the tunnel closed: stdio `project list` returned
  both projects.
- Open questions closed: **Tailscale on the VPS** (resolved: joined, `tag:vps`, grants
  allow only 22/443 to the VPS; VPS → Mac connections blocked, tested on one Mac) and
  **Keeping the tunnel up** (moot: Tailscale replaces it).
- The operator's other Mac suggested closing public SSH. Checked: SSH as `hangar` over the
  tailnet name works; sshd listens on all interfaces; three Mac SSH aliases still use the
  public IP. The tailnet grant for 22 doesn't affect public 22 (ufw / provider firewall do).
  Operator deferred it; plan recorded in TODO.md → Unscheduled.
- Session closed 2026-11-28 (after the cut-over). Commits `b468bab`, `42479e0`, pushed.

## 2026-12-12 — 429 after idle (T-PLANE-12)
- Two symptoms reported. (1) `DNS_PROBE_FINISHED_NXDOMAIN` for the tailnet name: Tailscale
  on the Mac was stopped (not set to launch at login, no VPN On Demand), so MagicDNS
  didn't resolve. Mac-side setting; left to the operator.
- (2) HTTP 429 on the workspace page after idle; the operator found that visiting
  `/god-mode/` "fixed" it. Cause: the `web` image (plane-frontend v1.5.1) runs its own Caddy
  with a per-client-IP `rate_limit` of 300 req/min. A cold SPA load fetches hundreds of
  `/assets` chunks and trips it. `/god-mode/` is served by `admin` (no limit), and by the
  time the operator went back, the 60 s window had reset. The outer `proxy` has no limit.
- Ruled out: mounting a full copy of the Caddyfile (drift on every upgrade, per the
  operator's concern). Chose an `Exec=` that strips only the `rate_limit` block from the
  image's own file with awk (brace counting), runs `caddy validate`, and falls back to the
  stock file. Considered and dropped: immutable `Cache-Control` on `/assets`.
- Deployed with the operator's OK: `scripts/deploy.sh`, restarted `plane-web.service`
  only. Verified: caddy runs `/tmp/Caddyfile`, 400-request burst all 200. Upgrade check
  added to `docs/deploy.md`. Commit `c13373d`.
- Session closed 2026-12-12.
