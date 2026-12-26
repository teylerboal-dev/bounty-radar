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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-26T03:40:38.275Z` · Scanned **98** issues, blocked **10** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$100** | `Bx1-dev/bounty-board` | [#121 [BOUNTY $100] fastify/fastify#7475 — [Docs + bounty request] Getting-Started: ](https://github.com/Bx1-dev/bounty-board/issues/121) | 2 |
| 100 | **$100** | `Bx1-dev/bounty-board` | [#128 [BOUNTY $100] fastify/fastify#7476 — [Docs bounty request $100] Runnable valid](https://github.com/Bx1-dev/bounty-board/issues/128) | 0 |
| 100 | **$100** | `firecrawl/firecrawl` | [#6670 [Bounty Proposal $100] JavaScript example: extract grant amount and deadline t](https://github.com/firecrawl/firecrawl/issues/6670) | 0 |
| 100 | **$75** | `Bx1-dev/bounty-board` | [#119 [BOUNTY $75] Hobie1Kenobi/agentic-crypto-swarm-prototype#52 — [BOUNTY][Example](https://github.com/Bx1-dev/bounty-board/issues/119) | 2 |
| 100 | **$50** | `NoFxAiOS/nofx` | [#1804 [BOUNTY][Docs] Backup and restore guide for self-hosted NOFX — $50 proposal](https://github.com/NoFxAiOS/nofx/issues/1804) | 0 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
| 100 | **$35** | `Adeolu05/zec-bounty-alerts` | [#58 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/Adeolu05/zec-bounty-alerts/issues/58) | 0 |
| 100 | **$25** | `Bx1-dev/bounty-board` | [#129 [BOUNTY $25] bad-antics/lateralus-lang#2884 — [bounty] Buishand range test — e](https://github.com/Bx1-dev/bounty-board/issues/129) | 0 |
| 100 | **$25** | `Bx1-dev/bounty-board` | [#124 [BOUNTY $25] bad-antics/lateralus-lang#2880 — [bounty] stdlib/time/tz.ltl tuto](https://github.com/Bx1-dev/bounty-board/issues/124) | 2 |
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
