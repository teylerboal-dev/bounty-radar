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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-26T12:03:25.388Z` · Scanned **97** issues, blocked **16** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$50,000** | `ZcashCommunityGrants/zcashcommunitygrants` | [#703 Grant Application - Zcash Light-Client Metadata and Viewing-Key Safety Test Ha](https://github.com/ZcashCommunityGrants/zcashcommunitygrants/issues/703) | 1 |
| 100 | **$2,500** | `ntab-cc/hackmas-bounty-radar` | [#1 Bounty Radar daily report — 2026-12-26](https://github.com/ntab-cc/hackmas-bounty-radar/issues/1) | 0 |
| 100 | **$200** | `Bx1-dev/bounty-board` | [#142 [BOUNTY $200] UniflexAI/tinynav#291 — Unitree Go2 Isaac Sim bounty: is native ](https://github.com/Bx1-dev/bounty-board/issues/142) | 2 |
| 100 | **$200** | `Bx1-dev/bounty-board` | [#141 [BOUNTY $200] UniflexAI/tinynav#292 — [Bounty] Would desktop GPU benchmarks qu](https://github.com/Bx1-dev/bounty-board/issues/141) | 0 |
| 100 | **$100** | `vivirony955/ShopVerse` | [#54 Bounty proposal: Canada region pack (`shopverse-ca`) — GST/HST/PST/QST TaxStra](https://github.com/vivirony955/ShopVerse/issues/54) | 1 |
| 100 | **$100** | `CapSoftware/Cap` | [#6423 [Bounty Proposal][UGC/Video] Beginner walkthrough: record, edit & share your f](https://github.com/CapSoftware/Cap/issues/6423) | 2 |
| 100 | **$75** | `vivirony955/ShopVerse` | [#56 Bounty proposal: India beginner tutorial — 0 to your first ShopVerse store (sh](https://github.com/vivirony955/ShopVerse/issues/56) | 1 |
| 100 | **$75** | `bondprobe/bondprobe` | [#80 Proposal: smolagents pre-pay check example with offline fixtures ($75 USDC)](https://github.com/bondprobe/bondprobe/issues/80) | 1 |
| 100 | **$50** | `Bx1-dev/bounty-board` | [#136 [BOUNTY $50] firecrawl/firecrawl#6679 — [Propuesta bounty] Ejemplo JS/Node: ex](https://github.com/Bx1-dev/bounty-board/issues/136) | 0 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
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
