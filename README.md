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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-12T12:47:40.727Z` · Scanned **45** issues, blocked **5** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$100** | `nick-transition/fitapp` | [#114 [Bounty Proposal] Define weekly workout completion for the coach dashboard ($1](https://github.com/nick-transition/fitapp/issues/114) | 1 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6600 [Bounty] `actual directory mounted path` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6600) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6599 [Bounty] answer 4 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6599) | 0 |
| 88 | Unpriced | `itzebe/blackheart-public` | [#8 [bounty-watch] policy-blocked](https://github.com/itzebe/blackheart-public/issues/8) | 0 |
| 87 | Unpriced | `janzeerOrg/janzeer-cli` | [#13 [50 JNZ] Native macOS build of jz in CI](https://github.com/janzeerOrg/janzeer-cli/issues/13) | 2 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6624 [Bounty] `alpine directories linux skillevaluator` — answer 2 linked question(](https://github.com/Ikalus1988/MisakaNet/issues/6624) | 1 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6625 [Bounty] `assistant installed python` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6625) | 2 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#2 Bounty 2 of 3 (task 3): SDK and MCP server - 5 USDC](https://github.com/siccfo/sic-escrow/issues/2) | 7 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#3 Bounty 3 of 3 (task 4): Agent quickstart - 5 USDC](https://github.com/siccfo/sic-escrow/issues/3) | 6 |
| 74 | Unpriced | `zoo-apps/papers` | [#2 Open ResearchDAO operating system](https://github.com/zoo-apps/papers/issues/2) | 1 |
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
