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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-22T22:35:59.547Z` · Scanned **96** issues, blocked **10** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$300** | `digitopia376-sketch/bounty-board` | [#63 [BOUNTY $300] bad-antics/lateralus-lang#2075 — [bounty] lsp-hover-signatures](https://github.com/digitopia376-sketch/bounty-board/issues/63) | 1 |
| 100 | **$300** | `markankamaransheogarat-sys/ping` | [#15 feat(miniapp): execute real Soroban split-escrow and envelope-drop transaction](https://github.com/markankamaransheogarat-sys/ping/issues/15) | 2 |
| 100 | **$300** | `markankamaransheogarat-sys/ping` | [#17 feat(android): integrate push notifications (FCM) for new messages and incomin](https://github.com/markankamaransheogarat-sys/ping/issues/17) | 3 |
| 100 | **$150** | `0xramp-labs/0xramp-docs` | [#39 Spanish version of the Buy, Sell, Pay, Privacy and Bank freeze risk pages (fix](https://github.com/0xramp-labs/0xramp-docs/issues/39) | 2 |
| 100 | **$50** | `dev-kp-eloper/BountyScout` | [#1869 🎯 Bounty Alert: 17 New Opportunityies found](https://github.com/dev-kp-eloper/BountyScout/issues/1869) | 0 |
| 100 | **$35** | `panoskokmotos/panoskokmotos` | [#43 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/panoskokmotos/panoskokmotos/issues/43) | 0 |
| 100 | **$35** | `Adeolu05/zec-bounty-alerts` | [#58 ZecHub bounty: Carrusel de Imágenes: Direcciones Poscuánticas en Vizor Wallet ](https://github.com/Adeolu05/zec-bounty-alerts/issues/58) | 0 |
| 100 | **0.3 ZEC** | `ZecHub/zec-bounties` | [#828 Bounty proposal: Memo Inspector + Unified Address Builder tabs for zechub.wiki](https://github.com/ZecHub/zec-bounties/issues/828) | 0 |
| 100 | **10 USDC** | `vivirony955/ShopVerse` | [#29 Bounty proposal: Russian (ru-RU) price alerts and fallback tests](https://github.com/vivirony955/ShopVerse/issues/29) | 0 |
| 100 | **0.06 ZEC** | `panoskokmotos/panoskokmotos` | [#41 ZecHub bounty: Zcash Ecosystem Digest \| December 26th (0.06 ZEC)](https://github.com/panoskokmotos/panoskokmotos/issues/41) | 0 |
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
