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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-11-29T14:41:45.542Z` · Scanned **46** issues, blocked **4** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 93 | Unpriced | `freedom-winds/BountyScout` | [#1466 🎯 Bounty Alert: 10 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1466) | 0 |
| 92 | **$25** | `Ayush441-python/AUREN` | [#448 [API Integration Bounty] Autonomous Multi-Endpoint Risk Sentinel & Institution](https://github.com/Ayush441-python/AUREN/issues/448) | 5 |
| 91 | **$100** | `Tgentic/TGENTIC` | [#1 Call for security review — contracts, gate, SDKs](https://github.com/Tgentic/TGENTIC/issues/1) | 3 |
| 89 | **$350** | `PhanKhoa95/oss-bot-trap-benchmark` | [#16 [Bounty $350] docs(validator): add docstring usage examples for verify_sequenc](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/16) | 5 |
| 87 | Unpriced | `hanzoai/cli` | [#110 [Intern] Audit `hanzo start` / `hanzo up` / `hanzo down` resource flags & prer](https://github.com/hanzoai/cli/issues/110) | 2 |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#5904 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5904) | 1 |
| 87 | Unpriced | `hanzoai/engine` | [#164 [Intern] Cross-platform local `zen-nano` inference QA (OpenAI, Anthropic, Embe](https://github.com/hanzoai/engine/issues/164) | 1 |
| 82 | Unpriced | `Fishers-Founders-United/Swapatron5000` | [#103 Bounty (3): Work out the power budget for solar, battery, and lighting](https://github.com/Fishers-Founders-United/Swapatron5000/issues/103) | 2 |
| 82 | Unpriced | `Ikalus1988/MisakaNet` | [#5252 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5252) | 1 |
| 82 | Unpriced | `Ikalus1988/MisakaNet` | [#5253 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/5253) | 1 |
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
