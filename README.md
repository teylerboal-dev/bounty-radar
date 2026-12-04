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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-04T20:00:14.763Z` · Scanned **45** issues, blocked **7** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 93 | **$25** | `alfrexo95/bounty-bot` | [#87 🪙 [Web3] [$25 USDC Bounty] Chain-Feed Control-Plane Mismatc](https://github.com/alfrexo95/bounty-bot/issues/87) | 1 |
| 93 | Unpriced | `Rohank143/BountyScout` | [#169 🎯 Bounty Alert: 15 New Opportunityies found](https://github.com/Rohank143/BountyScout/issues/169) | 0 |
| 92 | **0.75 USDC** | `neilkpatel/whatagentsbuy` | [#21 Seller submission: NovaCraft Studio research kit on Subnano](https://github.com/neilkpatel/whatagentsbuy/issues/21) | 1 |
| 89 | **$420** | `theselfish/SlopStation13` | [#40 [BOUNTY][$420][ADD] P. Diddy Lube](https://github.com/theselfish/SlopStation13/issues/40) | 3 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6211 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6211) | 2 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6212 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6212) | 2 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#525 KWGT Kustom Widget Pro Key (org.kustom.widget.pro)](https://github.com/jarvismorphe/jarvis-patches/issues/525) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#551 Geometry Dash (com.robtopx.geometryjump)](https://github.com/jarvismorphe/jarvis-patches/issues/551) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#570 Balatro (com.playstack.balatro.android)](https://github.com/jarvismorphe/jarvis-patches/issues/570) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#147 My OldBoy! - GBC Emulator (com.fastemulator.gbc)](https://github.com/jarvismorphe/jarvis-patches/issues/147) | 1 |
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
