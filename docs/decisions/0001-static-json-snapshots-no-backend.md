# 0001. Static JSON snapshots, no live backend

- **Status:** accepted

## Context

The data comes from the home node's Geth and Prysm RPC, which is LAN-only. Calling any keyed API from the browser would ship a secret in the bundle.

## Decision

Python scripts generate JSON snapshots that are committed to `frontend/src/data/` and imported by the frontend. The browser never calls an API. No Railway service is used.

## Consequences

- No runtime secrets or server to operate; the site is as fresh as the last refresh (every 6h).
- Page content is limited to what the snapshot scripts compute; some old-dashboard features (APR, ROI, CL-reward rates, full proposal history) are blocked on data sources (see `MIGRATE.md`).
