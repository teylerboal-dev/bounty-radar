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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-08T05:52:13.625Z` · Scanned **48** issues, blocked **5** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$200** | `Dhortune67/transact-contracts` | [#3 Critical: withdrawDispute resets deliveredAt — client raise/withdraw loop defe](https://github.com/Dhortune67/transact-contracts/issues/3) | 0 |
| 94 | **$500** | `itsxwang/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/itsxwang/cash-register/issues/1) | 5 |
| 92 | **$750** | `alfrexo95/bounty-bot` | [#76 💰 Bounty Seguro ($750): 💰 Bounty Seguro ($750): [Bounty] 💰 Bounty Seguro ](https://github.com/alfrexo95/bounty-bot/issues/76) | 3 |
| 92 | **$750** | `alfrexo95/bounty-bot` | [#75 💰 Bounty Seguro ($750): [Bounty] 💰 Bounty Seguro ($750): [Bounty] 💰 Bount](https://github.com/alfrexo95/bounty-bot/issues/75) | 3 |
| 92 | **$750** | `alfrexo95/bounty-bot` | [#69 💰 Bounty Seguro ($750): [Bounty] 💰 Bounty Seguro ($750): [Bounty] [Bounty](https://github.com/alfrexo95/bounty-bot/issues/69) | 3 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6443 [Bounty] `mcp parse response unable` — answer 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6443) | 2 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6441 [Bounty] `torrent` — answer 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6441) | 1 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6440 [Bounty] `file library torrent` — answer 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6440) | 1 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6439 [Bounty] `force qbittorrent` — answer 5 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6439) | 1 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6438 [Bounty] `failure specific` — answer 9 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6438) | 1 |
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
