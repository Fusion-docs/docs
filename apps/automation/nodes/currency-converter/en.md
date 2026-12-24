---
node_id: "currency-converter"
title: "Currency Converter"
description: "Convert an amount between currencies and get the latest or historical exchange rates from ExchangeRate-API."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - currency
  - exchange-rate
  - finance
  - conversion
related_nodes:
  - date-calculator
  - function
  - http-request
---

<!-- SECTION: overview -->
# Currency Converter

> **Category:** Business & Commerce &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Convert an **amount** from one currency to another, list the **latest exchange rates** of a currency, or get the rates of a **past date**. Rates come from **ExchangeRate-API**. Conversion and latest rates work **without a key**; historical rates need a paid key.

### Use Cases

- **Invoices and quotes:** Show prices in the client's currency.
- **Reporting:** Convert sales in several currencies to one base currency.
- **Accounting:** Get the rate of the day of a transaction.
- **Alerts:** Check a rate every day and notify when it passes a threshold.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Only for `getHistoricalRates` | ExchangeRate-API key. Leave empty to use the free endpoint (rates updated once a day). |

Get a key at **exchangerate-api.com** (free plan available). Historical rates need a **Pro, Business or Volume** plan.

### Parameters

| Parameter | Type | Operation | Default | Description |
|-----------|------|-----------|---------|-------------|
| `operation` | `enum` | all | `convert` | `convert`, `getLatestRates` or `getHistoricalRates`. |
| `amount` | `number` | `convert` | `1` | Amount to convert. |
| `from` | `string` | `convert` | `USD` | Source currency code (ISO 4217), e.g. `USD`. |
| `to` | `string` | `convert` | `EUR` | Target currency code, e.g. `MAD`. |
| `baseCurrency` | `string` | `getLatestRates`, `getHistoricalRates` | `USD` | Currency the rates are given for. |
| `date` | `string` | `getHistoricalRates` | — | Date of the rates, `YYYY-MM-DD`. |

Use **upper-case** codes (`EUR`, not `eur`).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.total }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result (see below). `success` is `true` when it worked. When something is wrong (unknown currency, missing key or date), the node answers here with `success: false` and an `error` message. |

### Output Examples

Rate values below are examples.

#### convert

```json
{
  "success": true,
  "from": {
    "currency": "USD",
    "amount": 100
  },
  "to": {
    "currency": "EUR",
    "amount": 86
  },
  "rate": 0.86,
  "date": "2026-12-24",
  "formatted": "100 USD = 86.00 EUR"
}
```

`to.amount` is not rounded; `formatted` shows it with 2 decimals.

#### getLatestRates

```json
{
  "success": true,
  "base": "USD",
  "date": "2026-12-24",
  "rates": {
    "USD": 1,
    "EUR": 0.86,
    "GBP": 0.75,
    "MAD": 9.21,
    "JPY": 156.4
  }
}
```

(The real list has about 160 currencies.)

#### getHistoricalRates

```json
{
  "success": true,
  "base": "USD",
  "date": "2026-01-15",
  "rates": {
    "USD": 1,
    "EUR": 0.86,
    "GBP": 0.74,
    "MAD": 9.15
  }
}
```

#### Error

```json
{
  "success": false,
  "error": "Currency XYZ not found"
}
```

With an API key, `date` is the last update time given by the API, e.g. `Thu, 24 Dec 2026 00:00:01 +0000`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Convert USD to EUR
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Currency Converter Node:** Converts the amount.
3. **Log Node:** Displays the result.

### Example Configurations

#### Convert 100 USD to EUR

```json
{
  "operation": "convert",
  "amount": 100,
  "from": "USD",
  "to": "EUR"
}
```

#### Latest rates for MAD

```json
{
  "operation": "getLatestRates",
  "baseCurrency": "MAD"
}
```

#### Rates of a past date

```json
{
  "operation": "getHistoricalRates",
  "baseCurrency": "USD",
  "date": "2026-01-15",
  "apiKey": "{{ secrets.EXCHANGERATE_API_KEY }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The key is sent in the request URL: do not log the URLs.
- Rates are indicative market rates, not the rate a bank will apply. Check them before legal or accounting use.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Currency XYZ not found`
- **Cause:** `to` is not a supported code, or is in lower case.
- **Solution:** Use an upper-case ISO 4217 code, e.g. `EUR`.

#### `Cannot read properties of undefined`
- **Cause:** The API answered with an error instead of rates: wrong `from` / `baseCurrency`, invalid or inactive key, or quota reached.
- **Solution:** Check the codes and the key in your ExchangeRate-API dashboard.

#### `API key required for historical data`
- **Cause:** `getHistoricalRates` without `apiKey`.
- **Solution:** Set a key from a plan that includes historical data.

#### `Date is required for historical rates`
- **Cause:** `date` is empty.
- **Solution:** Set a date as `YYYY-MM-DD`.

#### `rates` is empty for a historical date
- **Cause:** The plan does not include historical data, or the date is not available.
- **Solution:** Check your plan, or use another date.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-24 | Rewritten: real parameters (`operation`, `from`, `to`, `baseCurrency`, `apiKey`), output examples for each operation, example workflow |
| 1.0.0 | 2026-08-06 | Initial documentation |

<!-- /SECTION: changelog -->
