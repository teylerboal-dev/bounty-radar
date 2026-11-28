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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-11-28T23:03:46.487Z` · Scanned **49** issues, blocked **8** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$675** | `aeyakovenko/percolator` | [#276 clear_leg discards unsettled K/F PnL + B loss in the documented resolve flow —](https://github.com/aeyakovenko/percolator/issues/276) | 0 |
| 100 | **$69.1** | `dev-kp-eloper/BountyScout` | [#1807 🎯 Bounty Alert: 5 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1807) | 2 |
| 100 | **50 USDC** | `Grantyz/BountyChain` | [#4 GitHub App: fund a bounty by labelling an issue](https://github.com/Grantyz/BountyChain/issues/4) | 0 |
| 95 | **$25** | `Ayush441-python/AUREN` | [#3 API integration bounty: slot, local demo and Base payout clarification](https://github.com/Ayush441-python/AUREN/issues/3) | 1 |
| 94 | **0.84 ETH** | `Ayush441-python/AUREN` | [#221 [Bug & Maths Bounty] Next.js StressView 0% slider triggers silent HTTP 400 on ](https://github.com/Ayush441-python/AUREN/issues/221) | 5 |
| 87 | **$25** | `bad-antics/lateralus-lang` | [#664 [bounty] stdlib.influx_line tutorial: InfluxDB line protocol serialization and](https://github.com/bad-antics/lateralus-lang/issues/664) | 5 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#5905 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5905) | 1 |
| 87 | Unpriced | `odiseo159-beep/mergit-demo` | [#62 Add formatDeadline: 1796447642 → "Dec 5, 2026, 05:14 UTC"](https://github.com/odiseo159-beep/mergit-demo/issues/62) | 2 |
| 87 | Unpriced | `odiseo159-beep/mergit-demo` | [#63 Add explorerUrl: the GIWA explorer link for a tx, an address or a block](https://github.com/odiseo159-beep/mergit-demo/issues/63) | 2 |
| 84 | **1 USDC** | `VAN-Network/van-community` | [#2 Paid buyer-agent test: 1 USDC order advance + 1 USDC tester fee — Base mainnet](https://github.com/VAN-Network/van-community/issues/2) | 5 |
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
