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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2027-01-02T03:55:12.254Z` · Scanned **99** issues, blocked **14** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$200** | `dev-kp-eloper/BountyScout` | [#1894 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1894) | 0 |
| 100 | **$200** | `freedom-winds/BountyScout` | [#1543 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1543) | 0 |
| 100 | **$75** | `bitpay/wallet` | [#12203 [Bounty Proposal][Docs] Indonesian (id) README.id translation — $75](https://github.com/bitpay/wallet/issues/12203) | 2 |
| 100 | **$75** | `langchain4j/langchain4j` | [#7955 [Bounty Proposal][Docs] Indonesian (id) README.id translation — $75](https://github.com/langchain4j/langchain4j/issues/7955) | 2 |
| 100 | **$75** | `tinacms/tinacms` | [#8285 [Bounty Proposal][Docs] Indonesian (id) README.id translation — $75](https://github.com/tinacms/tinacms/issues/8285) | 2 |
| 100 | **$50** | `steel-dev/steel-browser` | [#512 [Bounty Proposal][Docs] Indonesian (id) README.id translation — $50](https://github.com/steel-dev/steel-browser/issues/512) | 2 |
| 100 | **50 USDC** | `bondprobe/bondprobe` | [#124 [Bounty Proposal][Example] smolagents pre-pay check example with offline tests](https://github.com/bondprobe/bondprobe/issues/124) | 1 |
| 100 | **$50** | `mifi/lossless-cut` | [#3452 [Bounty Proposal][Docs] Indonesian (id) README.id translation — $50](https://github.com/mifi/lossless-cut/issues/3452) | 2 |
| 100 | **$50** | `illbnm/homelab-stack` | [#897 [Bounty Proposal][Docs] Indonesian (id) README.id translation — $50](https://github.com/illbnm/homelab-stack/issues/897) | 2 |
| 100 | **50 USDC** | `gundarev/BountyScout` | [#98 🎯 Bounty Alert: 12 New Opportunityies found](https://github.com/gundarev/BountyScout/issues/98) | 0 |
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
