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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-29T22:55:12.210Z` · Scanned **98** issues, blocked **7** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$200** | `dev-kp-eloper/BountyScout` | [#1894 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1894) | 0 |
| 100 | **$200** | `freedom-winds/BountyScout` | [#1543 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1543) | 0 |
| 100 | **$90** | `Rohank143/BountyScout` | [#248 🎯 Bounty Alert: 12 New Opportunityies found](https://github.com/Rohank143/BountyScout/issues/248) | 0 |
| 100 | **$50** | `gundarev/BountyScout` | [#18 🎯 Bounty Alert: 11 New Opportunityies found](https://github.com/gundarev/BountyScout/issues/18) | 0 |
| 100 | **$50** | `freedom-winds/BountyScout` | [#1558 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1558) | 0 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1852 [BOUNTY][Small Feature] .env safety pre-flight checker (scripts/check_env_safe](https://github.com/NoFxAiOS/nofx/issues/1852) | 2 |
| 100 | **$50** | `freedom-winds/BountyScout` | [#1557 🎯 Bounty Alert: 13 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1557) | 0 |
| 100 | **0.25 SOL** | `gundarev/BountyScout` | [#12 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/gundarev/BountyScout/issues/12) | 0 |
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
