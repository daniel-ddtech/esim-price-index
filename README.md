# World 10 GB Travel eSIM Price Index & MCP Server (`esimcharts.com`)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Live Dataset](https://img.shields.io/badge/Live%20Index-esimcharts.com-blue)](https://esimcharts.com/en/esim-prices-worldwide)
[![MCP Server](https://img.shields.io/badge/MCP-Streamable%20HTTP-green)](https://esimcharts.com/mcp)
[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=eSIM%20Charts&connectorUrl=https%3A%2F%2Fesimcharts.com%2Fmcp)

Open dataset and public Model Context Protocol (MCP) server for **travel eSIM data prices worldwide**, published by [eSIM Charts](https://esimcharts.com/en).

Every day, eSIM Charts checks **46,900+ active travel eSIM data plans** across **143 destinations** and **33+ independent eSIM providers** directly from provider feeds and public destination pages. Sort order is strictly by price with zero paid placements.

---

## Live Auto-Updating World Map & CSV (CC BY 4.0)

You can embed the auto-updating SVG world map directly (no scripts, refreshed daily) or download the latest CSV directly from `esimcharts.com`:

- **Live World Map (EN SVG):** `https://esimcharts.com/en/data/esim-prices-worldwide.svg`
- **Live Dataset (EN CSV):** `https://esimcharts.com/en/data/esim-prices-worldwide.csv`
- **Live World Map (DE SVG):** `https://esimcharts.com/daten/esim-preise-weltweit.svg`
- **Live Dataset (DE CSV, semicolon-delimited for Excel):** `https://esimcharts.com/daten/esim-preise-weltweit.csv`
- **Snapshot in this repo:** [`data/esim-prices-worldwide.csv`](data/esim-prices-worldwide.csv) (2026-12-24, 133 countries & territories)

### Embed HTML snippet

```html
<figure>
  <a href="https://esimcharts.com/en/esim-prices-worldwide">
    <img
      src="https://esimcharts.com/en/data/esim-prices-worldwide.svg"
      alt="World 10 GB travel eSIM price map by country (daily updated)"
      loading="lazy"
    />
  </a>
  <figcaption>
    Source: <a href="https://esimcharts.com/en/esim-prices-worldwide">eSIM Charts World 10 GB eSIM Price Index</a> (CC BY 4.0)
  </figcaption>
</figure>
```

---

## Snapshot Highlights (2026-12-24, 10 GB / 14+ Days)

### Cheapest Destinations for 10 GB Travel eSIM Data

| Rank | Country | ISO | Cheapest 10 GB (EUR) | Cheapest 10 GB (USD) | Provider | Live Comparison |
| ---: | --- | --- | ---: | ---: | --- | --- |
| 1 | Singapore | `SG` | €2.88 | $3.07 | Corelinx | [esimcharts.com/en/esim-singapore](https://esimcharts.com/en/esim-singapore) |
| 2 | Malaysia | `MY` | €3.25 | $3.47 | Roamify | [esimcharts.com/en/esim-malaysia](https://esimcharts.com/en/esim-malaysia) |
| 3 | Germany | `DE` | €3.42 | $3.65 | Corelinx | [esimcharts.com/en/esim-germany](https://esimcharts.com/en/esim-germany) |
| 4 | Finland | `FI` | €3.70 | $3.95 | Corelinx | [esimcharts.com/en/esim-finland](https://esimcharts.com/en/esim-finland) |
| 4 | Norway | `NO` | €3.70 | $3.95 | Corelinx | [esimcharts.com/en/esim-norway](https://esimcharts.com/en/esim-norway) |
| 6 | Switzerland | `CH` | €3.72 | $3.97 | Corelinx | [esimcharts.com/en/esim-switzerland](https://esimcharts.com/en/esim-switzerland) |
| 7 | Turkey | `TR` | €3.75 | $4.00 | Corelinx | [esimcharts.com/en/esim-turkey](https://esimcharts.com/en/esim-turkey) |
| 8 | Martinique | `MQ` | €3.93 | $4.20 | Corelinx | [esimcharts.com/en/esim-martinique](https://esimcharts.com/en/esim-martinique) |
| 9 | United Kingdom | `GB` | €4.08 | $4.36 | Voyafi | [esimcharts.com/en/esim-united-kingdom](https://esimcharts.com/en/esim-united-kingdom) |
| 10 | Vietnam | `VN` | €4.13 | $4.41 | Corelinx | [esimcharts.com/en/esim-vietnam](https://esimcharts.com/en/esim-vietnam) |

### Most Expensive Destinations for 10 GB Travel eSIM Data

| Rank | Country | ISO | Cheapest 10 GB (EUR) | Cheapest 10 GB (USD) | Provider | Live Comparison |
| ---: | --- | --- | ---: | ---: | --- | --- |
| 133 | Maldives | `MV` | €39.32 | $41.99 | Pocket eSIM | [esimcharts.com/en/esim-maldives](https://esimcharts.com/en/esim-maldives) |
| 132 | Cape Verde | `CV` | €38.86 | $41.49 | Nimbus | [esimcharts.com/en/esim-cape-verde](https://esimcharts.com/en/esim-cape-verde) |
| 131 | Curaçao | `CW` | €38.21 | $40.80 | Simbye | [esimcharts.com/en/esim-curacao](https://esimcharts.com/en/esim-curacao) |
| 130 | French Polynesia | `PF` | €34.50 | $36.84 | Roam2Go | [esimcharts.com/en/esim-french-polynesia](https://esimcharts.com/en/esim-french-polynesia) |
| 129 | Aruba | `AW` | €29.50 | $31.50 | Roam2Go | [esimcharts.com/en/esim-aruba](https://esimcharts.com/en/esim-aruba) |

---

## Public MCP Server (`https://esimcharts.com/mcp`)

eSIM Charts operates a free, unauthenticated **Streamable HTTP MCP server** for AI assistants and agents (no API key required):

- **Endpoint:** `https://esimcharts.com/mcp`
- **Transport:** Streamable HTTP (`POST` JSON-RPC 2.0)
- **LLM Directory / Context:** `https://esimcharts.com/llms.txt`
- **Tools exposed:**
  - `find_esim_plans` — Compare live travel eSIM plans by `destination` (ISO code, country name in 23 languages, or region), `data_gb`, `days`, `unlimited_only`, `language`, and `currency`.
  - `list_esim_destinations` — List all 143 supported countries and regions with live plan coverage.

### MCP Client Configuration (`mcp.json`)

```json
{
  "mcpServers": {
    "esim-charts": {
      "type": "http",
      "url": "https://esimcharts.com/mcp"
    }
  }
}
```

### Quick `curl` test

```bash
curl -s -X POST https://esimcharts.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

---

## Live Index Editions (11 Languages)

- **English:** https://esimcharts.com/en/esim-prices-worldwide
- **Deutsch:** https://esimcharts.com/esim-preise-weltweit
- **Français:** https://esimcharts.com/fr/prix-esim-monde
- **Español:** https://esimcharts.com/es/precios-esim-mundo
- **Italiano:** https://esimcharts.com/it/prezzi-esim-mondo
- **Nederlands:** https://esimcharts.com/nl/esim-prijzen-wereldwijd
- **Polski:** https://esimcharts.com/pl/ceny-esim-na-swiecie
- **Türkçe:** https://esimcharts.com/tr/dunya-esim-fiyatlari
- **日本語:** https://esimcharts.com/ja/esim-prices-worldwide
- **Português:** https://esimcharts.com/pt/precos-esim-mundo
- **한국어:** https://esimcharts.com/ko/esim-prices-worldwide

---

## Methodology & License

- **Benchmark:** Lowest price per country for a travel eSIM data plan providing at least **10 GB** valid for at least **14 days**, read within the last 48 hours from provider feeds and public country plan pages.
- **Currency conversion:** Daily ECB reference exchange rates.
- **License:** Creative Commons Attribution 4.0 International (**CC BY 4.0**). Free to use, remix, chart, and republish with attribution linking to [eSIM Charts](https://esimcharts.com/en/esim-prices-worldwide).
