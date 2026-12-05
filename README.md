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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-05T23:34:48.069Z` · Scanned **46** issues, blocked **1** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$13,000** | `itsxwang/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/itsxwang/cash-register/issues/1) | 2 |
| 93 | Unpriced | `Rohank143/BountyScout` | [#173 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/Rohank143/BountyScout/issues/173) | 0 |
| 93 | Unpriced | `dev-kp-eloper/BountyScout` | [#1831 🎯 Bounty Alert: 14 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1831) | 0 |
| 93 | Unpriced | `itzebe/blackheart-public` | [#7 [bounty-watch] policy-blocked](https://github.com/itzebe/blackheart-public/issues/7) | 0 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#113 🪙 [Web3] [Bounty] `distinguish files read-only` — answer 2 ](https://github.com/alfrexo95/bounty-bot/issues/113) | 2 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#114 🪙 [Web3] [Bounty] `checks` — answer 3 linked question(s)](https://github.com/alfrexo95/bounty-bot/issues/114) | 1 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#112 🪙 [Web3] [Bounty] `because name rejected` — answer 2 linked](https://github.com/alfrexo95/bounty-bot/issues/112) | 1 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#111 🪙 [Web3] [Bounty] `connection distinguish openssh` — answer](https://github.com/alfrexo95/bounty-bot/issues/111) | 1 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#110 🪙 [Web3] [Bounty] `because file files` — answer 2 linked qu](https://github.com/alfrexo95/bounty-bot/issues/110) | 1 |
| 82 | Unpriced | `Ikalus1988/MisakaNet` | [#5642 [Bounty] Answer the 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5642) | 1 |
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
