# Hangar — Project Context for Claude Code

> **File roles:** CLAUDE.md (this file) = project context. `TODO.md` = the task register.
> `docs/requirements.md` = the spec. `CLAUDE.local.md` = internal specifics (gitignored).

## User
The operator: a solo developer who runs several software projects with coding agents
(Claude Code) and already hosts services on a personal VPS. They are comfortable with
Podman, SSH and self-hosting. Committed files never name the user or their employer:
both live in `CLAUDE.local.md`, so this file reads correctly in any teammate's session.

## This Project
Hangar self-hosts **Plane**, the open-source Jira/Linear alternative, on the operator's
VPS. It becomes the requirements and work-tracking backbone for real software projects.
Each software project gets its own Plane project. Coding agents read and write work
items through Plane's MCP server, replacing ad-hoc `todos.md` files. It's private and
single-user, and self-hosted to avoid licence costs.

- **Full requirements:** [docs/requirements.md](docs/requirements.md)
- **Task register:** [TODO.md](TODO.md) is the only durable task list. Read it before
  planning any work.
- **Internal details:** `CLAUDE.local.md`. It's gitignored; read it every session. It
  holds the user's name, the VPS provider and host, the backup provider, internal
  project names and credential workflows.

## Input / Output
- **Input:** Plane's official container images and install assets; operator-supplied
  config (`plane.env` values, secrets kept out of the repo).
- **Output:** a running Plane instance on the VPS; the deployment config that
  reproduces it (Quadlet units, env template, scripts) in this repo;
  a documented MCP client setup that coding agents use from the operator's Macs.

## Interface
- Plane web UI, reached privately over the operator's tailnet (`tailscale serve`, HTTPS on
  the tailnet name; SSH tunnel as fallback). No public domain.
- Plane MCP server (`scripts/plane-mcp.sh` → `uvx plane-mcp-server@0.3.7 stdio`, user-scope
  in Claude Code on each Mac), pointed at the tailnet URL. Setup: [docs/mcp.md](docs/mcp.md).
- Plane REST API (`x-api-key` header) and webhooks, if needed later.

## Key Integrations
- Plane Community Edition (self-hosted), Plane MCP server, Plane REST API
- Podman on Linux (rootless where Plane allows; natively, with no podman machine VM)
- Tailscale (UI and MCP access); SSH (admin, tunnel fallback)
- Offsite S3-compatible storage for backups (later; provider in `CLAUDE.local.md`)

## Tech / Tooling
- **Runtime:** rootless Podman 4.9.3 on the VPS, under a dedicated `hangar` user. No Docker, no native install. **Standalone:** no
  dependency on the operator's separate Podman tooling project (see `CLAUDE.local.md`).
- **Orchestration:** systemd **Quadlets**, written in this repo by translating Plane
  Community Edition's release `docker-compose.yml` (decided in T-PLANE-02). Plane's own
  Quadlets installer is Commercial Edition only; don't use it. VPS layout and
  constraints: [docs/vps.md](docs/vps.md).
- **Repo content:** deployment config and shell scripts, plus docs. No application
  code or language toolchain yet. If a helper script grows beyond shell, Python uses
  pyenv + uv (never venv/Poetry/Conda/Pipenv).
- **MCP server prerequisite on the Macs:** `uv` (for `uvx`), Python 3.11+.

## How to Work With This User
- Be direct and concise; give a recommendation, not a survey.
- Ask rather than assume when something material is ambiguous.
- Confirm before anything that touches the VPS (deploys, restarts, deletes) or creates
  remote artifacts.
- Pilot first, automate later: don't build cross-project automation until the pilot
  proves the workflow.

## Environment
First started: CLI
Date: 2026-11-25

---

## Tracks

> A **track** is a distinct workstream with its own objective. Work items live in
> `TODO.md`, with IDs `T-<SLUG>-<nn>`. Slugs are permanent.

### Track 1 — Plane deployment (PLANE)
- **Objective:** Plane running under standalone Podman on the VPS. You can reach it
  privately over Tailscale (SSH tunnel as fallback), and Claude Code on a Mac can read and write work items
  through the Plane MCP server.
- **Status:** In progress. Plane running, MCP smoke test passed (T-PLANE-08), access on
  Tailscale (T-PLANE-11), 429 rate limit removed (T-PLANE-12). Open: memory-cap tuning (T-PLANE-05), `plane.sh restart` bug (T-PLANE-10).
- **Depends on:** Nothing; this is the first track.

**Further tracks:** None yet. Add each as `### Track N — [Name] ([SLUG])` with the same
three fields and a matching section in `TODO.md`. State whether it **may depend on an
existing track** or **must stand alone**.

---

## Session State

> Forward-looking operating context only. Backward-looking archaeology lives in
> `docs/session-state.md`. Task state lives in `TODO.md`.

**Last:** T-PLANE-01–04, 06–09, 11 and 12 closed. Plane CE v1.5.1 runs on the box under the
`hangar` user (rootless Podman 4.9.3). Since 2026-11-28, access is over Tailscale:
`tailscale serve` → `127.0.0.1:8090`, and the `plane` MCP server (user scope) uses the tailnet URL
(specifics in `CLAUDE.local.md`). The VPS is `tag:vps`, and it can't reach the
operator's devices. Secrets live in `~hangar/hangar/plane.env`. On 2026-12-12 the `web`
container's built-in 300 req/min limit, which caused HTTP 429s after idle, was stripped at
start (T-PLANE-12).

**Next session — pick up here:**
1. Cold start: re-read CLAUDE.md and CLAUDE.local.md.
2. Finish T-PLANE-05's memory-cap tuning (the stack has now been used).
3. The pilot-project question (TODO.md §3), then promote a pilot track.
4. T-PLANE-10 (`plane.sh restart`), low priority. Until it's fixed, use the
   service-by-name restart in `docs/deploy.md`.
5. Refresh `.atlas/overview.md` (gitignored) when work lands.

Deferred by the operator: closing public SSH (plan in TODO.md → Unscheduled). Don't start
it unless asked.

**Continuity reminders:**
- Plane's official scripts (`setup.sh`, prime-cli) assume Docker, and Plane's Quadlets
  method is Commercial Edition. Translate the CE compose file; don't run either.
- `WEB_URL` in `plane.env` must match the browser's exact origin (the tailnet `https://`
  URL), and `CORS_ALLOWED_ORIGINS` must list it, or the UI breaks.
- `plane.sh restart` doesn't restart the services (T-PLANE-10). Check with container start times.
- After a Plane upgrade, check the `web` rate-limit patch still applies (step 4 of
  Upgrading in `docs/deploy.md`).
- NXDOMAIN for the tailnet name means Tailscale is stopped on that Mac, not a Plane fault.
- On Community Edition, the hosted MCP server and OAuth can't reach a private instance.
  Use local stdio with an API token.

**Session continuity:** Next session is a cold start. Re-read CLAUDE.md before doing
anything. Sessions are never re-entered. End-of-session updates cover three layers: this
brief, `docs/session-state.md`, and `TODO.md`.
