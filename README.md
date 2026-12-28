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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-28T14:59:40.698Z` · Scanned **97** issues, blocked **8** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$250** | `Bx1-dev/bounty-board` | [#181 [BOUNTY $250] bad-antics/lateralus-lang#3242 — [bounty] benchmark-ingest](https://github.com/Bx1-dev/bounty-board/issues/181) | 2 |
| 100 | **$200** | `dev-kp-eloper/BountyScout` | [#1894 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1894) | 0 |
| 100 | **$200** | `freedom-winds/BountyScout` | [#1543 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1543) | 0 |
| 100 | **$100** | `Bx1-dev/bounty-board` | [#186 [BOUNTY $100] yuzzihe/tongxin-hotel-lock-integration#6 — [$50 bounty] Kamra + ](https://github.com/Bx1-dev/bounty-board/issues/186) | 0 |
| 100 | **$50** | `browser-use/browser-use` | [#6870 [Bounty Proposal][Docs] Japanese (ja) README (README.ja.md) — $50 USDC fixed](https://github.com/browser-use/browser-use/issues/6870) | 0 |
| 100 | **50 USDC** | `Arrow-air/website` | [#334 [Bounty Proposal][Content] Simplified Chinese (zh-CN) remaining Community page](https://github.com/Arrow-air/website/issues/334) | 0 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
| 100 | **$35** | `Adeolu05/zec-bounty-alerts` | [#58 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/Adeolu05/zec-bounty-alerts/issues/58) | 0 |
| 100 | **$25** | `Bx1-dev/bounty-board` | [#190 [BOUNTY $25] bad-antics/lateralus-lang#3275 — [bounty] Python port — detect re](https://github.com/Bx1-dev/bounty-board/issues/190) | 0 |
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
