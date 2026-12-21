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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-21T23:53:08.147Z` · Scanned **93** issues, blocked **7** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$50,000** | `ZcashCommunityGrants/zcashcommunitygrants` | [#687 Zcash Ghana 2027](https://github.com/ZcashCommunityGrants/zcashcommunitygrants/issues/687) | 2 |
| 100 | **$100** | `NoFxAiOS/nofx` | [#1657 [BOUNTY][Docs] Refresh Getting Started (EN + zh-CN): fix broken quick-start co](https://github.com/NoFxAiOS/nofx/issues/1657) | 1 |
| 100 | **$50** | `freedom-winds/BountyScout` | [#1523 🎯 Bounty Alert: 13 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1523) | 0 |
| 100 | **50 USDC** | `NoFxAiOS/nofx` | [#1625 [BOUNTY CLAIM] Give contributors working API and database entry points in the ](https://github.com/NoFxAiOS/nofx/issues/1625) | 2 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1636 [BOUNTY CLAIM] Harden web indicators against short and flat kline series (EMA/](https://github.com/NoFxAiOS/nofx/issues/1636) | 1 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
| 100 | **$35** | `Adeolu05/zec-bounty-alerts` | [#58 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/Adeolu05/zec-bounty-alerts/issues/58) | 0 |
| 100 | **0.3 ZEC** | `ZecHub/zec-bounties` | [#828 Bounty proposal: Memo Inspector + Unified Address Builder tabs for zechub.wiki](https://github.com/ZecHub/zec-bounties/issues/828) | 0 |
| 100 | **$5** | `dev-kp-eloper/BountyScout` | [#1874 🎯 Bounty Alert: 13 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1874) | 0 |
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
