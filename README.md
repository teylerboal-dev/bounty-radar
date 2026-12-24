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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-24T12:55:05.193Z` · Scanned **93** issues, blocked **12** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$200** | `Dhortune67/transact-contracts` | [#10 Second-pass review — 10 minor findings (6 Low, 4 Informational), with runnable](https://github.com/Dhortune67/transact-contracts/issues/10) | 0 |
| 100 | **$150** | `0xramp-labs/0xramp-docs` | [#39 Spanish version of the Buy, Sell, Pay, Privacy and Bank freeze risk pages (fix](https://github.com/0xramp-labs/0xramp-docs/issues/39) | 2 |
| 100 | **$125** | `digitopia376-sketch/bounty-board` | [#113 [BOUNTY $125] NoFxAiOS/nofx#1766 — [BOUNTY CLAIM] Docs proposal: English AI mo](https://github.com/digitopia376-sketch/bounty-board/issues/113) | 0 |
| 100 | **$125** | `NoFxAiOS/nofx` | [#1766 [BOUNTY CLAIM] Docs proposal: English AI model & Claw402 cost-control guide (d](https://github.com/NoFxAiOS/nofx/issues/1766) | 1 |
| 100 | **$100** | `digitopia376-sketch/bounty-board` | [#112 [BOUNTY $100] paraspell/xcm-tools#2895 — [Bug bounty] Swap auto-select reinter](https://github.com/digitopia376-sketch/bounty-board/issues/112) | 0 |
| 100 | **$50** | `Hobie1Kenobi/agentic-crypto-swarm-prototype` | [#45 [BOUNTY][Docs] 日本語 (ja) MCP連携ガイド — x402/Base USDC クイックスタート（$50提案）](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/issues/45) | 1 |
| 100 | **$50** | `catpuppyapp/PuppyGit` | [#158 Proposal: Brazilian Portuguese (pt-BR) strings.xml translation, fixed US$50](https://github.com/catpuppyapp/PuppyGit/issues/158) | 0 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
| 100 | **$35** | `Adeolu05/zec-bounty-alerts` | [#58 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/Adeolu05/zec-bounty-alerts/issues/58) | 0 |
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
