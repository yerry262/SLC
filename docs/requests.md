# Requests and ideas

No open GitHub issues at the time of writing. The detailed migration backlog, with per-notebook status, is `MIGRATE.md`; this is the short list.

- **Staking calculator and investor calculator pages** (`ComingSoon` placeholders). Decide on a charting approach first (the repo uses Recharts).
- **APR (7d/31d/365d), ROI and CL-reward rates.** Blocked on either a beaconcha.in API key (phase 2, currently not planned) or a chain-data computation like the existing EL-tips script.
- **Full proposal history.** Needs Prysm's slashing-protection export (requires briefly stopping the live validator service) or beaconcha.in phase 2.
- **Per-person real numbers.** `MIGRATE.md` notes an open go/no-go conversation about sensitivity and where such numbers would live.
