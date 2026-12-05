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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-05T14:50:36.949Z` · Scanned **50** issues, blocked **0** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$500** | `itsxwang/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/itsxwang/cash-register/issues/1) | 1 |
| 100 | **$0.04** | `PhanKhoa95/oss-bot-trap-benchmark` | [#127 [Wave 12] fix(x402): guard whitespace-only idempotencyKey and integer micro-US](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/127) | 1 |
| 100 | **$0.035** | `PhanKhoa95/oss-bot-trap-benchmark` | [#128 [Wave 12] fix(x402): preserve boundAt=0 epoch in markTxConsumed and explicitRe](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/128) | 1 |
| 95 | **$0.05** | `PhanKhoa95/oss-bot-trap-benchmark` | [#131 [Wave 12] security(rbac): enforce server-side admin check and tenant isolation](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/131) | 5 |
| 95 | **$0.045** | `PhanKhoa95/oss-bot-trap-benchmark` | [#130 [Wave 12] fix(quant): enforce exact fee-on-input floor math and non-negative s](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/130) | 5 |
| 93 | Unpriced | `jarvismorphe/jarvis-patches` | [#147 My OldBoy! - GBC Emulator (com.fastemulator.gbc)](https://github.com/jarvismorphe/jarvis-patches/issues/147) | 0 |
| 93 | Unpriced | `freedom-winds/BountyScout` | [#1477 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1477) | 0 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#146 My Boy! - GBA Emulator (com.fastemulator.gba)](https://github.com/jarvismorphe/jarvis-patches/issues/146) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#149 MiXplorer Silver File Manager (com.mixplorer.silver)](https://github.com/jarvismorphe/jarvis-patches/issues/149) | 1 |
| 87 | Unpriced | `jarvismorphe/jarvis-patches` | [#435 Dead Cells (com.playdigious.deadcells.mobile)](https://github.com/jarvismorphe/jarvis-patches/issues/435) | 1 |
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
