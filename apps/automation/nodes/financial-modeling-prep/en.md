---
node_id: "financial-modeling-prep"
title: "Financial Modeling Prep Node"
description: "Get a company profile (price, market cap, sector, CEO, identifiers…) from Financial Modeling Prep by stock ticker."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - financial-modeling-prep
  - fmp
  - stocks
  - finance
  - company-profile
related_nodes:
  - financial-ratio-analyzer
  - http-request
---

<!-- SECTION: overview -->
# Financial Modeling Prep Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Get the **company profile** of a listed company from **Financial Modeling Prep (FMP)** by its stock ticker (`AAPL`, `MSFT`…): name, price, currency, market cap, beta, sector, industry, CEO, employees, address, IPO date, logo and identifiers (CIK, ISIN, CUSIP).

> **⚠️ Legacy endpoint:** The node calls `https://financialmodelingprep.com/api/v3/profile/{ticker}`. FMP replaced the `/api/v3` routes with the **stable** API (`/stable/profile?symbol=…`). Since August 2025, legacy routes only work for **older eligible accounts**. With a key created after that date, the node fails with `401` or `403`. See Troubleshooting.

### Use Cases

- **Company sheet:** Fill a CRM or a sheet with sector, website and CEO from a ticker.
- **Watchlist:** Get price and market cap for a list of tickers each morning.
- **Research:** Send the company description to an LLM node for a summary.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `ticker` | `string` | Yes | Stock symbol, e.g. `AAPL`. Converted to upper case. If empty, the node uses the input when it is a string. |
| `apikey` | `string` | Yes | API key from [financialmodelingprep.com](https://site.financialmodelingprep.com/) (**Dashboard**). Sent in the URL as `?apikey=`. |

Request sent: `GET https://financialmodelingprep.com/api/v3/profile/{TICKER}?apikey=<apikey>`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Company profile (below). |
| `error` | `Error` | `Financial Modeling Prep lookup failed: <message>`. |

#### Output format (shortened)

```json
{
  "success": true,
  "ticker": "AAPL",
  "company_name": "Apple Inc.",
  "price": 254.63,
  "currency": "USD",
  "beta": 1.24,
  "market_cap": 3780000000000,
  "volume_avg": 54000000,
  "last_dividend": 1.04,
  "price_range": "169.21-260.10",
  "price_changes": -1.85,
  "exchange": "NASDAQ Global Select",
  "exchange_short_name": "NASDAQ",
  "industry": "Consumer Electronics",
  "sector": "Technology",
  "website": "https://www.apple.com",
  "description": "Apple Inc. designs, manufactures, and markets smartphones...",
  "ceo": "Mr. Timothy D. Cook",
  "country": "US",
  "full_time_employees": "164000",
  "phone": "(408) 996-1010",
  "address": "One Apple Park Way",
  "city": "Cupertino",
  "state": "CA",
  "zip": "95014",
  "ipo_date": "1980-12-12",
  "image": "https://images.financialmodelingprep.com/symbol/AAPL.png",
  "is_etf": false,
  "is_actively_trading": true,
  "identifiers": {
    "cik": "0000320193",
    "isin": "US0378331005",
    "cusip": "037833100"
  },
  "note": "Returns company profile and financial information"
}
```

Values are an example. Any missing or zero value is returned as `null` (for example a company with no dividend gets `last_dividend: null`, not `0`).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a company profile from FMP
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Financial Modeling Prep Node Node:** Gets the Apple company profile.
3. **Log Node:** Displays the result.

### Example Configurations

#### Profile of one company

```json
{
  "ticker": "AAPL",
  "apikey": "{{ secrets.FMP_API_KEY }}"
}
```

#### Ticker from the previous node

```json
{
  "ticker": "{{ input.symbol }}",
  "apikey": "{{ secrets.FMP_API_KEY }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The key is sent in the URL (`?apikey=`), so it can appear in proxy or server logs.
- Market data is for information only, not investment advice.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Financial Modeling Prep API error: 403` (or `401`) with a valid key
- **Cause:** The key belongs to an account created after FMP closed the legacy `/api/v3` routes (August 2025). Only eligible older accounts can still use them.
- **Solution:** No fix in the node. Call the stable endpoint with the HTTP Request node: `GET https://financialmodelingprep.com/stable/profile?symbol=AAPL&apikey=<key>`. Field names differ there (e.g. `marketCap`, `averageVolume`, `lastDividend`, `change` instead of `mktCap`, `volAvg`, `lastDiv`, `changes`).

#### `Financial Modeling Prep API error: 401`
- **Cause:** Invalid API key (FMP answers *Invalid API KEY*).
- **Solution:** Copy the key again from your FMP dashboard.

#### `No profile found for ticker: XYZ`
- **Cause:** Unknown ticker, or not covered by your plan.
- **Solution:** Check the symbol (use the exchange suffix for non-US stocks, e.g. `MC.PA`).

#### `Financial Modeling Prep API error: 429`
- **Cause:** Daily request limit of your plan reached.
- **Solution:** Wait for the reset or upgrade the plan.

#### Wrong ticker searched
- **Cause:** `ticker` is empty and the input is an object: the node then searches for `[OBJECT OBJECT]`.
- **Solution:** Always set `ticker`, e.g. `{{ input.symbol }}`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
