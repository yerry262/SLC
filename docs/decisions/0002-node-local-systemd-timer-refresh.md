# 0002. Refresh data with a systemd timer on the node, not a self-hosted runner

- **Status:** accepted (resolved 2026-07-22)

## Context

GitHub-hosted runners (`ubuntu-latest`) cannot reach the node's RPC, which is not exposed publicly.

## Decision

A systemd timer on the ethereum node (`slc-data-refresh.timer`, every 6h) runs `scripts/refresh_data.sh` with `NODE_IP=localhost`. It commits the refreshed JSON and pushes to `main` using a repo-scoped write deploy key; the normal `deploy.yml` then builds Pages on `ubuntu-latest`.

## Consequences

- No runner daemon, no Railway, no paid APIs.
- `main` receives automated "data: automated snapshot refresh" commits, a documented exception to the PR workflow.
- If the node is offline, the data goes stale but the site keeps working.
