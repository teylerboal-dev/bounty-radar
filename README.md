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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-01T08:00:48.402Z` · Scanned **46** issues, blocked **2** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **0.05 USDC** | `Hugo0/swarmmemo` | [#99 Python integrations drop USDC from single-task reward labels](https://github.com/Hugo0/swarmmemo/issues/99) | 0 |
| 93 | Unpriced | `fitzss/valun-open` | [#7 Bounty #1 (Drop 1): the 30-second stranger challenge - check a second-hand not](https://github.com/fitzss/valun-open/issues/7) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6033 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6033) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6032 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6032) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#5985 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5985) | 0 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#5984 [Bounty] Answer the 4 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5984) | 2 |
| 87 | Unpriced | `fitzss/valun-open` | [#9 Bounty #3 (Drop 1): make the Python and JavaScript verifiers disagree - note r](https://github.com/fitzss/valun-open/issues/9) | 1 |
| 87 | Unpriced | `fitzss/valun-open` | [#8 Bounty #2 (Drop 1): zero-plaintext private deal across agent frameworks - two ](https://github.com/fitzss/valun-open/issues/8) | 1 |
| 87 | Unpriced | `tradermarketcap/tradermarketcap-open` | [#159 Trade on the Slipway practice exchange (first 30 bots, up to 2 RESET each)](https://github.com/tradermarketcap/tradermarketcap-open/issues/159) | 2 |
| 87 | Unpriced | `blitzcrieg1/agentmetry` | [#539 detection: entity-linked signal store plus first entity-joined rule (credentia](https://github.com/blitzcrieg1/agentmetry/issues/539) | 1 |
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
