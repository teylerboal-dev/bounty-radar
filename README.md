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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-22T13:06:28.284Z` · Scanned **95** issues, blocked **11** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$150** | `kyegomez/swarms` | [#4578 [BOUNTY][Docs] Traditional Chinese (zh-TW) quickstart vertical — US$150 propos](https://github.com/kyegomez/swarms/issues/4578) | 2 |
| 100 | **$100** | `firecrawl/firecrawl` | [#6574 [BOUNTY][Docs] Traditional Chinese README (README.zh-TW.md) — US$100 proposal](https://github.com/firecrawl/firecrawl/issues/6574) | 0 |
| 100 | **$100** | `akash-network/website` | [#1492 [BOUNTY][Docs] Traditional Chinese (zh-TW) deployment getting-started guide — ](https://github.com/akash-network/website/issues/1492) | 0 |
| 100 | **98 USDC** | `vivirony955/ShopVerse` | [#18 Bounty proposal for shopverse-migrate — keep both variants with current Shopif](https://github.com/vivirony955/ShopVerse/issues/18) | 2 |
| 100 | **$50** | `D2-Xode/xode-wiki-site` | [#4 [Bounty Proposal] Vietnamese (VI) translation of XODE Wiki Introduction & Netw](https://github.com/D2-Xode/xode-wiki-site/issues/4) | 0 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1689 [BOUNTY][Docs] Vietnamese (vi) Prompt Writing & Quickstart Guide ($50)](https://github.com/NoFxAiOS/nofx/issues/1689) | 0 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `vivirony955/ShopVerse` | [#24 Bounty proposal: Vietnamese (vi) localization dictionary for storefront & cart](https://github.com/vivirony955/ShopVerse/issues/24) | 0 |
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
