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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-22T04:41:48.991Z` · Scanned **94** issues, blocked **9** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1684 [BOUNTY][Docs] Japanese (ja) Prompt Writing Guide (docs/prompt-guide.ja.md) — ](https://github.com/NoFxAiOS/nofx/issues/1684) | 0 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1683 [BOUNTY][Docs] Grid trading user guide (EN + zh-CN): configure, risk limits, a](https://github.com/NoFxAiOS/nofx/issues/1683) | 0 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1680 [BOUNTY][Docs] Japanese (ja) Troubleshooting guide (docs/guides/TROUBLESHOOTIN](https://github.com/NoFxAiOS/nofx/issues/1680) | 0 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1679 [BOUNTY][Docs] Japanese (ja) FAQ guide (docs/guides/faq.ja.md) — $50 proposal](https://github.com/NoFxAiOS/nofx/issues/1679) | 0 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1678 [BOUNTY][Docs] Indonesian (id) Indodax API setup guide (docs/getting-started/i](https://github.com/NoFxAiOS/nofx/issues/1678) | 0 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1677 [BOUNTY][Docs] Indonesian (id) Troubleshooting guide (docs/guides/TROUBLESHOOT](https://github.com/NoFxAiOS/nofx/issues/1677) | 0 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1674 [BOUNTY][Docs] Indonesian (id) FAQ guide (docs/guides/faq.id.md) — $50 proposa](https://github.com/NoFxAiOS/nofx/issues/1674) | 1 |
| 100 | **50 USDC** | `bondprobe/bondprobe` | [#61 Proposal: PydanticAI pre-pay check example with offline fixtures (50 USDC)](https://github.com/bondprobe/bondprobe/issues/61) | 2 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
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
