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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-14T23:45:31.304Z` · Scanned **43** issues, blocked **1** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 79 | Unpriced | `Ikalus1988/MisakaNet` | [#6664 [Bounty] answer 4 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6664) | 4 |
| 79 | Unpriced | `opencodeiiita/lumen-browser` | [#2 🐛 Find and Report Bugs in the Repository](https://github.com/opencodeiiita/lumen-browser/issues/2) | 5 |
| 76 | **$40** | `RudyRH247/the-open-ring` | [#13 Bounty packet catch: B3 - F(50) is 12586269025](https://github.com/RudyRH247/the-open-ring/issues/13) | 10 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#3 Bounty 3 of 3 (task 4): Agent quickstart - 5 USDC](https://github.com/siccfo/sic-escrow/issues/3) | 10 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#2 Bounty 2 of 3 (task 3): SDK and MCP server - 5 USDC](https://github.com/siccfo/sic-escrow/issues/2) | 8 |
| 74 | Unpriced | `zoo-apps/papers` | [#8 Open evidence and reasoning verification](https://github.com/zoo-apps/papers/issues/8) | 2 |
| 73 | **$450** | `WholeTroutMedia/agent-conformance-quarantine` | [#1 [Escrowed $450 USDC] 24-Vector Conformance Suite: Streaming MCP SSE Chunk Boun](https://github.com/WholeTroutMedia/agent-conformance-quarantine/issues/1) | 8 |
| 68 | **$50** | `JuliaPlots/Plots.jl` | [#4786 Bounty Board](https://github.com/JuliaPlots/Plots.jl/issues/4786) | 4 |
| 64 | Unpriced | `lizTheDeveloper/privacy-the-game` | [#416 [opt-out check] FastPeopleSearch: test the removal flow end to end](https://github.com/lizTheDeveloper/privacy-the-game/issues/416) | 3 |
| 63 | Unpriced | `bshelby88/raen-bounties` | [#39 BOUNTY: Audit the 402 challenge flow across all 6 gateway tools + fix or docum](https://github.com/bshelby88/raen-bounties/issues/39) | 10 |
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
