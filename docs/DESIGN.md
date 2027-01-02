# Design

## Overview

SLC is a dashboard for the Ethereum validators run on the home node: earnings, tips, uptime, proposed blocks, attestation performance and wallet balances. It is a static React + TypeScript + Vite site on GitHub Pages (https://yerry262.github.io/SLC) that reads JSON snapshots committed to the repo. It replaces the older notebook-based `SLC-DASHBOARD-2024` (mapping in `MIGRATE.md`).

## Goals

- Show fleet summary, per-validator earnings and performance, proposed blocks and wallets at a glance.
- No live backend and no secrets in the browser bundle: the frontend never calls an API directly.
- Keep data fresh without paid APIs or a self-hosted Actions runner.

## Non-goals

- No Railway service for this repo (explicit in `CLAUDE.md`).
- Staking-calculator and investor-calculator pages are placeholders (`ComingSoon`).
- Migrating the fetch step to the beaconcha.in API is only a possible phase 2 and is deliberately not planned while the node-local pipeline works.

## Components

| Part | Where | Role |
|---|---|---|
| Frontend | `frontend/src` | Hash routing (`routing/useHashRoute.ts`, `routes.tsx`); pages Dashboard, Our Mission, Our Rewards, Our Blocks, Wallets; panels `FleetSummary`, `EarningsPanel`, `PerformancePanel`; Recharts for charts |
| Snapshots | `frontend/src/data/*.json` (`fleet`, `earnings`, `performance`, `blocks`, `wallets`, `price`, `rewards`) | Imported directly by the frontend; types in `frontend/src/types.ts` |
| Fetch scripts | `scripts/fetch_<name>.py`, `scripts/refresh_data.sh` | Generate each snapshot from the node's Geth/Prysm RPC; `refresh_data.sh` runs them in order, commits and pushes |
| Refresh timer | systemd `slc-data-refresh.timer` on the ethereum node | Runs `refresh_data.sh` every 6h against `localhost`, pushes to `main` with a repo-scoped deploy key |
| Deploy | `.github/workflows/deploy.yml` | Rebuilds Pages on every push to `main` |

## Data flow

node RPC -> `scripts/fetch_*.py` -> `frontend/src/data/*.json` -> commit to `main` (automated) -> `deploy.yml` -> static site reads the JSON at runtime.

## Cross-cutting

- Automated snapshot commits to `main` are a deliberate exception to the PR workflow; do not commit regenerated data by hand.
- CI (`ci.yml`) runs `npm run lint`, `npm run type-check` and `npm run build`.
- Dev server is pinned to port 5173 and preview to 4173 (`strictPort`).
