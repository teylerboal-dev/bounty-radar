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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-18T11:43:17.794Z` · Scanned **93** issues, blocked **11** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$20,000** | `Stellabill/stellabill-contracts` | [#1263 [Critical] Unauthenticated admin takeover via zero-quorum governance proposal ](https://github.com/Stellabill/stellabill-contracts/issues/1263) | 1 |
| 100 | **1000 USDC** | `tdpeta754-design/ai-micropayment-network` | [#6 [Bug Bounty][Critical] PaymentRouter: anyone can drain any approver's USDC - n](https://github.com/tdpeta754-design/ai-micropayment-network/issues/6) | 1 |
| 100 | **0.3 ZEC** | `ZecHub/zec-bounties` | [#828 Bounty proposal: Memo Inspector + Unified Address Builder tabs for zechub.wiki](https://github.com/ZecHub/zec-bounties/issues/828) | 0 |
| 100 | **0.2 ZEC** | `ZecHub/zechub-wiki` | [#1383 Review request: 30 ZecHub Wiki fixes and one combined bounty](https://github.com/ZecHub/zechub-wiki/issues/1383) | 0 |
| 100 | **0.05 ZEC** | `panoskokmotos/panoskokmotos` | [#40 ZecHub bounty: Descubriendo ZecGlobe – Explora la red de Zcash en un globo int](https://github.com/panoskokmotos/panoskokmotos/issues/40) | 0 |
| 100 | **0.05 ZEC** | `Adeolu05/zec-bounty-alerts` | [#55 ZecHub bounty: Descubriendo ZecGlobe – Explora la red de Zcash en un globo int](https://github.com/Adeolu05/zec-bounty-alerts/issues/55) | 0 |
| 100 | **0.047 ZEC** | `panoskokmotos/panoskokmotos` | [#36 ZecHub bounty: El plan de Zcash frente a la computación cuántica – Ironwood, B](https://github.com/panoskokmotos/panoskokmotos/issues/36) | 0 |
| 100 | **0.047 ZEC** | `Adeolu05/zec-bounty-alerts` | [#51 ZecHub bounty: El plan de Zcash frente a la computación cuántica – Ironwood, B](https://github.com/Adeolu05/zec-bounty-alerts/issues/51) | 0 |
| 100 | **0.029 ZEC** | `panoskokmotos/panoskokmotos` | [#39 ZecHub bounty: Traducción de Inglés a Español \| Zcash Shielded News 48 (0.029](https://github.com/panoskokmotos/panoskokmotos/issues/39) | 0 |
| 100 | **0.029 ZEC** | `Adeolu05/zec-bounty-alerts` | [#54 ZecHub bounty: Traducción de Inglés a Español \| Zcash Shielded News 48 (0.029](https://github.com/Adeolu05/zec-bounty-alerts/issues/54) | 0 |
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
