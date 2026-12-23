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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-23T03:53:25.205Z` · Scanned **98** issues, blocked **7** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$300** | `digitopia376-sketch/bounty-board` | [#62 [BOUNTY $300] bad-antics/lateralus-lang#2089 — [bounty] wasm-playground-live](https://github.com/digitopia376-sketch/bounty-board/issues/62) | 1 |
| 100 | **$150** | `0xramp-labs/0xramp-docs` | [#39 Spanish version of the Buy, Sell, Pay, Privacy and Bank freeze risk pages (fix](https://github.com/0xramp-labs/0xramp-docs/issues/39) | 2 |
| 100 | **$60** | `chunxiaoxx/nautilus-compass` | [#71 [BOUNTY][Docs] Japanese (ja) README and quickstart for Nautilus Compass — US$6](https://github.com/chunxiaoxx/nautilus-compass/issues/71) | 0 |
| 100 | **$50** | `mallonepay/pay-per-token-llm-gateway` | [#135 [Bounty proposal] Spanish (es) contributor + quickstart guide — US$50 direct-U](https://github.com/mallonepay/pay-per-token-llm-gateway/issues/135) | 0 |
| 100 | **$50** | `AI-WorkDeck/aiworkdeck` | [#2519 [BOUNTY][Docs] Spanish (es) README (README.es.md) — US$50 proposal](https://github.com/AI-WorkDeck/aiworkdeck/issues/2519) | 0 |
| 100 | **$50** | `Roxonn-FutureTech/Roxonn-Platform` | [#126 [Bounty Proposal $50 USDC] Spanish contributor onboarding guide + docs consist](https://github.com/Roxonn-FutureTech/Roxonn-Platform/issues/126) | 0 |
| 100 | **$50** | `swcstudiospace/PumpDesk` | [#286 [Bounty Proposal] Spanish quickstart translation (docs/i18n/es) for #262 — US$](https://github.com/swcstudiospace/PumpDesk/issues/286) | 2 |
| 100 | **$50** | `Eskyee/agentbot-opensource` | [#335 [BOUNTY][Docs] Japanese (ja) README and deployment quickstart — US$50 proposal](https://github.com/Eskyee/agentbot-opensource/issues/335) | 0 |
| 100 | **$50** | `BankrBot/skills` | [#946 [BOUNTY][Docs] Japanese (ja) getting-started guide for Bankr Skills — US$50 pr](https://github.com/BankrBot/skills/issues/946) | 0 |
| 100 | **$50** | `sybil-solutions/local-ai-registry` | [#776 [Bounty proposal] Spanish (es) contributor guide for the recipe kit — would yo](https://github.com/sybil-solutions/local-ai-registry/issues/776) | 0 |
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
