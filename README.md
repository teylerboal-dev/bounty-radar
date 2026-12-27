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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-27T03:12:28.183Z` · Scanned **88** issues, blocked **14** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$200** | `dev-kp-eloper/BountyScout` | [#1894 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1894) | 0 |
| 100 | **$200** | `freedom-winds/BountyScout` | [#1543 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1543) | 0 |
| 100 | **$60** | `ZecHub/zechub` | [#3230 Proposal: wiki external link census with raw dataset and fix PRs (US$60 in shi](https://github.com/ZecHub/zechub/issues/3230) | 1 |
| 100 | **$50** | `vivirony955/ShopVerse` | [#66 Bounty proposal: Arabic (ar) localization dictionary for storefront & cart plu](https://github.com/vivirony955/ShopVerse/issues/66) | 0 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **40 USDC** | `Arrow-air/website` | [#298 [Bounty Proposal][Content] Thai (th) contributor guide: What are Bounties + Ho](https://github.com/Arrow-air/website/issues/298) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
| 100 | **$35** | `Adeolu05/zec-bounty-alerts` | [#58 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/Adeolu05/zec-bounty-alerts/issues/58) | 0 |
| 100 | **$25** | `Bx1-dev/bounty-board` | [#155 [BOUNTY $25] bad-antics/lateralus-lang#3037 — [bounty] Python port — raster co](https://github.com/Bx1-dev/bounty-board/issues/155) | 0 |
| 100 | **$25** | `josedab/chronicle` | [#132 Proposal: Korean README (README.ko.md) translation ($25)](https://github.com/josedab/chronicle/issues/132) | 1 |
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
