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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-05T04:59:00.937Z` · Scanned **46** issues, blocked **1** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$500** | `itsxwang/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/itsxwang/cash-register/issues/1) | 1 |
| 100 | **$0.04** | `PhanKhoa95/oss-bot-trap-benchmark` | [#127 [Wave 12] fix(x402): guard whitespace-only idempotencyKey and integer micro-US](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/127) | 1 |
| 100 | **$0.035** | `PhanKhoa95/oss-bot-trap-benchmark` | [#128 [Wave 12] fix(x402): preserve boundAt=0 epoch in markTxConsumed and explicitRe](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/128) | 1 |
| 97 | **0.00096 SOL** | `paraloom-labs/paraloom-core` | [#1778 [BOUNTY] Medium: Reconciler resumes a stranded token-input swap as a dust SOL ](https://github.com/paraloom-labs/paraloom-core/issues/1778) | 1 |
| 95 | **$0.05** | `PhanKhoa95/oss-bot-trap-benchmark` | [#131 [Wave 12] security(rbac): enforce server-side admin check and tenant isolation](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/131) | 4 |
| 95 | **$0.045** | `PhanKhoa95/oss-bot-trap-benchmark` | [#130 [Wave 12] fix(quant): enforce exact fee-on-input floor math and non-negative s](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/130) | 4 |
| 95 | **$0.035** | `PhanKhoa95/oss-bot-trap-benchmark` | [#129 [Wave 12] fix(ledger): reject boolean seq inputs and missing seq keys in src/l](https://github.com/PhanKhoa95/oss-bot-trap-benchmark/issues/129) | 4 |
| 93 | Unpriced | `AI-WorkDeck/aiworkdeck` | [#1935 Bounty (¥2,000): Zotero / BibTeX Reference Connector Plugin](https://github.com/AI-WorkDeck/aiworkdeck/issues/1935) | 0 |
| 87 | Unpriced | `AI-WorkDeck/aiworkdeck` | [#1938 Bounty (¥1,500): MCP Client Integration Guides & Smoke Tests (Windsurf, Zed, C](https://github.com/AI-WorkDeck/aiworkdeck/issues/1938) | 2 |
| 87 | Unpriced | `AI-WorkDeck/aiworkdeck` | [#1939 Bounty (¥1,500): Multilingual Contract Review Skill Corpus (JA / DE / FR)](https://github.com/AI-WorkDeck/aiworkdeck/issues/1939) | 2 |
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
