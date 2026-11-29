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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-11-29T23:26:41.048Z` · Scanned **45** issues, blocked **18** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$50** | `Ayush441-python/AUREN` | [#484 [Maths Bounty] Untradable / Zero-ADV holdings mask illiquidity and falsely rep](https://github.com/Ayush441-python/AUREN/issues/484) | 0 |
| 100 | **$25** | `Ayush441-python/AUREN` | [#483 [API Integration Bounty] Autonomous Institutional Risk & Multi-Factor Stress S](https://github.com/Ayush441-python/AUREN/issues/483) | 0 |
| 100 | **$0.01** | `superdupersimple/simple` | [#50 agent-instructions spec is only "partially" drop-in for non-Simple products](https://github.com/superdupersimple/simple/issues/50) | 0 |
| 91 | **$100** | `Tgentic/TGENTIC` | [#1 Call for security review — contracts, gate, SDKs](https://github.com/Tgentic/TGENTIC/issues/1) | 5 |
| 87 | Unpriced | `hanzoai/bot` | [#96 [Intern] Offline-first `hanzo-bot onboard` wired to local `engine` (`:1234`) +](https://github.com/hanzoai/bot/issues/96) | 2 |
| 87 | Unpriced | `gmx-io/gmx-synthetics` | [#325 Atomic withdrawals on MNT/USD [WETH-USDC] use a feed with 10% deviation which ](https://github.com/gmx-io/gmx-synthetics/issues/325) | 0 |
| 79 | Unpriced | `hanzoai/docs` | [#26 [Intern] Copy-paste audit of Getting Started, Self-Hosting, Mobile, Desktop & ](https://github.com/hanzoai/docs/issues/26) | 5 |
| 74 | Unpriced | `hanzoai/mcp` | [#47 [Bounty #33] Risky-tool simulation · agents / mcp (ToolEmu)](https://github.com/hanzoai/mcp/issues/47) | 5 |
| 74 | Unpriced | `hanzoai/cloud` | [#35 [Bounty #18] Distributed prompt-locality scheduling · cloud / Enso (Preble)](https://github.com/hanzoai/cloud/issues/35) | 3 |
| 66 | Unpriced | `deepakA18/gitpay-demo-http` | [#37 Encode Uint8Array request bodies as UTF-8 text](https://github.com/deepakA18/gitpay-demo-http/issues/37) | 3 |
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
