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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-04T09:22:04.762Z` · Scanned **50** issues, blocked **2** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#435 Dead Cells (com.playdigious.deadcells.mobile)](https://github.com/jarvismorphe/jarvis-patches/issues/435) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#445 BuzzKill Notification Manager (com.samruston.buzzkill)](https://github.com/jarvismorphe/jarvis-patches/issues/445) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#491 USB Audio Player PRO (com.extreamsd.usbaudioplayerpro)](https://github.com/jarvismorphe/jarvis-patches/issues/491) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#525 KWGT Kustom Widget Pro Key (org.kustom.widget.pro)](https://github.com/jarvismorphe/jarvis-patches/issues/525) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#551 Geometry Dash (com.robtopx.geometryjump)](https://github.com/jarvismorphe/jarvis-patches/issues/551) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#570 Balatro (com.playstack.balatro.android)](https://github.com/jarvismorphe/jarvis-patches/issues/570) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#569 Slay the Spire (com.humble.SlayTheSpire)](https://github.com/jarvismorphe/jarvis-patches/issues/569) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#568 FL Studio Mobile (com.imageline.FLM)](https://github.com/jarvismorphe/jarvis-patches/issues/568) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#149 MiXplorer Silver File Manager (com.mixplorer.silver)](https://github.com/jarvismorphe/jarvis-patches/issues/149) | 1 |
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
