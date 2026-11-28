# Plane MCP server for Claude Code (Mac)

Coding agents reach Plane through the official `plane-mcp-server`, run locally in
stdio mode and pointed at the self-hosted instance over Tailscale (the SSH tunnel is the
fallback). Hosted MCP and
OAuth can't reach a private Community Edition instance, so this uses an API token.

## Prerequisites
- `uv` (provides `uvx`); the server needs Python 3.11+ (uvx fetches one if needed).
- The Mac is on the operator's tailnet. The VPS serves Plane at
  `https://<vps>.<tailnet>.ts.net` (`tailscale serve` → `127.0.0.1:8090`; tailnet only).
  Fallback: SSH alias `hangar-tunnel` (forwards `localhost:8090`); see [vps.md](vps.md).
- A Plane API token: **Settings → Profile → API tokens**
  (`<origin>/settings/profile/api-tokens/`).

## Setup (once per Mac)
```sh
# 1. Store the token in the macOS keychain (prompts; never in shell history)
security add-generic-password -a "$USER" -s hangar-plane-api-key -w

# 2. Register the server at user scope (available in every repo)
claude mcp add plane --scope user -e PLANE_WORKSPACE_SLUG=<workspace-slug> \
  -e PLANE_BASE_URL=https://<vps>.<tailnet>.ts.net \
  -- <path-to-hangar>/scripts/plane-mcp.sh

# 3. Check
claude mcp get plane        # Status: ✔ Connected
```

[`scripts/plane-mcp.sh`](../scripts/plane-mcp.sh) reads the token from the keychain,
uses `PLANE_BASE_URL` from the MCP config (default `http://localhost:8090`, the tunnel), and runs `uvx plane-mcp-server@0.3.7 stdio`
(pinned; bump deliberately). No secret is written to any config file.

## Notes
- **Tailscale must be up** on the Mac whenever an agent uses Plane (or, with the tunnel
  fallback, the tunnel). Claude Code loads MCP servers at session start; after a network
  change use `/mcp` → `plane` → Reconnect.
- **First run is slow** (~40 s): uvx downloads the package. This can exceed Claude
  Code's 30 s connect timeout once; run `claude mcp get plane` again after the cache warms.
  The operator's Macs set `"env": {"MCP_TIMEOUT": "60000"}` in `~/.claude/settings.json`
  to give it 60 s. Mid-session recovery: `/mcp` → `plane` → Reconnect.
- v0.3.7 advertises 33 tools for the workspace.
- Revoke or rotate: delete the token in Plane, then
  `security delete-generic-password -s hangar-plane-api-key` and re-add.
- **Attachments:** Plane accepts only MIME types on its hardcoded `ATTACHMENT_MIME_TYPES`
  list (`plane/settings/common.py`), checked against the type the browser reports. A `.txt`
  upload was refused with a 400 in testing (2026-11-28), although `text/plain` is listed;
  the exact type the browser sent wasn't captured. Images work; workaround: attach a
  `.tar.gz` or `.zip`.
