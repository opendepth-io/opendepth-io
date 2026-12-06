# OpenDepth

**Multi-venue CEX & Perp DEX cryptocurrency market microstructure terminal, 1-second time-weighted orderbook depth analytics, whale anomaly radar, cross-venue carry matrix, zero look-ahead aligned backtester, and native MCP server.**

[Website](https://opendepth.io) · [Market Radar & Carry](https://opendepth.io/market) · [BTC Terminal](https://opendepth.io/trade/btc) · [Docs (EN)](https://opendepth.io/docs) · [中文文档](https://opendepth.io/zh/docs) · [MCP & API](https://opendepth.io/docs/mcp) · [X @opendepth_io](https://x.com/opendepth_io) · [Telegram](https://t.me/opendepth_io_bot)

---

## What OpenDepth Builds

| Capability | Specification |
|---|---|
| **CEX & Perp DEX Coverage** | Continuously expanding multi-venue coverage across major **CEXs & Perp DEXs** (currently live on **Binance, OKX, Bybit, Bitget, Hyperliquid, and Aster** — `6,000+` production perpetual and spot markets, with more venues continuously added into one unified schema) |
| **Raw-Trade Bars** | Aggregated directly from raw execution fills on strict UTC boundaries across 12 timeframes (`1m`–`1w`), published 6–9s past minute close |
| **Orderbook Depth** | **1-second time-weighted** bid/ask liquidity at `±20`, `±100`, `±200`, and `±500 bps`, passive wall absorption, refill latency, T1 sweep impact, and `book_complete_bps` completeness gating |
| **Strategy Schema** | **75 microstructure fields** (54 stored columns + 21 derived ratios) and **33 converged quantitative indicators** |
| **Aligned Backtests** | Single deterministic engine across backtests, 5×5 parameter sweeps, paper portfolios, and live execution: next-bar-open fills, 1m intra-bar SL/TP disambiguation, book-impact slippage, real funding settlements, and **delisted contract retention** (survivorship-bias-free) |
| **AI & MCP Native** | JSON-RPC 2.0 Streamable HTTP MCP Server (`https://api.opendepth.io/api/mcp`) with **4 zero-auth public tools** + 4 scoped `odk_` tools, OpenAPI 3.1 (`https://api.opendepth.io/openapi.json`), and EIP-3009 x402 v2 gasless USDC billing |
| **Security Model** | Strictly **non-custodial** — zero fund custody, never requests withdrawal permissions, Read-Only first onboarding, scoped `odk_` keys, Portfolio Kill-Switch, and atomic dual-leg carry unwind |

---

## Featured Open-Source Repository

- **[`opendepth-io/opendepth-mcp`](https://github.com/opendepth-io/opendepth-mcp)** — Official Model Context Protocol (MCP) client configurations (Claude Desktop, Cursor, Windsurf, VS Code, Claude Code), `server.json` registry manifest, and zero-dependency Node.js / Python / curl examples for OpenDepth's free public CEX & Perp DEX market-microstructure API and MCP Server.

---

## Public Documentation & Machine-Readable Discovery

- **User & Quant Guide**: [opendepth.io/docs](https://opendepth.io/docs) ([中文](https://opendepth.io/zh/docs))
- **Data & Backtest Methodology**: [opendepth.io/docs/methodology](https://opendepth.io/docs/methodology) ([中文](https://opendepth.io/zh/docs/methodology))
- **75 Fields & 33 Indicators Dictionary**: [opendepth.io/docs/indicators](https://opendepth.io/docs/indicators) ([中文](https://opendepth.io/zh/docs/indicators))
- **MCP Server & Public API**: [opendepth.io/docs/mcp](https://opendepth.io/docs/mcp) ([中文](https://opendepth.io/zh/docs/mcp))
- **Non-Custodial Security Architecture**: [opendepth.io/security](https://opendepth.io/security) ([中文](https://opendepth.io/zh/security))
- **Pricing (Free Public Data / Plus / Pro)**: [opendepth.io/pricing](https://opendepth.io/pricing) ([中文](https://opendepth.io/zh/pricing))
- **Machine-Readable Endpoints**:
  - MCP Server (Streamable HTTP): `https://api.opendepth.io/api/mcp`
  - OpenAPI 3.1 Spec: `https://api.opendepth.io/openapi.json`
  - MCP Discovery Manifest: `https://opendepth.io/.well-known/mcp.json`
  - LLM Context Index: `https://opendepth.io/llms.txt` · `https://opendepth.io/llms-full.txt`

---

## Contact

- Website: [https://opendepth.io](https://opendepth.io)
- X (Twitter): [@opendepth_io](https://x.com/opendepth_io)
- Telegram Bot: [@opendepth_io_bot](https://t.me/opendepth_io_bot)
- Email: `operation@opendepth.io`
