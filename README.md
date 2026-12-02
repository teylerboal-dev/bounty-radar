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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-02T09:40:03.508Z` · Scanned **48** issues, blocked **2** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$100,000** | `Ayush441-python/AUREN` | [#531 [Maths Bounty] Rebalance returns a 14% cash target despite its 15% USDC floor](https://github.com/Ayush441-python/AUREN/issues/531) | 0 |
| 95 | **50 USDC** | `Grantyz/BountyChain` | [#4 GitHub App: fund a bounty by labelling an issue](https://github.com/Grantyz/BountyChain/issues/4) | 1 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6115 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6115) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6113 [Bounty] Answer the 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6113) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6114 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6114) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6032 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6032) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6033 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6033) | 0 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#5984 [Bounty] Answer the 4 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5984) | 2 |
| 87 | Unpriced | `SPLURT-Station/S.P.L.U.R.T-tg` | [#1440 [BOUNTY] Suggestion #1341](https://github.com/SPLURT-Station/S.P.L.U.R.T-tg/issues/1440) | 2 |
| 87 | Unpriced | `SPLURT-Station/S.P.L.U.R.T-tg` | [#1439 [BOUNTY] Suggestion #1331](https://github.com/SPLURT-Station/S.P.L.U.R.T-tg/issues/1439) | 2 |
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
