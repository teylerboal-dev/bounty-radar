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
> Auto-updated every 6 hours via GitHub Actions · Last scan: `2026-12-11T22:35:44.843Z` · Scanned **42** issues, blocked **3** honeypots.

| Score | Reward | Repository | Issue | Comments |
| ---: | :--- | :--- | :--- | ---: |
| 92 | **$600** | `WholeTroutMedia/protocol-conformance-relay` | [#2 [Bounty $600 USDC] PagedAttention KV-Cache Block Desync on Prefix-Aware Chunke](https://github.com/WholeTroutMedia/protocol-conformance-relay/issues/2) | 3 |
| 92 | **$600** | `WholeTroutMedia/agent-conformance-quarantine` | [#2 [Escrowed $600 USDC] 24-Vector Conformance Suite: PagedAttention KV-Cache Bloc](https://github.com/WholeTroutMedia/agent-conformance-quarantine/issues/2) | 4 |
| 89 | **$450** | `WholeTroutMedia/protocol-conformance-relay` | [#1 [Bounty $450 USDC] Streaming MCP SSE Chunk Boundary Reassembly with Backpressu](https://github.com/WholeTroutMedia/protocol-conformance-relay/issues/1) | 4 |
| 81 | Unpriced | `Taku-OS/taku-os` | [#230 [Feature bounty] Launcher color themes: switch in one tap from Settings or by ](https://github.com/Taku-OS/taku-os/issues/230) | 2 |
| 76 | **$50** | `JuliaPlots/Plots.jl` | [#4786 Bounty Board](https://github.com/JuliaPlots/Plots.jl/issues/4786) | 1 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#2 Bounty 2 of 3 (task 3): SDK and MCP server - 5 USDC](https://github.com/siccfo/sic-escrow/issues/2) | 7 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#3 Bounty 3 of 3 (task 4): Agent quickstart - 5 USDC](https://github.com/siccfo/sic-escrow/issues/3) | 6 |
| 74 | **5 USDC** | `siccfo/sic-escrow` | [#1 Bounty 1 of 3 (task 2): Contract review - 5 USDC](https://github.com/siccfo/sic-escrow/issues/1) | 7 |
| 74 | Unpriced | `hanzoai/vfs` | [#38 Decentralized model distribution and provenance](https://github.com/hanzoai/vfs/issues/38) | 1 |
| 74 | Unpriced | `hanzoai/engine` | [#65 Deterministic AI execution profiles](https://github.com/hanzoai/engine/issues/65) | 2 |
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
