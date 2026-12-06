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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-06T14:49:51.716Z` · Scanned **42** issues, blocked **8** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$21.25** | `eliza-research/thenetwork` | [#1683 [Foundation] Resolve marketingPolicy.md vs antifraud.ts Tier-1 Payout Drift & ](https://github.com/eliza-research/thenetwork/issues/1683) | 0 |
| 95 | **5 USDC** | `siccfo/sic-escrow` | [#3 Bounty 3 of 3 (task 4): Agent quickstart - 5 USDC](https://github.com/siccfo/sic-escrow/issues/3) | 5 |
| 95 | **5 USDC** | `siccfo/sic-escrow` | [#2 Bounty 2 of 3 (task 3): SDK and MCP server - 5 USDC](https://github.com/siccfo/sic-escrow/issues/2) | 4 |
| 94 | **$13,000** | `itsxwang/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/itsxwang/cash-register/issues/1) | 3 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#114 🪙 [Web3] [Bounty] `checks` — answer 3 linked question(s)](https://github.com/alfrexo95/bounty-bot/issues/114) | 2 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#111 🪙 [Web3] [Bounty] `connection distinguish openssh` — answer](https://github.com/alfrexo95/bounty-bot/issues/111) | 2 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#112 🪙 [Web3] [Bounty] `because name rejected` — answer 2 linked](https://github.com/alfrexo95/bounty-bot/issues/112) | 2 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#113 🪙 [Web3] [Bounty] `distinguish files read-only` — answer 2 ](https://github.com/alfrexo95/bounty-bot/issues/113) | 2 |
| 87 | Unpriced | `osero-io/kit` | [#127 [Security] Swap quote minimumOutput is never validated against the user-reques](https://github.com/osero-io/kit/issues/127) | 0 |
| 87 | Unpriced | `eliza-research/thenetwork` | [#1693 [Mid-Term] TOS-Compliant Distributed Compute & Contributor Work-Batch Pool (We](https://github.com/eliza-research/thenetwork/issues/1693) | 0 |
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
