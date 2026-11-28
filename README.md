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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-11-28T14:41:28.098Z` · Scanned **41** issues, blocked **12** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 98 | **$20** | `Rohank143/BountyScout` | [#127 🎯 Bounty Alert: 14 New Opportunityies found](https://github.com/Rohank143/BountyScout/issues/127) | 2 |
| 95 | **$50** | `Ayush441-python/AUREN` | [#133 [Maths Bounty] Exactly 50% group exposure incorrectly adds 15 risk points (Low](https://github.com/Ayush441-python/AUREN/issues/133) | 2 |
| 95 | **$25** | `bad-antics/lateralus-lang` | [#198 [bounty] stdlib.merkle tutorial](https://github.com/bad-antics/lateralus-lang/issues/198) | 1 |
| 91 | **$150** | `paraloom-labs/paraloom-core` | [#1625 [BOUNTY] Medium: deactivate_validator double-decrements registry stake counter](https://github.com/paraloom-labs/paraloom-core/issues/1625) | 3 |
| 87 | **$50** | `Ayush441-python/AUREN` | [#137 [Maths Bounty] days_to_exit() evaluates to negative liquidation time for short](https://github.com/Ayush441-python/AUREN/issues/137) | 3 |
| 87 | **$25** | `Ayush441-python/AUREN` | [#156 Question: API integration bounty availability and payment terms](https://github.com/Ayush441-python/AUREN/issues/156) | 3 |
| 87 | Unpriced | `odiseo159-beep/mergit` | [#28 Make mergit_fund_link warn when the issue already has a live bounty](https://github.com/odiseo159-beep/mergit/issues/28) | 1 |
| 87 | Unpriced | `odiseo159-beep/mergit` | [#29 Show escrow v3 and v4 payments on the builder record](https://github.com/odiseo159-beep/mergit/issues/29) | 1 |
| 87 | Unpriced | `odiseo159-beep/mergit-demo` | [#62 Add formatDeadline: 1796447642 → "Dec 5, 2026, 05:14 UTC"](https://github.com/odiseo159-beep/mergit-demo/issues/62) | 1 |
| 87 | Unpriced | `odiseo159-beep/mergit-demo` | [#63 Add explorerUrl: the GIWA explorer link for a tx, an address or a block](https://github.com/odiseo159-beep/mergit-demo/issues/63) | 1 |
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
