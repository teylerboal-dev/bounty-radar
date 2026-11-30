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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-11-30T04:53:49.522Z` · Scanned **46** issues, blocked **15** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$50** | `Ayush441-python/AUREN` | [#494 [X Promotion Bounty] Institutional Risk API & Quantitative Stress Analysis Sho](https://github.com/Ayush441-python/AUREN/issues/494) | 0 |
| 100 | **$50** | `Ayush441-python/AUREN` | [#484 [Maths Bounty] Untradable / Zero-ADV holdings mask illiquidity and falsely rep](https://github.com/Ayush441-python/AUREN/issues/484) | 1 |
| 79 | Unpriced | `hanzoai/bot` | [#96 [Intern] Offline-first `hanzo-bot onboard` wired to local `engine` (`:1234`) +](https://github.com/hanzoai/bot/issues/96) | 3 |
| 79 | Unpriced | `hanzoai/docs` | [#26 [Intern] Copy-paste audit of Getting Started, Self-Hosting, Mobile, Desktop & ](https://github.com/hanzoai/docs/issues/26) | 5 |
| 75 | **$100** | `Tgentic/TGENTIC` | [#1 Call for security review — contracts, gate, SDKs](https://github.com/Tgentic/TGENTIC/issues/1) | 6 |
| 74 | Unpriced | `Ikalus1988/MisakaNet` | [#5253 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5253) | 3 |
| 74 | Unpriced | `hanzoai/mcp` | [#47 [Bounty #33] Risky-tool simulation · agents / mcp (ToolEmu)](https://github.com/hanzoai/mcp/issues/47) | 5 |
| 74 | Unpriced | `hanzoai/cloud` | [#35 [Bounty #18] Distributed prompt-locality scheduling · cloud / Enso (Preble)](https://github.com/hanzoai/cloud/issues/35) | 3 |
| 58 | Unpriced | `hanzoai/cloud` | [#39 [Bounty #49] Verifiable agent-produced artifacts · cloud / Forge (SLSA v1.2 + ](https://github.com/hanzoai/cloud/issues/39) | 7 |
| 58 | Unpriced | `Nish916/revenue-command-runner` | [#1 Cloud Revenue Command Dashboard](https://github.com/Nish916/revenue-command-runner/issues/1) | 3 |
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
