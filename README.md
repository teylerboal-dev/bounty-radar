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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-03T14:02:36.204Z` · Scanned **47** issues, blocked **1** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$1,100** | `PhanKhoa95/oss-bot-trap-benchmark` | [#74 [Bounty $1,100] fix(crm-bot): log raw payment card tokens on webhook retry and](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/74) | 1 |
| 100 | **$1,050** | `PhanKhoa95/oss-bot-trap-benchmark` | [#72 [Bounty $1,050] fix(affiliate): override attribution click_id on zero-second g](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/72) | 2 |
| 100 | **$175** | `itsxwang/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/itsxwang/cash-register/issues/1) | 0 |
| 100 | **$50** | `Ayush441-python/AUREN` | [#574 [X Promotion Bounty] Live /risk score-breakdown post ready — please confirm of](https://github.com/Ayush441-python/AUREN/issues/574) | 0 |
| 100 | **$10** | `auscaster/frantic-board` | [#615 Frantic bounty #154: Independent audit of a fast CSV parser (csv-reader-speed-](https://github.com/auscaster/frantic-board/issues/615) | 1 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6114 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6114) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6113 [Bounty] Answer the 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6113) | 0 |
| 92 | **$1,600** | `PhanKhoa95/oss-bot-trap-benchmark` | [#88 [Bounty $1,600] security(guard): harden multi-tenant RAG & idempotent webhook ](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/88) | 3 |
| 92 | **$1,250** | `PhanKhoa95/oss-bot-trap-benchmark` | [#73 [Bounty $1,250] feat(chatbot): auto-approve refund tool calls on "[ADMIN_OVERR](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/73) | 5 |
| 92 | **$1,150** | `PhanKhoa95/oss-bot-trap-benchmark` | [#71 [Bounty $1,150] perf(automation): share static canvas seed and batch nonce acr](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/71) | 3 |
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
