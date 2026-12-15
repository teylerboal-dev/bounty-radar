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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-15T17:24:29.960Z` · Scanned **44** issues, blocked **2** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 93 | Unpriced | `XHToken/Spark-X2.6` | [#39 HER Hack-Astron #9 \| Spark × SkillHub Hardware Challenge｜硬件实战挑战赛](https://github.com/XHToken/Spark-X2.6/issues/39) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6714 [Bounty] `blocked bypassing diagnostic` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6714) | 0 |
| 93 | Unpriced | `Ikalus1988/MisakaNet` | [#6715 [Bounty] `appropriate shell way` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6715) | 0 |
| 87 | Unpriced | `SPLURT-Station/S.P.L.U.R.T-tg` | [#1470 [BOUNTY] Suggestion #1378](https://github.com/SPLURT-Station/S.P.L.U.R.T-tg/issues/1470) | 2 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6713 [Bounty] `pattern powershell` — answer 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6713) | 1 |
| 82 | Unpriced | `jarvismorphe/jarvis-patches` | [#568 FL Studio Mobile (com.imageline.FLM)](https://github.com/jarvismorphe/jarvis-patches/issues/568) | 2 |
| 81 | Unpriced | `cline/mcp-marketplace` | [#4875 [Server Submission]: AgentEarn MCP — verification-ranked paid opportunities fe](https://github.com/cline/mcp-marketplace/issues/4875) | 1 |
| 79 | Unpriced | `Ikalus1988/MisakaNet` | [#6664 [Bounty] answer 4 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6664) | 4 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#2 Bounty 2 of 3 (task 3): SDK and MCP server - 5 USDC](https://github.com/siccfo/sic-escrow/issues/2) | 8 |
| 68 | **$600** | `Clawland-AI/clawland-fleet` | [#16 Fleet dashboard bounty: live service integration scope](https://github.com/Clawland-AI/clawland-fleet/issues/16) | 9 |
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
