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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-19T11:11:01.028Z` · Scanned **93** issues, blocked **7** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$50,000** | `ZcashCommunityGrants/zcashcommunitygrants` | [#674 Grant Application - sealForge: private sealed-bid sales on Zcash for crypto-na](https://github.com/ZcashCommunityGrants/zcashcommunitygrants/issues/674) | 1 |
| 100 | **$3,000** | `digitopia376-sketch/bounty-board` | [#22 [BOUNTY $3000] zhangjiayang6835-cyber/bounty-plaza#4436 — [Bounty] [BOUNTY $30](https://github.com/digitopia376-sketch/bounty-board/issues/22) | 2 |
| 100 | **$2,000** | `Directcode2/floky-board` | [#113 [BOUNTY $2000] tenstorrent/tt-metal#65437 — [Bounty $2,000] Restore OpenVLA ex](https://github.com/Directcode2/floky-board/issues/113) | 0 |
| 100 | **$100** | `Directcode2/floky-board` | [#114 [BOUNTY $100] tenstorrent/tt-metal#64732 — [Bounty $100] Sharded `ttnn.transpo](https://github.com/Directcode2/floky-board/issues/114) | 1 |
| 100 | **$50** | `Directcode2/floky-board` | [#111 [BOUNTY $50] madin-ll/bounty-pipeline-e2e-verify#1 — 💎 Bounty $50: parse_dura](https://github.com/Directcode2/floky-board/issues/111) | 1 |
| 100 | **0.3 ZEC** | `ZecHub/zec-bounties` | [#828 Bounty proposal: Memo Inspector + Unified Address Builder tabs for zechub.wiki](https://github.com/ZecHub/zec-bounties/issues/828) | 0 |
| 100 | **0.2 ZEC** | `ZecHub/zechub-wiki` | [#1383 Review request: 30 ZecHub Wiki fixes and one combined bounty](https://github.com/ZecHub/zechub-wiki/issues/1383) | 0 |
| 100 | **0.05 ZEC** | `panoskokmotos/panoskokmotos` | [#40 ZecHub bounty: Descubriendo ZecGlobe – Explora la red de Zcash en un globo int](https://github.com/panoskokmotos/panoskokmotos/issues/40) | 0 |
| 100 | **0.05 ZEC** | `Adeolu05/zec-bounty-alerts` | [#55 ZecHub bounty: Descubriendo ZecGlobe – Explora la red de Zcash en un globo int](https://github.com/Adeolu05/zec-bounty-alerts/issues/55) | 0 |
| 100 | **0.047 ZEC** | `panoskokmotos/panoskokmotos` | [#36 ZecHub bounty: El plan de Zcash frente a la computación cuántica – Ironwood, B](https://github.com/panoskokmotos/panoskokmotos/issues/36) | 0 |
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
