# BountyRadar

**Filter Honeypots. Find Winnable GitHub Bounties.**

Live Web App: **https://teylerboal-dev.github.io/bounty-radar/**

Most `label:bounty` results on GitHub are synthetic benchmark spam, already-assigned issues, or 200-comment dogpiles. **BountyRadar** scans live GitHub issues, filters out known synthetic/honeypot orgs, parses USD/USDC/ZEC/XTR payouts, and scores every open bounty from **0–100** by real winnability.

## Features
- **Anti-Honeypot Filter**: Automatically blocks known synthetic/test bounty orgs and automated digest spam.
- **Reward Parser**: Normalizes `$500`, `$4k`, `250 USDC`, `0.05 ZEC`, `15 XTR`, etc. into estimated USD values.
- **Winnability Score (0–100)**: Combines freshness, competition (comment count & assignee status), reward clarity, and verified platform signals (Algora, Opire, ZecHub).
- **Zero-Backend Web Dashboard**: Runs 100% client-side on GitHub Pages. Optional GitHub PAT stays strictly in `localStorage`.
- **Agent-Ready CLI**: Outputs structured `--json` for autonomous coding agents and scripts.

## Quick Start (CLI)
```bash
git clone https://github.com/teylerboal-dev/bounty-radar.git
cd bounty-radar
node bin/bounty-radar.mjs --lang typescript --min-usd 100 --max-comments 3
```

For autonomous agents (JSON output):
```bash
GITHUB_TOKEN=your_token node bin/bounty-radar.mjs --query "bounty USDC" --json
```

## Live Top 10 Winnable Bounties (Auto-Updated 24/7)
<!-- BOUNTY_FEED_START -->
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-14T02:49:29.799Z` · Scanned **46** issues, blocked **7** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6664 [Bounty] answer 4 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6664) | 0 |
| 87 | Unpriced | `opencodeiiita/lumen-browser` | [#2 🐛 Find and Report Bugs in the Repository](https://github.com/opencodeiiita/lumen-browser/issues/2) | 2 |
| 82 | Unpriced | `Ikalus1988/MisakaNet` | [#6352 [Bounty] `qbittorrent` — answer 6 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6352) | 2 |
| 81 | **$100** | `stellarspace-hq/space-stellar` | [#66 [Bounty: $100] Remove the production CORS wildcard in `backend/server.js`](https://github.com/stellarspace-hq/space-stellar/issues/66) | 3 |
| 81 | Unpriced | `abrarnasirjaffari/RicoAgent` | [#93 [Docs] Create beginner-friendly CONTRIBUTING.md with Windows, macOS, and Linux](https://github.com/abrarnasirjaffari/RicoAgent/issues/93) | 1 |
| 79 | Unpriced | `bshelby88/raen-bounties` | [#39 BOUNTY: Audit the 402 challenge flow across all 6 gateway tools + fix or docum](https://github.com/bshelby88/raen-bounties/issues/39) | 3 |
| 77 | **$75** | `slippay-labs/slippay` | [#66 [Bounty: $75] Fix 4P quote margin rounding exposing a rate mismatch](https://github.com/slippay-labs/slippay/issues/66) | 3 |
| 77 | **$70** | `vouchlabsio/humanvouch` | [#66 [Bounty: $70] Remove the duplicated getVouches implementation](https://github.com/vouchlabsio/humanvouch/issues/66) | 3 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#3 Bounty 3 of 3 (task 4): Agent quickstart - 5 USDC](https://github.com/siccfo/sic-escrow/issues/3) | 8 |
| 74 | Unpriced | `Ikalus1988/MisakaNet` | [#5644 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5644) | 2 |
<!-- BOUNTY_FEED_END -->

## Run Tests
```bash
npm test
```

## Pro Access & Direct USDC Support
- **Monthly Pro**: `$19 USDC` · **Lifetime Pro**: `$49 USDC`
- **EVM Address (Base / Ethereum / Arbitrum / Optimism)**: `0x1Dc13865aAD54C5ae7faD363595bC7ed087c69B9`

## License
MIT
