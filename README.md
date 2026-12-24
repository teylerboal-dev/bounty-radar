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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-24T03:56:48.978Z` · Scanned **95** issues, blocked **8** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$150** | `0xramp-labs/0xramp-docs` | [#39 Spanish version of the Buy, Sell, Pay, Privacy and Bank freeze risk pages (fix](https://github.com/0xramp-labs/0xramp-docs/issues/39) | 2 |
| 100 | **$75** | `vivirony955/ShopVerse` | [#49 Bounty proposal: Philippines region pack (`shopverse-philippines`) — VAT TaxSt](https://github.com/vivirony955/ShopVerse/issues/49) | 0 |
| 100 | **$75** | `vivirony955/ShopVerse` | [#48 Bounty proposal: Simplified Chinese README (README.zh-CN.md) — $75](https://github.com/vivirony955/ShopVerse/issues/48) | 0 |
| 100 | **$50** | `Directcode2/floky-board` | [#116 [BOUNTY $50] alfrexo95/bounty-bot#142 — 🪙 [Web3] [BOUNTY $50] Hobie1Kenobi/ag](https://github.com/Directcode2/floky-board/issues/116) | 1 |
| 100 | **$50** | `alfrexo95/bounty-bot` | [#142 🪙 [Web3] [BOUNTY $50] Hobie1Kenobi/agentic-crypto-swarm-pro](https://github.com/alfrexo95/bounty-bot/issues/142) | 0 |
| 100 | **$50** | `Directcode2/floky-board` | [#117 [BOUNTY $50] alfrexo95/bounty-bot#141 — 🪙 [Web3] [BOUNTY $50] bondprobe/bondp](https://github.com/Directcode2/floky-board/issues/117) | 1 |
| 100 | **$50** | `alfrexo95/bounty-bot` | [#141 🪙 [Web3] [BOUNTY $50] bondprobe/bondprobe#70 — [Bounty prop](https://github.com/alfrexo95/bounty-bot/issues/141) | 0 |
| 100 | **$50** | `sybil-solutions/local-ai-registry` | [#788 [Bounty Proposal][Docs] Simplified Chinese README (README.zh-CN.md) — $50](https://github.com/sybil-solutions/local-ai-registry/issues/788) | 2 |
| 100 | **50 USDC** | `Arrow-air/website` | [#280 [Bounty Proposal][Content] Simplified Chinese (zh-CN) Guides — 50 USDC](https://github.com/Arrow-air/website/issues/280) | 0 |
| 100 | **$50** | `mallonepay/pay-per-token-llm-gateway` | [#136 [Bounty proposal] Simplified Chinese (zh-CN) quickstart + contributor guide — ](https://github.com/mallonepay/pay-per-token-llm-gateway/issues/136) | 0 |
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
