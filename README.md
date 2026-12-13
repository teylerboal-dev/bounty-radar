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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-13T07:10:20.384Z` · Scanned **42** issues, blocked **2** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **15 USDC** | `freedom-winds/BountyScout` | [#1493 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1493) | 0 |
| 100 | **$0.005** | `bshelby88/raen-bounties` | [#38 BOUNTY: End-to-end wrapper for one paid gateway tool (contract analysis / NFT ](https://github.com/bshelby88/raen-bounties/issues/38) | 0 |
| 100 | **$0.005** | `bshelby88/raen-bounties` | [#37 BOUNTY: Python x402 client for the MCP gateway paid tools/call (EIP-3009 -> re](https://github.com/bshelby88/raen-bounties/issues/37) | 0 |
| 93 | Unpriced | `opencodeiiita/lumen-browser` | [#2 🐛 Find and Report Bugs in the Repository](https://github.com/opencodeiiita/lumen-browser/issues/2) | 0 |
| 93 | Unpriced | `alfrexo95/bounty-bot` | [#137 🪙 [Web3] BOUNTY: End-to-end wrapper for one paid gateway to](https://github.com/alfrexo95/bounty-bot/issues/137) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6600 [Bounty] `actual directory mounted path` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6600) | 0 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#136 🪙 [Web3] BOUNTY: Audit the 402 challenge flow across all 6 ](https://github.com/alfrexo95/bounty-bot/issues/136) | 1 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6625 [Bounty] `assistant installed python` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6625) | 2 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6624 [Bounty] `alpine directories linux skillevaluator` — answer 2 linked question(](https://github.com/Ikalus1988/MisakaNet/issues/6624) | 1 |
| 87 | Unpriced | `bshelby88/raen-bounties` | [#39 BOUNTY: Audit the 402 challenge flow across all 6 gateway tools + fix or docum](https://github.com/bshelby88/raen-bounties/issues/39) | 2 |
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
