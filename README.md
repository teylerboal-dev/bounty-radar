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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-11-30T17:39:38.444Z` · Scanned **48** issues, blocked **7** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 84 | **$600** | `Clawland-AI/clawland-fleet` | [#16 Fleet dashboard bounty: live service integration scope](https://github.com/Clawland-AI/clawland-fleet/issues/16) | 3 |
| 82 | Unpriced | `Ayush441-python/AUREN` | [#348 [Maths Bounty] Risk Metrics forces Sortino ≡ 2 × Calmar via 0.5\|MDD\| proxy (](https://github.com/Ayush441-python/AUREN/issues/348) | 0 |
| 81 | Unpriced | `paraloom-labs/paraloom-core` | [#1752 [BOUNTY] Medium: Co-sign settlement builder hard-codes classic SPL Token — tra](https://github.com/paraloom-labs/paraloom-core/issues/1752) | 1 |
| 74 | Unpriced | `Fishers-Founders-United/Swapatron5000` | [#92 Bounty (1): Suggest a standard bin, with a store link and its size](https://github.com/Fishers-Founders-United/Swapatron5000/issues/92) | 3 |
| 74 | Unpriced | `blitzcrieg1/agentmetry` | [#425 detection: an agent reading Codex's auth.json is not a credential read](https://github.com/blitzcrieg1/agentmetry/issues/425) | 1 |
| 74 | Unpriced | `Ikalus1988/MisakaNet` | [#5253 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5253) | 3 |
| 74 | Unpriced | `hanzoai/bot` | [#96 [Intern] Offline-first `hanzo-bot onboard` wired to local `engine` (`:1234`) +](https://github.com/hanzoai/bot/issues/96) | 3 |
| 74 | Unpriced | `hanzoai/docs` | [#26 [Intern] Copy-paste audit of Getting Started, Self-Hosting, Mobile, Desktop & ](https://github.com/hanzoai/docs/issues/26) | 5 |
| 74 | Unpriced | `hanzoai/mcp` | [#47 [Bounty #33] Risky-tool simulation · agents / mcp (ToolEmu)](https://github.com/hanzoai/mcp/issues/47) | 5 |
| 74 | Unpriced | `hanzoai/cloud` | [#35 [Bounty #18] Distributed prompt-locality scheduling · cloud / Enso (Preble)](https://github.com/hanzoai/cloud/issues/35) | 3 |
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
