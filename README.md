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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-25T03:42:45.615Z` · Scanned **98** issues, blocked **16** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$150** | `0xramp-labs/0xramp-docs` | [#39 Spanish version of the Buy, Sell, Pay, Privacy and Bank freeze risk pages (fix](https://github.com/0xramp-labs/0xramp-docs/issues/39) | 2 |
| 100 | **$120** | `makeplane/plane` | [#10930 [Bounty Proposal][i18n] Thai (th) language pack — $120](https://github.com/makeplane/plane/issues/10930) | 0 |
| 100 | **$100** | `langflow-ai/langflow` | [#17306 [Bounty Proposal][i18n] Vietnamese (vi) language pack — $100](https://github.com/langflow-ai/langflow/issues/17306) | 0 |
| 100 | **$100** | `NoFxAiOS/nofx` | [#1758 [BOUNTY][Docs] Original zh-CN guide: log redaction & reproducible issue report](https://github.com/NoFxAiOS/nofx/issues/1758) | 2 |
| 100 | **$100** | `vivirony955/ShopVerse` | [#54 Bounty proposal: Canada region pack (`shopverse-ca`) — GST/HST/PST/QST TaxStra](https://github.com/vivirony955/ShopVerse/issues/54) | 0 |
| 100 | **$75** | `firecrawl/firecrawl` | [#6648 [Bounty Proposal][Docs] Vietnamese (vi) README translation — US$75](https://github.com/firecrawl/firecrawl/issues/6648) | 1 |
| 100 | **$50** | `alfrexo95/bounty-bot` | [#142 🪙 [Web3] [BOUNTY $50] Hobie1Kenobi/agentic-crypto-swarm-pro](https://github.com/alfrexo95/bounty-bot/issues/142) | 2 |
| 100 | **$50** | `alfrexo95/bounty-bot` | [#141 🪙 [Web3] [BOUNTY $50] bondprobe/bondprobe#70 — [Bounty prop](https://github.com/alfrexo95/bounty-bot/issues/141) | 1 |
| 100 | **$50** | `vivirony955/ShopVerse` | [#34 Bounty proposal: Indonesian (id-ID) localization dictionary for storefront & c](https://github.com/vivirony955/ShopVerse/issues/34) | 1 |
| 100 | **50 USDC** | `Arrow-air/website` | [#285 [Bounty Proposal][Content] German (de) contributor guide: What are Bounties + ](https://github.com/Arrow-air/website/issues/285) | 0 |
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
