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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-25T22:15:53.880Z` · Scanned **99** issues, blocked **11** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$100** | `Bx1-dev/bounty-board` | [#121 [BOUNTY $100] fastify/fastify#7475 — [Docs + bounty request] Getting-Started: ](https://github.com/Bx1-dev/bounty-board/issues/121) | 1 |
| 100 | **$100** | `firecrawl/firecrawl` | [#6668 [BOUNTY][Docs] Yoruba (yo) README (README.yo.md) — US$100 proposal](https://github.com/firecrawl/firecrawl/issues/6668) | 0 |
| 100 | **$100** | `CapSoftware/Cap` | [#6423 [Bounty Proposal][UGC/Video] Beginner walkthrough: record, edit & share your f](https://github.com/CapSoftware/Cap/issues/6423) | 1 |
| 100 | **$90** | `mautic/user-documentation` | [#1346 [Bounty proposal] Beginner guide: Mautic in 30 minutes — contacts, segment, fi](https://github.com/mautic/user-documentation/issues/1346) | 0 |
| 100 | **$75** | `Bx1-dev/bounty-board` | [#119 [BOUNTY $75] Hobie1Kenobi/agentic-crypto-swarm-prototype#52 — [BOUNTY][Example](https://github.com/Bx1-dev/bounty-board/issues/119) | 1 |
| 100 | **$75** | `Hobie1Kenobi/agentic-crypto-swarm-prototype` | [#52 [BOUNTY][Example] Python LangGraph buyer-agent quickstart with offline mock 40](https://github.com/Hobie1Kenobi/agentic-crypto-swarm-prototype/issues/52) | 1 |
| 100 | **$50** | `bondprobe/bondprobe` | [#81 Proposal: Strands Agents pre-pay check example ($50)](https://github.com/bondprobe/bondprobe/issues/81) | 0 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
| 100 | **$35** | `Adeolu05/zec-bounty-alerts` | [#58 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/Adeolu05/zec-bounty-alerts/issues/58) | 0 |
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
