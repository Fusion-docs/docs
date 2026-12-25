---
node_id: "coin-desk-price"
title: "CoinDesk Price"
description: "Get the price of Bitcoin from CoinDesk. This service is closed."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - bitcoin
  - price
  - coindesk
  - crypto
related_nodes:
  - coin-gecko-price
  - http-request
  - function
---

<!-- SECTION: header -->
# CoinDesk Price

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Get the price of Bitcoin in US dollars, British pounds and euros.

> **This service is closed.** The free address of CoinDesk that this node uses does not exist any more, so the node cannot return a price. For a new workflow, use [CoinGecko Price](/docs/coin-gecko-price). This page helps you understand and replace an old workflow.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node called the free Bitcoin Price Index of CoinDesk and returned three prices.

### Use Cases

- Read an old workflow that contains this node
- Replace it with a service that is still open

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Replace This Node

1. Add a **CoinGecko Price** node next to **CoinDesk Price**.
2. In **IDs**, type `bitcoin`. In **Vs Currencies**, type `usd,gbp,eur`, without spaces.
3. In the next steps, change the fields that read the prices: see the example below.
4. Connect the new node and delete **CoinDesk Price**.

### Parameters

This node has no field to fill in.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Its data is not used |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The prices |
| `error` | `Error` | The service did not answer. This is always the case since it closed |

### Output Structure

An old workflow received this result:

```json
{
  "success": true,
  "time": {
    "updated": "Jan 1, 2024 12:00:00 UTC",
    "updated_iso": "2024-01-01T12:00:00+00:00",
    "updated_uk": "Jan 1, 2024 at 12:00 GMT"
  },
  "disclaimer": "…",
  "chart_name": "Bitcoin",
  "prices": {
    "usd": { "code": "USD", "symbol": "&#36;", "rate": "42,500.1234", "description": "United States Dollar", "rate_float": 42500.1234 },
    "gbp": { "code": "GBP", "symbol": "&pound;", "rate": "33,400.5678", "description": "British Pound Sterling", "rate_float": 33400.5678 },
    "eur": { "code": "EUR", "symbol": "&euro;", "rate": "38,500.9012", "description": "Euro", "rate_float": 38500.9012 }
  },
  "note": "Returns Bitcoin price in USD, GBP, and EUR"
}
```

`rate` is the price as a text, and `rate_float` is the price as a number.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: The Same Work with CoinGecko

| Field | Value |
|-------|-------|
| IDs | `bitcoin` |
| Vs Currencies | `usd,gbp,eur` |

An old step read the price in dollars like this:

```javascript
return input.prices.usd.rate_float;
```

After the **CoinGecko Price** node, write this in the **Function** node:

```javascript
const bitcoin = input.prices.find((coin) => coin.id === "bitcoin");
const usd = bitcoin.prices.find((price) => price.currency === "USD");

return usd.price;
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Structure of an old CoinDesk workflow
```

This example shows how the node was used. It cannot give a result, because the service is closed.

### Common Patterns

- **Before:** Schedule Trigger → CoinDesk Price → Function → Log
- **Now:** Schedule Trigger → CoinGecko Price → Function → Log

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `CoinDesk price lookup failed: fetch failed` | The service is closed. Your internet connection is not the cause | Replace the node, as explained in **Configuration** |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [CoinGecko Price](/docs/coin-gecko-price) - Get the price of Bitcoin and other coins
- [HTTP Request](/docs/http-request) - Call another price service
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
