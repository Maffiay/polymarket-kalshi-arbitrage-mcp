# Polymarket & Kalshi Prediction Markets & Arbitrage API | MCP Server & Free Calculator

[![Apify Store](https://img.shields.io/badge/Apify_Store-Live_Actor_%235-00C853?style=flat-square)](https://apify.com/recallradar-hq/polymarket-kalshi-prediction-markets-arbitrage)
[![Glama MCP Directory](https://img.shields.io/badge/Glama_MCP-Connector-6366F1?style=flat-square)](https://glama.ai/mcp/connectors/com.apify.mcp/polymarket-and-kalshi-prediction-markets-and-arbitrage-mcp)
[![MCP Protocol](https://img.shields.io/badge/MCP_Streamable_HTTP-2025--03--26-0EA5E9?style=flat-square)](https://mcp.apify.com/?actors=recallradar-hq/polymarket-kalshi-prediction-markets-arbitrage)
[![Free Calculator](https://img.shields.io/badge/Browser_Calculator-Free_%240-10B981?style=flat-square)](https://maffiay.github.io/polymarket-kalshi-arbitrage-mcp/)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/maffiay/polymarket-kalshi-arbitrage-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-94A3B8?style=flat-square)](./LICENSE)

**Real-time unified prediction market odds, 24h probability shocks, and deterministic cross-venue Polymarket vs. Kalshi spread divergences — powered 100% by official zero-auth public APIs with Apify Standby REST, Streamable HTTP MCP, and a free browser fee calculator.**

> **[Try the Free Browser Arbitrage & Fee Curve Calculator (Zero Login)](https://maffiay.github.io/polymarket-kalshi-arbitrage-mcp/)** — Model exact `spread_bps`, Kalshi's `0.07 × P × (1 − P)` quadratic fee curve, Polymarket friction bps, `best_executable_pair_cost`, `net_edge_after_fees_est`, breakeven leg prices, and capital ROI directly in your browser. Includes verified `2026-12-26` live spreads (`210 bps`, `155 bps`, `140 bps`) with 1-click JSON/CSV export.

---

## Hosted Production Links & Directories

- **Free Interactive Browser Calculator**: https://maffiay.github.io/polymarket-kalshi-arbitrage-mcp/
- **Apify Store Actor (`$2.00 / 1,000 records` · `$0.01 / MCP query`)**: https://apify.com/recallradar-hq/polymarket-kalshi-prediction-markets-arbitrage
- **Apify Hosted Streamable HTTP MCP Gateway**: `https://mcp.apify.com/?actors=recallradar-hq/polymarket-kalshi-prediction-markets-arbitrage`
- **Apify Standby REST & MCP Endpoint**: `https://recallradar-hq--polymarket-kalshi-prediction-markets-arbitrage.apify.actor`
- **Glama MCP Directory**: https://glama.ai/mcp/connectors/com.apify.mcp/polymarket-and-kalshi-prediction-markets-and-arbitrage-mcp
- **Official MCP Registry Namespace**: `io.github.Maffiay/polymarket-kalshi-arbitrage-mcp` (see [`server.json`](./server.json))

> **Zero-Source-Leak Public Showcase**: This repository publishes the free interactive browser calculator (`docs/`), official MCP registry manifest (`server.json`), client configs (`mcp-client-configs/`), and free n8n Cloud workflow templates (`n8n-templates/`). The hosted production Actor runtime executes on Apify Cloud (`recallradar-hq/polymarket-kalshi-prediction-markets-arbitrage`, Actor ID `i0INwrMEAdBHKqwu9`, Build `1.0.1` / `k9mKBskJlqBc3uRaW`).

---

## Exposed MCP Tools (`POST /mcp`)

All 3 tools operate over Streamable HTTP MCP (`2025-03-26`, `2025-06-18`, `2024-11-05`) backed by official Polymarket Gamma API (`gamma-api.polymarket.com`) and Kalshi Trade API v2 (`api.elections.kalshi.com/trade-api/v2`) — zero anti-bot scraping, zero proxies, active 24/7 including weekends:

1. **`search_prediction_markets`** — Search and filter live open Polymarket and Kalshi contracts in one normalized schema by `venue`, `keyword`, `category`, `minVolume24h`, and `minLiquidity`, sorted by `volume24h`, `liquidity`, tightest `spread`, `movers`, or `closingSoon`.
2. **`find_polymarket_kalshi_spreads`** — Deterministically match equivalent open contracts across Polymarket and Kalshi and emit `spread_bps`, `kalshi_est_fee_bps` (`ceil(0.07 * P * (1-P) * 10000) / 10000`), `polymarket_est_fee_bps`, `net_edge_after_fees_est`, `best_executable_pair_cost`, `match_confidence`, and `resolution_risk_note`.
3. **`get_market_snapshot`** — Fetch live top-of-book bid/ask, implied YES/NO probabilities, 24h volume, liquidity/open interest, and official venue URL for a single Polymarket slug/ID or Kalshi ticker (e.g. `KXFRENCHPRES-27-MLEP`).

---

## Quick Connect: Claude Desktop, Cursor & Windsurf

Copy [`mcp-client-configs/claude-and-cursor.json`](./mcp-client-configs/claude-and-cursor.json) into your MCP client settings (free Apify accounts include **$5/month credits** — enough for ~500 MCP queries or ~2,400+ market records/month):

```json
{
  "mcpServers": {
    "polymarket-kalshi": {
      "url": "https://mcp.apify.com/?actors=recallradar-hq/polymarket-kalshi-prediction-markets-arbitrage",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Verify Live with MCP Inspector or `curl`

```bash
# 1. Launch the official MCP Inspector UI and connect to the Streamable HTTP URL:
#    https://mcp.apify.com/?actors=recallradar-hq/polymarket-kalshi-prediction-markets-arbitrage
npx @modelcontextprotocol/inspector

# 2. Or call JSON-RPC 2.0 tools/list directly on Standby /mcp:
curl -X POST "https://recallradar-hq--polymarket-kalshi-prediction-markets-arbitrage.apify.actor/mcp" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# 3. Call find_polymarket_kalshi_spreads via JSON-RPC 2.0:
curl -X POST "https://recallradar-hq--polymarket-kalshi-prediction-markets-arbitrage.apify.actor/mcp" \
  -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"find_polymarket_kalshi_spreads","arguments":{"minSpreadBps":50,"minMatchConfidence":0.6,"limit":10}}}'
```

---

## Standby REST API Endpoints

```bash
# 1. Scan live cross-venue Polymarket vs. Kalshi spread divergences
curl -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  "https://recallradar-hq--polymarket-kalshi-prediction-markets-arbitrage.apify.actor/api/v1/arbitrage?minSpreadBps=50&minMatchConfidence=0.60&polymarketFeeBps=20&limit=15"

# 2. Search unified Polymarket + Kalshi markets
curl -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  "https://recallradar-hq--polymarket-kalshi-prediction-markets-arbitrage.apify.actor/api/v1/markets?venue=both&keyword=Fed&limit=10"

# 3. Get top 24h implied-probability movers
curl -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  "https://recallradar-hq--polymarket-kalshi-prediction-markets-arbitrage.apify.actor/api/v1/movers?venue=both&minVolume24h=1000&limit=15"

# 4. Get a live single-market snapshot
curl -H "Authorization: Bearer YOUR_APIFY_TOKEN" \
  "https://recallradar-hq--polymarket-kalshi-prediction-markets-arbitrage.apify.actor/api/v1/snapshot?venue=kalshi&marketId=KXFRENCHPRES-27-MLEP"
```

---

## Verified Live Sample Output (`Snapshot: 2026-12-26T08:31Z`)

Captured live from Apify Cloud Run `LJmJjur9S8afjB9rk` (Dataset `ENOHWZEFKOPtR8lSJ`, 800 open contracts scanned in 6.0s at 256 MB RAM, 0 upstream errors):

```json
{
  "record_type": "arbitrage_pair",
  "pair_id": "will-gavin-newsom-win-the-2028-us-presidential-election__VS__KXPRESPERSON-28-GNEWS",
  "category": "Elections",
  "match_confidence": 0.8177,
  "arbitrage_signal": "POSITIVE_NET_EDGE_RESEARCH",
  "implied_direction": "BUY_POLYMARKET_YES_VS_KALSHI_NO",
  "polymarket_market_id": "will-gavin-newsom-win-the-2028-us-presidential-election",
  "kalshi_market_id": "KXPRESPERSON-28-GNEWS",
  "polymarket_title": "Will Gavin Newsom win the 2028 US Presidential Election?",
  "kalshi_title": "Who will win the next presidential election?",
  "outcome_label": "Gavin Newsom",
  "polymarket_yes_prob": 0.0635,
  "kalshi_yes_prob": 0.0845,
  "spread_prob": 0.021,
  "spread_bps": 210,
  "kalshi_est_fee_bps": 55,
  "polymarket_est_fee_bps": 20,
  "estimated_total_fee_bps": 75,
  "net_edge_after_fees_est": 0.0135,
  "net_edge_after_fees_bps": 135,
  "best_executable_pair_cost": 0.98,
  "executable_gross_edge_bps": 200,
  "polymarket_volume_24h_usd": 68271.83,
  "kalshi_volume_24h_usd": 22204.66,
  "polymarket_liquidity_usd": 558898.15,
  "kalshi_open_interest_usd": 3478115.89,
  "polymarket_url": "https://polymarket.com/event/presidential-election-winner-2028",
  "kalshi_url": "https://kalshi.com/markets/kxpresperson",
  "resolution_risk_note": "Polymarket and Kalshi use distinct settlement oracles, rule wording, expiration cutoffs, and fee schedules. Always verify official contract rules on both venues before making decisions.",
  "fetched_at_utc": "2026-12-26T08:31:43.917Z",
  "legal_disclaimer": "Informational public market data and mathematical probability comparison only. Not financial, investment, legal, or trading advice. Cross-venue spreads do not guarantee executable profit; fees, liquidity, slippage, and differing contract resolution rules apply."
}
```

---

## Free n8n Cloud Workflow Template Included

Import [`n8n-templates/polymarket-kalshi-arbitrage-alert.json`](./n8n-templates/polymarket-kalshi-arbitrage-alert.json) directly into n8n Cloud or self-hosted n8n:

- **100% Official Built-In Nodes (`n8n-nodes-base.*`)** — zero community packages, zero hardcoded secrets.
- Polls Standby `GET /api/v1/arbitrage` on a configurable schedule (24/7 including weekends).
- Filters strictly for `net_edge_after_fees_est >= 0.005` (`>= 50 bps` net research edge after Kalshi + Polymarket fee estimates).
- Routes formatted alerts (with official links + `resolution_risk_note`) to **Slack** and **Discord**, plus an **`Error Trigger`** branch for HTTP 402/timeout observability.

---

## Pay-Per-Event (PPE) Pricing on Apify

| Event Name | Usage | Price |
| :--- | :--- | :---: |
| `apify-actor-start` | Charged once per batch/scheduled run start | `$0.01 / start` |
| `market-record-emitted` | Charged per normalized market or arbitrage pair emitted | `$0.002 / record` (`$2.00 / 1,000`) |
| `mcp-tool-query` | Flat fee per MCP `tools/call` query in Standby mode | `$0.01 / query` |

New Apify accounts include **$5.00/month in free usage credits** — enough to test live Standby REST, MCP, and n8n alerts immediately.

---

## Legal Disclaimer & Resolution-Risk Notice

> **Informational Data Only — Not Financial Advice**: This repository, the free browser calculator, the n8n workflow template, and the hosted Apify Actor aggregate publicly available prediction market metadata and perform mathematical probability & fee comparisons only. Nothing here constitutes financial, investment, legal, or trading advice, and no output guarantees executable arbitrage or profit. Polymarket (UMA oracle) and Kalshi (CFTC-regulated exchange) frequently use different settlement criteria, rule wording, expiration cutoffs, fee schedules, liquidity depth, and jurisdictional restrictions. Always verify official contract specifications directly on Polymarket and Kalshi before making any trading or research decisions.
