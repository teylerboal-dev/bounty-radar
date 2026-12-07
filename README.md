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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-07T04:58:15.312Z` · Scanned **43** issues, blocked **4** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **5 USDC** | `Rohank143/BountyScout` | [#177 🎯 Bounty Alert: 14 New Opportunityies found](https://github.com/Rohank143/BountyScout/issues/177) | 0 |
| 100 | **5 USDC** | `dev-kp-eloper/BountyScout` | [#1835 🎯 Bounty Alert: 14 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1835) | 0 |
| 98 | **$10** | `auscaster/frantic-board` | [#615 Frantic bounty #154: Independent audit of a fast CSV parser (csv-reader-speed-](https://github.com/auscaster/frantic-board/issues/615) | 2 |
| 94 | **$500** | `itsxwang/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/itsxwang/cash-register/issues/1) | 5 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#119 🪙 [Web3] [Bounty] `association episode-file rescanseries se](https://github.com/alfrexo95/bounty-bot/issues/119) | 2 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#118 🪙 [Web3] [Bounty] `attributeerror blocks content either` — ](https://github.com/alfrexo95/bounty-bot/issues/118) | 2 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#115 🪙 [Web3] [Bounty] `existing migration preflight` — answer 2](https://github.com/alfrexo95/bounty-bot/issues/115) | 2 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#117 🪙 [Web3] [Bounty] `api distinguish qbittorrent web` — answe](https://github.com/alfrexo95/bounty-bot/issues/117) | 1 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#116 🪙 [Web3] [Bounty] `bind lxc media unprivileged` — answer 2 ](https://github.com/alfrexo95/bounty-bot/issues/116) | 1 |
| 79 | Unpriced | `Ikalus1988/MisakaNet` | [#6366 [Bounty] `api distinguish qbittorrent web` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6366) | 4 |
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
