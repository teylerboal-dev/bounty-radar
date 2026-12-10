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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-10T11:53:33.206Z` · Scanned **48** issues, blocked **9** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 100 | **$3,000** | `alfrexo95/bounty-bot` | [#132 🪙 [Web3] [Bounty $3000] Fix ttnn.linear fused-bias reads fo](https://github.com/alfrexo95/bounty-bot/issues/132) | 1 |
| 99 | **250 USDC** | `osero-io/kit` | [#126 Deposit waiver request — validated High finding in @osero/client ready to subm](https://github.com/osero-io/kit/issues/126) | 1 |
| 93 | Unpriced | `alfrexo95/bounty-bot` | [#131 🪙 [Web3] [Bounty] `assistant home` — answer 3 linked questi](https://github.com/alfrexo95/bounty-bot/issues/131) | 0 |
| 93 | Unpriced | `alfrexo95/bounty-bot` | [#130 🪙 [Web3] [Bounty] `already files partial` — answer 2 linked](https://github.com/alfrexo95/bounty-bot/issues/130) | 0 |
| 93 | Unpriced | `fitzss/gitbills` | [#10 [gb_mt_mcp_fuzz_parity] 1,000-case deterministic Node <-> Python 20-tool stdio](https://github.com/fitzss/gitbills/issues/10) | 0 |
| 93 | Unpriced | `fitzss/gitbills` | [#9 [gb_mt_passport_cli] Add gitbills passport <login> CLI & stdio MCP tool for Co](https://github.com/fitzss/gitbills/issues/9) | 0 |
| 93 | Unpriced | `fitzss/gitbills` | [#8 [gb_mt_agents_md_vectors] Adversarial AGENTS.md policy parser & prompt-injecti](https://github.com/fitzss/gitbills/issues/8) | 0 |
| 93 | Unpriced | `fitzss/gitbills` | [#7 [gb_mt_go_prove_runner] Add Go (*_test.go) fail-before / pass-after proof vect](https://github.com/fitzss/gitbills/issues/7) | 0 |
| 93 | Unpriced | `fitzss/gitbills` | [#6 [gb_mt_sarif_export] Add SARIF 2.1.0 output format (--sarif) to gitbills prefl](https://github.com/fitzss/gitbills/issues/6) | 0 |
| 93 | Unpriced | `SPLURT-Station/S.P.L.U.R.T-tg` | [#1461 [BOUNTY] Suggestion #1311](https://github.com/SPLURT-Station/S.P.L.U.R.T-tg/issues/1461) | 0 |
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
