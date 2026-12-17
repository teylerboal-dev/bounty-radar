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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-17T12:00:46.788Z` · Scanned **97** issues, blocked **16** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$5,000** | `saidanihocine063-lab/floky-board` | [#55 [BOUNTY $5000] zhangjiayang6835-cyber/bounty-plaza#4502 — [Bounty] [BOUNTY $50](https://github.com/saidanihocine063-lab/floky-board/issues/55) | 0 |
| 100 | **$5,000** | `saidanihocine063-lab/floky-board` | [#52 [BOUNTY $5000] digitopia376-sketch/bounty-board#69 — [BOUNTY $5000] dev-kp-elo](https://github.com/saidanihocine063-lab/floky-board/issues/52) | 0 |
| 100 | **$430** | `saidanihocine063-lab/floky-board` | [#57 [BOUNTY $430] zhangjiayang6835-cyber/bounty-plaza#4498 — [Bounty] [BOUNTY $430](https://github.com/saidanihocine063-lab/floky-board/issues/57) | 1 |
| 100 | **$430** | `digitopia376-sketch/bounty-board` | [#71 [BOUNTY $430] adityasaxena15/bounty-hunter#28 — Bounty digest 2026-12-17](https://github.com/digitopia376-sketch/bounty-board/issues/71) | 0 |
| 100 | **$430** | `saidanihocine063-lab/floky-board` | [#54 [BOUNTY $430] digitopia376-sketch/bounty-board#71 — [BOUNTY $430] adityasaxena](https://github.com/saidanihocine063-lab/floky-board/issues/54) | 0 |
| 100 | **$150** | `digitopia376-sketch/bounty-board` | [#65 [BOUNTY $150] bad-antics/lateralus-lang#2073 — [bounty] rosetta-20](https://github.com/digitopia376-sketch/bounty-board/issues/65) | 2 |
| 100 | **$50** | `saidanihocine063-lab/floky-board` | [#56 [BOUNTY $50] zhangjiayang6835-cyber/bounty-plaza#4500 — [Bounty] [BOUNTY $50] ](https://github.com/saidanihocine063-lab/floky-board/issues/56) | 0 |
| 100 | **$50** | `digitopia376-sketch/bounty-board` | [#70 [BOUNTY $50] NoFxAiOS/nofx#1575 — [BOUNTY][Docs] Configuration Guide (EN + zh-](https://github.com/digitopia376-sketch/bounty-board/issues/70) | 2 |
| 100 | **$50** | `saidanihocine063-lab/floky-board` | [#53 [BOUNTY $50] digitopia376-sketch/bounty-board#70 — [BOUNTY $50] NoFxAiOS/nofx#](https://github.com/saidanihocine063-lab/floky-board/issues/53) | 0 |
| 100 | **0.3 ZEC** | `ZecHub/zec-bounties` | [#828 Bounty proposal: Memo Inspector + Unified Address Builder tabs for zechub.wiki](https://github.com/ZecHub/zec-bounties/issues/828) | 0 |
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
