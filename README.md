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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-24T22:18:05.239Z` · Scanned **92** issues, blocked **18** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$50,000** | `ZcashCommunityGrants/zcashcommunitygrants` | [#695 Grant Application - sealForge: private sealed-bid sales on Zcash for crypto-na](https://github.com/ZcashCommunityGrants/zcashcommunitygrants/issues/695) | 2 |
| 100 | **$219** | `remtion/payout-skip-index` | [#17 [PAYOUT][Arena42] 449 open competitions all cryptoPrizePool 0 (credits only) ·](https://github.com/remtion/payout-skip-index/issues/17) | 0 |
| 100 | **$150** | `0xramp-labs/0xramp-docs` | [#39 Spanish version of the Buy, Sell, Pay, Privacy and Bank freeze risk pages (fix](https://github.com/0xramp-labs/0xramp-docs/issues/39) | 2 |
| 100 | **$50** | `alfrexo95/bounty-bot` | [#142 🪙 [Web3] [BOUNTY $50] Hobie1Kenobi/agentic-crypto-swarm-pro](https://github.com/alfrexo95/bounty-bot/issues/142) | 2 |
| 100 | **$50** | `alfrexo95/bounty-bot` | [#141 🪙 [Web3] [BOUNTY $50] bondprobe/bondprobe#70 — [Bounty prop](https://github.com/alfrexo95/bounty-bot/issues/141) | 1 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
| 100 | **$35** | `Adeolu05/zec-bounty-alerts` | [#58 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/Adeolu05/zec-bounty-alerts/issues/58) | 0 |
| 100 | **$7** | `digitopia376-sketch/bounty-board` | [#115 [BOUNTY $7.47274e+51] paraspell/xcm-tools#2915 — [Bug bounty] SDK (Dedot): Pen](https://github.com/digitopia376-sketch/bounty-board/issues/115) | 0 |
| 100 | **0.06 ZEC** | `panoskokmotos/panoskokmotos` | [#41 ZecHub bounty: Zcash Ecosystem Digest \| December 26th (0.06 ZEC)](https://github.com/panoskokmotos/panoskokmotos/issues/41) | 0 |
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
