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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-11T04:56:09.401Z` · Scanned **42** issues, blocked **1** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$3,000** | `alfrexo95/bounty-bot` | [#132 🪙 [Web3] [Bounty $3000] Fix ttnn.linear fused-bias reads fo](https://github.com/alfrexo95/bounty-bot/issues/132) | 3 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6599 [Bounty] answer 4 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6599) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6600 [Bounty] `actual directory mounted path` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6600) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6592 [Bounty] `argument list missing syntax` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6592) | 0 |
| 93 | Unpriced | `alfrexo95/bounty-bot` | [#128 🪙 [Web3] [Bounty] `check openssh pinned` — answer 2 linked ](https://github.com/alfrexo95/bounty-bot/issues/128) | 0 |
| 93 | Unpriced | `alfrexo95/bounty-bot` | [#127 🪙 [Web3] [Bounty] `assistant home installed` — answer 2 lin](https://github.com/alfrexo95/bounty-bot/issues/127) | 0 |
| 93 | Unpriced | `alfrexo95/bounty-bot` | [#129 🪙 [Web3] [Bounty] `missing parsererror powershell` — answer](https://github.com/alfrexo95/bounty-bot/issues/129) | 0 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6539 [Bounty] `mount volume` — answer 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6539) | 1 |
| 82 | Unpriced | `Ikalus1988/MisakaNet` | [#6352 [Bounty] `qbittorrent` — answer 6 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6352) | 2 |
| 82 | Unpriced | `hanzoai/base` | [#56 [Intern] SQLCipher/age-encrypted WAL crash-recovery stress test](https://github.com/hanzoai/base/issues/56) | 2 |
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
