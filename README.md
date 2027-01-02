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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2027-01-02T12:45:04.614Z` · Scanned **95** issues, blocked **11** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$200** | `dev-kp-eloper/BountyScout` | [#1894 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1894) | 0 |
| 100 | **$200** | `freedom-winds/BountyScout` | [#1543 🎯 Bounty Alert: 16 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1543) | 0 |
| 100 | **$75** | `grafana/grafana` | [#141468 [Bounty Proposal][Docs] Simplified Chinese (zh-CN) README translation — US$75](https://github.com/grafana/grafana/issues/141468) | 2 |
| 100 | **$75** | `PostHog/posthog` | [#150626 [Bounty Proposal][Docs] Simplified Chinese (zh-CN) README translation — US$75](https://github.com/PostHog/posthog/issues/150626) | 1 |
| 100 | **$75** | `CapSoftware/Cap` | [#6806 [Bounty Proposal] Tamil README (README.ta.md) — $75](https://github.com/CapSoftware/Cap/issues/6806) | 1 |
| 100 | **$60** | `plausible/analytics` | [#7085 [Bounty Proposal][Docs] Simplified Chinese (zh-CN) README translation — US$60](https://github.com/plausible/analytics/issues/7085) | 1 |
| 100 | **50 USDC** | `bondprobe/bondprobe` | [#125 [Bounty Proposal][Example] Google ADK pre-pay check example with offline tests](https://github.com/bondprobe/bondprobe/issues/125) | 0 |
| 100 | **$50** | `denoland/deno` | [#37510 [Bounty Proposal][Docs] Simplified Chinese (zh-CN) README translation — US$50](https://github.com/denoland/deno/issues/37510) | 1 |
| 100 | **$50** | `tailwindlabs/tailwindcss` | [#20935 [Bounty Proposal][Docs] Simplified Chinese (zh-CN) README translation — US$50](https://github.com/tailwindlabs/tailwindcss/issues/20935) | 1 |
| 100 | **$50** | `freedom-winds/BountyScout` | [#1557 🎯 Bounty Alert: 13 New Opportunityies found](https://github.com/freedom-winds/BountyScout/issues/1557) | 0 |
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
