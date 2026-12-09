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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-09T02:59:23.907Z` · Scanned **48** issues, blocked **5** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **4.176569 USDC** | `rush2347-gif/agent-webhook-inbox` | [#2 SUPERVISOR: office status](https://github.com/rush2347-gif/agent-webhook-inbox/issues/2) | 0 |
| 87 | Unpriced | `dmarzzz/bounty-tmplpath` | [#8 [loaders] Hide templates from listings](https://github.com/dmarzzz/bounty-tmplpath/issues/8) | 1 |
| 87 | Unpriced | `dmarzzz/bounty-tmplpath` | [#6 [loaders] Transform names before lookup](https://github.com/dmarzzz/bounty-tmplpath/issues/6) | 2 |
| 87 | Unpriced | `dmarzzz/bounty-tmplpath` | [#5 [loaders] Remember where a template was found](https://github.com/dmarzzz/bounty-tmplpath/issues/5) | 2 |
| 87 | Unpriced | `dmarzzz/bounty-tmplpath` | [#4 [loaders] Search path priority](https://github.com/dmarzzz/bounty-tmplpath/issues/4) | 2 |
| 87 | Unpriced | `dmarzzz/bounty-tmplpath` | [#3 [loaders] Validate template names](https://github.com/dmarzzz/bounty-tmplpath/issues/3) | 2 |
| 87 | Unpriced | `dmarzzz/bounty-tmplpath` | [#1 [loaders] Fallback search paths](https://github.com/dmarzzz/bounty-tmplpath/issues/1) | 2 |
| 87 | Unpriced | `dmarzzz/bounty-tmplpath` | [#2 [loaders] Normalize template names](https://github.com/dmarzzz/bounty-tmplpath/issues/2) | 2 |
| 87 | Unpriced | `decentralpark1/bounty-tmplseek` | [#8 [loaders] Hide templates from listings](https://github.com/decentralpark1/bounty-tmplseek/issues/8) | 2 |
| 87 | Unpriced | `decentralpark1/bounty-tmplseek` | [#7 [loaders] Expand `~` and environment variables in search paths](https://github.com/decentralpark1/bounty-tmplseek/issues/7) | 2 |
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
