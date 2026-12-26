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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-26T21:10:50.464Z` · Scanned **98** issues, blocked **12** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$20,000** | `Bx1-dev/bounty-board` | [#144 [BOUNTY $20000] Solizardking/Crust#766 — [Imperial × Crust bounty] IMP-03: Fic](https://github.com/Bx1-dev/bounty-board/issues/144) | 1 |
| 100 | **$9,612.28** | `remtion/payout-skip-index` | [#32 [PAYOUT][Taskmarket] 275 USDC transfers out of the Base Diamond = 125.70 USDC ](https://github.com/remtion/payout-skip-index/issues/32) | 0 |
| 100 | **$250** | `hashgraph/guardian` | [#7728 Proposal: Persian getting-started guide (docs bounty)](https://github.com/hashgraph/guardian/issues/7728) | 0 |
| 100 | **$200** | `dev-kp-eloper/BountyScout` | [#1894 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1894) | 0 |
| 100 | **$200** | `freedom-winds/BountyScout` | [#1543 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1543) | 0 |
| 100 | **$100** | `Bx1-dev/bounty-board` | [#148 [BOUNTY $100] UniflexAI/tinynav#304 — Control bounty: should a PID/MPC replay ](https://github.com/Bx1-dev/bounty-board/issues/148) | 0 |
| 100 | **$100** | `Bx1-dev/bounty-board` | [#146 [BOUNTY $100] fastify/fastify#7493 — [Docs + bounty request] Add README.id.md ](https://github.com/Bx1-dev/bounty-board/issues/146) | 2 |
| 100 | **$100** | `Arrow-air/website` | [#295 Proposal: Persian Overview + Guides bundle](https://github.com/Arrow-air/website/issues/295) | 0 |
| 100 | **$100** | `urllib3/urllib3` | [#5518 Proposal: Persian README translation](https://github.com/urllib3/urllib3/issues/5518) | 0 |
| 100 | **$100** | `akash-network/website` | [#1503 Proposal: Persian getting-started guide](https://github.com/akash-network/website/issues/1503) | 0 |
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
