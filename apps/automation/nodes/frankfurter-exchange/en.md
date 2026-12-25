---
node_id: "frankfurter-exchange"
title: "Frankfurter Exchange Node"
description: "Get the latest exchange rates published by the European Central Bank (ECB) with the free Frankfurter API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - frankfurter
  - exchange-rates
  - currency
  - ecb
  - finance
related_nodes:
  - currency-converter
  - http-request
---

<!-- SECTION: overview -->
# Frankfurter Exchange Node

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Get the **latest exchange rates** from one base currency to one or more currencies with **Frankfurter**, a free open-source API that serves the reference rates of the **European Central Bank (ECB)**.

No API key is needed. Rates are updated once per working day, around 16:00 CET. On weekends and ECB holidays you get the last published rates (the `date` field shows which day).

### Use Cases

- **Invoices:** Convert amounts in EUR to USD or GBP with the rate of the day.
- **Price lists:** Update prices in several currencies every morning.
- **Reports:** Log the daily EUR/USD rate in a sheet.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `from` | `string` | No | `EUR` | Base currency (ISO code). |
| `to` | `string` | No | `USD` | One or more target currencies, separated by commas, e.g. `USD,GBP,JPY`. |

Codes are converted to upper case. The base currency must not appear in `to`.

### Supported currencies

Only the 30 currencies of the ECB reference rates: AUD, BRL, CAD, CHF, CNY, CZK, DKK, EUR, GBP, HKD, HUF, IDR, ILS, INR, ISK, JPY, KRW, MXN, MYR, NOK, NZD, PHP, PLN, RON, SEK, SGD, THB, TRY, USD, ZAR.

> **Note:** The field help shows `USD,MAD` as an example, but the Moroccan dirham (**MAD**) is **not** published by the ECB. With `to: MAD` alone the node fails (404); with `USD,MAD` it silently returns only `USD`.

Request sent: `GET https://api.frankfurter.app/latest?from=<from>&to=<to>`. This old address now redirects to `https://api.frankfurter.dev/v1/latest`, which answers the same way.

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
| `success` | `object` | Rates (below). |
| `error` | `Error` | `Frankfurter exchange rate lookup failed: Frankfurter API error: <status>`. |

#### Output format (`from: USD`, `to: EUR,GBP,JPY`, tested)

```json
{
  "success": true,
  "base": "USD",
  "date": "2026-12-24",
  "amount": 1,
  "rates": {
    "EUR": 0.93502,
    "GBP": 0.78278,
    "JPY": 161.95
  },
  "note": "Rates are from European Central Bank (ECB)"
}
```

| Field | Description |
|-------|-------------|
| `base` | Base currency. |
| `date` | Day of the ECB publication used. |
| `amount` | Always `1`: rates are for 1 unit of the base currency. |
| `rates` | Target currency → rate. Multiply an amount by the rate to convert it. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the latest EUR exchange rates
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Frankfurter Exchange Node Node:** Gets today's EUR rates for USD and GBP.
3. **Log Node:** Displays the result.

### Example Configurations

#### EUR to USD and GBP

```json
{
  "from": "EUR",
  "to": "USD,GBP"
}
```

#### USD to several currencies

```json
{
  "from": "USD",
  "to": "EUR,GBP,JPY,CAD"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- No credentials are used. The API is public.
- ECB rates are reference rates for information, not the rates a bank or card provider will charge.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Frankfurter API error: 404`
- **Cause:** A currency is not in the ECB list (for example `MAD`, `AED`, `XOF`) or the code is wrong.
- **Solution:** Use only the supported currencies listed above. For other currencies, use the **Currency Converter** node.

#### `Frankfurter API error: 422`
- **Cause:** The base currency is also in `to` (e.g. `from: EUR`, `to: EUR`), which the API calls *bad currency pair*.
- **Solution:** Remove the base currency from `to`.

#### A currency is missing from `rates`
- **Cause:** In a list, unsupported currencies are ignored without error.
- **Solution:** Check the code against the supported list.

#### `date` is not today
- **Cause:** The ECB does not publish on weekends and holidays, and publishes around 16:00 CET.
- **Solution:** This is normal; the last published rates are returned.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
