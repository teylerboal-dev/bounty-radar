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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-23T22:23:00.549Z` · Scanned **98** issues, blocked **20** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$3,000** | `digitopia376-sketch/bounty-board` | [#23 [BOUNTY $3000] zhangjiayang6835-cyber/bounty-plaza#4437 — [Bounty] [BOUNTY $30](https://github.com/digitopia376-sketch/bounty-board/issues/23) | 4 |
| 100 | **$150** | `0xramp-labs/0xramp-docs` | [#39 Spanish version of the Buy, Sell, Pay, Privacy and Bank freeze risk pages (fix](https://github.com/0xramp-labs/0xramp-docs/issues/39) | 2 |
| 100 | **$100** | `urllib3/urllib3` | [#5486 [Bounty proposal] Simplified Chinese README (README.zh-CN.md) — $100](https://github.com/urllib3/urllib3/issues/5486) | 2 |
| 100 | **$100** | `Rohank143/BountyScout` | [#223 🎯 Bounty Alert: 18 New Opportunityies found](https://github.com/Rohank143/BountyScout/issues/223) | 0 |
| 100 | **$75** | `digitopia376-sketch/bounty-board` | [#101 [BOUNTY $75] vivirony955/ShopVerse#44 — Bounty proposal: Thailand region pack ](https://github.com/digitopia376-sketch/bounty-board/issues/101) | 0 |
| 100 | **$75** | `vivirony955/ShopVerse` | [#44 Bounty proposal: Thailand region pack (`shopverse-thailand`) — VAT TaxStrategy](https://github.com/vivirony955/ShopVerse/issues/44) | 0 |
| 100 | **$50** | `digitopia376-sketch/bounty-board` | [#102 [BOUNTY $50] MiniMax-AI/minimax-code#743 — [BOUNTY][Docs] French README (READM](https://github.com/digitopia376-sketch/bounty-board/issues/102) | 0 |
| 100 | **$50** | `MiniMax-AI/minimax-code` | [#743 [BOUNTY][Docs] French README (README_FR.md) — $50 proposal](https://github.com/MiniMax-AI/minimax-code/issues/743) | 2 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **0.25 SOL** | `Solizardking/Crust` | [#235 Independent reproduction bounty: Crust × Raydium quote benchmark (0.25 SOL)](https://github.com/Solizardking/Crust/issues/235) | 2 |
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
