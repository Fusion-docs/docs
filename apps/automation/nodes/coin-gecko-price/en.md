---
node_id: "coin-gecko-price"
title: "CoinGecko Price"
description: "Get the current price of cryptocurrencies in dollars, euros, dirhams and other currencies."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - crypto
  - bitcoin
  - price
  - currency
  - coingecko
related_nodes:
  - if-else
  - function
  - http-request
---

<!-- SECTION: header -->
# CoinGecko Price

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Get the price of one or more cryptocurrencies from [CoinGecko](https://www.coingecko.com). The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Give the coins and the currencies. The node returns the current price of each coin in each currency, in one request.

### Key Features

- **Several coins at once:** Separate them with commas
- **Many currencies:** `usd`, `eur`, `mad`, `gbp` and others
- **No key:** The public service of CoinGecko is used

### Use Cases

- Send the price of Bitcoin every morning
- Receive an alert when a price is below a limit
- Save prices in a table to follow them

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **CoinGecko Price** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **CoinGecko Price** node and type `bitcoin,ethereum` in **IDs**.
3. Type `usd,eur` in **Vs Currencies** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The prices appear in the **Log** node, in `prices`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| IDs | `ids` | `string` | ✅ Yes | — | The CoinGecko IDs of the coins, separated by commas |
| Vs Currencies | `vs_currencies` | `string` | ❌ No | `usd` | The codes of the currencies, separated by commas |

### Find the ID of a Coin

The ID is not the symbol: Bitcoin is `bitcoin`, not `BTC`.

| Coin | ID |
|------|----|
| Bitcoin (BTC) | `bitcoin` |
| Ethereum (ETH) | `ethereum` |
| Solana (SOL) | `solana` |
| Tether (USDT) | `tether` |

For another coin, open its page on [coingecko.com](https://www.coingecko.com). The ID is written in the information of the coin, next to **API ID**.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The prices |
| `error` | `Error` | The IDs are missing, or the service refused the request |

### Output Structure

```json
{
  "success": true,
  "query": { "ids": "bitcoin,ethereum", "vs_currencies": "usd,eur" },
  "prices": [
    {
      "id": "bitcoin",
      "prices": [
        { "currency": "USD", "price": 46907 },
        { "currency": "EUR", "price": 43948 }
      ]
    },
    {
      "id": "ethereum",
      "prices": [
        { "currency": "USD", "price": 1511 },
        { "currency": "EUR", "price": 1415.69 }
      ]
    }
  ],
  "note": "Prices are in the specified vs_currencies"
}
```

| Field | Description |
|-------|-------------|
| `query` | The values you gave |
| `prices` | One item per coin found |
| `prices[].id` | The ID of the coin |
| `prices[].prices` | One item per currency, with its code and the price. The order can change |
| `note` | Always the same text |

A coin or a currency that CoinGecko does not know is not in the result.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Bitcoin in Dirhams

```json
{
  "ids": "bitcoin",
  "vs_currencies": "mad"
}
```

`prices` has one coin with one price, in `MAD`.

---

### Example: Get Only the Number

1. Ask for one coin in one currency, such as `bitcoin` and `usd`.
2. Add a **Function** node after **CoinGecko Price**:

```javascript
return { bitcoin: input.prices[0].prices[0].price };
```

Result, for the price above: `{ "bitcoin": 46907 }`

---

### Example: Price Alert

1. Get the number as in the example before.
2. Add an **If-Else** node after it, with your limit in **Condition**:

```javascript
input.bitcoin < 40000
```

3. Connect its `true` output to the node that sends your message.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the price of Bitcoin and Ethereum
```

Start the workflow, then click the **Manual Trigger**. The prices appear in the **Log** node, in `prices`.

### Common Patterns

- **Daily price:** a trigger every morning → CoinGecko Price → Function → send the message
- **Price alert:** CoinGecko Price → Function → If-Else → send a message

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `prices` is empty

**Cause:** The ID is not known, often because the symbol was typed.

**Solution:** Type `bitcoin`, not `BTC`. See **Find the ID of a Coin**.

#### The node fails with `429`

**Cause:** Too many requests were sent to CoinGecko in a short time.

**Solution:** Wait a little, then try again. Do not run the workflow in a fast loop.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `ids: String is required` | **IDs** is empty | Type at least one ID |
| `ids: Invalid string` | The value chosen with **Expression** is not a text, for example a list | Give a text with commas: `bitcoin,ethereum` |
| `CoinGecko price lookup failed: CoinGecko API error: 429` | Too many requests in a short time | Wait one minute, then try again. Ask for several coins in one request |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Continue only when a condition is true
- [Function](/docs/function) - Change the data with your own code
- [HTTP Request](/docs/http-request) - Call another service

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
