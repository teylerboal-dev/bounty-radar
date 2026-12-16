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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-16T08:13:30.664Z` · Scanned **90** issues, blocked **12** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$3,000** | `digitopia376-sketch/bounty-board` | [#24 [BOUNTY $3000] zhangjiayang6835-cyber/bounty-plaza#4435 — [Bounty] [BOUNTY $30](https://github.com/digitopia376-sketch/bounty-board/issues/24) | 2 |
| 100 | **$3,000** | `digitopia376-sketch/bounty-board` | [#22 [BOUNTY $3000] zhangjiayang6835-cyber/bounty-plaza#4436 — [Bounty] [BOUNTY $30](https://github.com/digitopia376-sketch/bounty-board/issues/22) | 1 |
| 100 | **$3,000** | `digitopia376-sketch/bounty-board` | [#23 [BOUNTY $3000] zhangjiayang6835-cyber/bounty-plaza#4437 — [Bounty] [BOUNTY $30](https://github.com/digitopia376-sketch/bounty-board/issues/23) | 1 |
| 100 | **$3,000** | `digitopia376-sketch/bounty-board` | [#4 [BOUNTY $3000] zhangjiayang6835-cyber/bounty-plaza#4428 — [Bounty] 🪙 [Web3] [](https://github.com/digitopia376-sketch/bounty-board/issues/4) | 2 |
| 100 | **$3,000** | `digitopia376-sketch/bounty-board` | [#5 [BOUNTY $3000] alfrexo95/bounty-bot#132 — 🪙 [Web3] [Bounty $3000] Fix ttnn.li](https://github.com/digitopia376-sketch/bounty-board/issues/5) | 1 |
| 100 | **$3,000** | `digitopia376-sketch/bounty-board` | [#6 [BOUNTY $3000] zhangjiayang6835-cyber/bounty-plaza#4426 — [Bounty] [Bounty $30](https://github.com/digitopia376-sketch/bounty-board/issues/6) | 2 |
| 100 | **$925** | `digitopia376-sketch/bounty-board` | [#20 [BOUNTY $925] zhangjiayang6835-cyber/bounty-plaza#4439 — [Bounty] [BOUNTY $925](https://github.com/digitopia376-sketch/bounty-board/issues/20) | 1 |
| 100 | **$925** | `digitopia376-sketch/bounty-board` | [#19 [BOUNTY $925] zhangjiayang6835-cyber/bounty-plaza#4440 — [Bounty] [BOUNTY $925](https://github.com/digitopia376-sketch/bounty-board/issues/19) | 1 |
| 100 | **$925** | `digitopia376-sketch/bounty-board` | [#3 [BOUNTY $925] zhangjiayang6835-cyber/bounty-plaza#4431 — [Bounty] Bounty W1-3 ](https://github.com/digitopia376-sketch/bounty-board/issues/3) | 1 |
| 100 | **$925** | `digitopia376-sketch/bounty-board` | [#21 [BOUNTY $925] zhangjiayang6835-cyber/bounty-plaza#4438 — [Bounty] [BOUNTY $925](https://github.com/digitopia376-sketch/bounty-board/issues/21) | 0 |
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
