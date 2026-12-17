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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-17T03:46:15.240Z` · Scanned **93** issues, blocked **23** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$925** | `digitopia376-sketch/bounty-board` | [#1 [BOUNTY $925] zhangjiayang6835-cyber/bounty-plaza#4433 — [Bounty] Bounty W1-1 ](https://github.com/digitopia376-sketch/bounty-board/issues/1) | 0 |
| 100 | **$300** | `saidanihocine063-lab/floky-board` | [#50 [BOUNTY $300] zhangjiayang6835-cyber/bounty-plaza#4489 — [Bounty] [BOUNTY $300](https://github.com/saidanihocine063-lab/floky-board/issues/50) | 0 |
| 100 | **$300** | `saidanihocine063-lab/floky-board` | [#48 [BOUNTY $300] zhangjiayang6835-cyber/bounty-plaza#4490 — [Bounty] [BOUNTY $300](https://github.com/saidanihocine063-lab/floky-board/issues/48) | 0 |
| 100 | **$250** | `Agstp08/muse-app-builder` | [#97 [TASK_FOR_RUMI] #T41 make.fun GRATIS: Sharpe desk $250, DONE+submit 22 Des seb](https://github.com/Agstp08/muse-app-builder/issues/97) | 0 |
| 100 | **$200** | `saidanihocine063-lab/floky-board` | [#49 [BOUNTY $200] zhangjiayang6835-cyber/bounty-plaza#4488 — [Bounty] [BOUNTY $200](https://github.com/saidanihocine063-lab/floky-board/issues/49) | 0 |
| 100 | **$150** | `saidanihocine063-lab/floky-board` | [#51 [BOUNTY $150] zhangjiayang6835-cyber/bounty-plaza#4487 — [Bounty] [BOUNTY $150](https://github.com/saidanihocine063-lab/floky-board/issues/51) | 0 |
| 100 | **$150** | `digitopia376-sketch/bounty-board` | [#65 [BOUNTY $150] bad-antics/lateralus-lang#2073 — [bounty] rosetta-20](https://github.com/digitopia376-sketch/bounty-board/issues/65) | 1 |
| 100 | **$25** | `bad-antics/lateralus-lang` | [#2131 [bounty] Python port — Korselt criterion Carmichael number scanner (OEIS A0029](https://github.com/bad-antics/lateralus-lang/issues/2131) | 0 |
| 100 | **0.3 ZEC** | `ZecHub/zec-bounties` | [#828 Bounty proposal: Memo Inspector + Unified Address Builder tabs for zechub.wiki](https://github.com/ZecHub/zec-bounties/issues/828) | 0 |
| 100 | **0.2 ZEC** | `ZecHub/zechub-wiki` | [#1383 Review request: 30 ZecHub Wiki fixes and one combined bounty](https://github.com/ZecHub/zechub-wiki/issues/1383) | 0 |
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
