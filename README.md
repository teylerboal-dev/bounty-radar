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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-08T17:22:33.919Z` · Scanned **47** issues, blocked **4** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 94 | **$500** | `itsxwang/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/itsxwang/cash-register/issues/1) | 5 |
| 87 | Unpriced | `hanzoai/research` | [#5 Community bounty: Active inference and epistemic planning benchmark](https://github.com/hanzoai/research/issues/5) | 2 |
| 87 | Unpriced | `hanzoai/benchmarks` | [#8 Research evidence conformance: native SDK capture, reproducible model benchmar](https://github.com/hanzoai/benchmarks/issues/8) | 2 |
| 87 | Unpriced | `hanzoai/research` | [#4 Community bounty: Action-conditioned latent world model benchmark](https://github.com/hanzoai/research/issues/4) | 1 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#121 🪙 [Web3] [Bounty] `hard media migration` — answer 2 linked ](https://github.com/alfrexo95/bounty-bot/issues/121) | 1 |
| 87 | Unpriced | `alfrexo95/bounty-bot` | [#120 🪙 [Web3] [Bounty] `dry files rsync run` — answer 2 linked q](https://github.com/alfrexo95/bounty-bot/issues/120) | 1 |
| 87 | Unpriced | `hanzoai/research` | [#6 Community bounty: Persistent local belief graphs and multimodal event evaluati](https://github.com/hanzoai/research/issues/6) | 2 |
| 79 | Unpriced | `hanzoai/research` | [#7 Community bounty: Continual learning and test-time adaptation evaluation](https://github.com/hanzoai/research/issues/7) | 4 |
| 79 | Unpriced | `hanzoai/research` | [#9 Community bounty: World-model and continual-learning literature review](https://github.com/hanzoai/research/issues/9) | 3 |
| 79 | Unpriced | `janzeerOrg/janzeer-docs` | [#1 [50 JNZ] Translate the user guide into your language](https://github.com/janzeerOrg/janzeer-docs/issues/1) | 4 |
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
