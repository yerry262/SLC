# Requirements

## Functional

- [x] Dashboard with fleet summary (total balance with base stake, consensus rewards and EL tips breakdown) and a validator table.
- [x] Earnings panel: per-validator fee recipient, builder status, confirmed tips in the scan window, methodology notes.
- [x] Performance panel: attestation participation and reward effectiveness, last-vote correctness, inactivity scores, confirmed proposals.
- [x] Our Rewards page: per-validator ROI and annualized reward rate.
- [x] Our Blocks page: blocks the validators proposed.
- [x] Wallets page: liquid balances of the fee-recipient and deployer wallets.
- [x] Our Mission page.
- [ ] Staking calculator and investor calculator (placeholders).
- [ ] APR 7d/31d/365d and CL-reward figures beyond the current rewards page (see `MIGRATE.md`).
- [ ] Full historical block-proposal data (only a recent scan window today).

## Non-functional

- [x] No secret or API key reaches the client bundle; no runtime API calls.
- [x] Data refreshed every 6h by the node timer, without a paid API.
- [x] `npm run lint`, `npm run type-check`, `npm run build` pass (CI).
- [x] Deploys to GitHub Pages on every push to `main`.
- [ ] Automated tests: none documented.
