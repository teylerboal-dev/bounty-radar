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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-09T19:35:18.834Z` · Scanned **44** issues, blocked **5** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 87 | Unpriced | `Ikalus1988/MisakaNet` | [#6539 [Bounty] `mount volume` — answer 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6539) | 1 |
| 83 | **$25** | `Vikingr2023/awesome-agent-bounties` | [#265 [weilixiong/TentOfTrials] [$25 BOUNTY] [Python] Add independent log parser fix](https://github.com/Vikingr2023/awesome-agent-bounties/issues/265) | 4 |
| 79 | Unpriced | `Ikalus1988/MisakaNet` | [#6542 [Bounty] `offline operator qbittorrent` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6542) | 3 |
| 79 | Unpriced | `Ikalus1988/MisakaNet` | [#6541 [Bounty] `already files partial` — answer 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6541) | 4 |
| 79 | Unpriced | `Ikalus1988/MisakaNet` | [#6540 [Bounty] `assistant home` — answer 3 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6540) | 5 |
| 79 | Unpriced | `janzeerOrg/janzeer-sdk-python` | [#13 [100 JNZ] "Latest block" ticker for a Raspberry Pi with a small display](https://github.com/janzeerOrg/janzeer-sdk-python/issues/13) | 5 |
| 79 | Unpriced | `Ikalus1988/MisakaNet` | [#6538 [Bounty] `rejected schema` — answer 4 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/6538) | 3 |
| 78 | **$500** | `vedanshio/cash-register` | [#1 Ops digest — 2026-12-03](https://github.com/vedanshio/cash-register/issues/1) | 7 |
| 76 | **2 USDC** | `RunTimeAdmin/Sigvara` | [#86 Escrow-payment example for testing payer attribution](https://github.com/RunTimeAdmin/Sigvara/issues/86) | 3 |
| 66 | Unpriced | `Ikalus1988/MisakaNet` | [#4494 [Bounty] Answer the 2 linked question(s)](https://github.com/Ikalus1988/MisakaNet/issues/4494) | 3 |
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
