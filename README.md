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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-11-29T04:21:34.387Z` · Scanned **44** issues, blocked **7** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **0.0005 ETH** | `odiseo159-beep/mergit-demo` | [#112 Add parseFundCommand: "put 0.0005 ETH on <issue link>" → amount and issue](https://github.com/odiseo159-beep/mergit-demo/issues/112) | 0 |
| 93 | Unpriced | `freedom-winds/BountyScout` | [#1465 🎯 Bounty Alert: 7 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1465) | 0 |
| 87 | Unpriced | `hanzoai/app` | [#140 [Intern] Build a reference open-source App Mod (`@hanzo/mod`) mounted into the](https://github.com/hanzoai/app/issues/140) | 1 |
| 87 | Unpriced | `hanzoai/desktop` | [#67 [Intern] Local Cloud (`hanzo up`) & local Engine (`:1234`) endpoint switcher Q](https://github.com/hanzoai/desktop/issues/67) | 1 |
| 87 | Unpriced | `hanzoai/chat` | [#3 [Intern] Static SPA build against local `hanzoai/engine` + Playwright streamin](https://github.com/hanzoai/chat/issues/3) | 2 |
| 87 | Unpriced | `hanzoai/browser` | [#1 [Intern] Multi-agent Chrome extension build & local `hanzoai/engine` BYOK smok](https://github.com/hanzoai/browser/issues/1) | 2 |
| 87 | Unpriced | `hanzoai/o11y` | [#49 [Intern] OpenTelemetry OTLP trace/metric/log ingest smoke test from local `han](https://github.com/hanzoai/o11y/issues/49) | 1 |
| 87 | Unpriced | `hanzoai/studio` | [#1 [Intern] Local node-graph pipeline verification & API health smoke tests](https://github.com/hanzoai/studio/issues/1) | 1 |
| 87 | Unpriced | `hanzoai/flow` | [#51 [Intern] Clean local boot & 3 starter agentic workflow templates (RAG, Router,](https://github.com/hanzoai/flow/issues/51) | 2 |
| 82 | Unpriced | `hanzoai/engine` | [#51 Persistent, shareable prefix caches for multi-turn agents](https://github.com/hanzoai/engine/issues/51) | 2 |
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
