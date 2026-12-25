---
node_id: "searates-freight-index"
title: "SeaRates Freight Index"
description: "Get the list of carriers and the daily freight rates between two ports with the SeaRates Freight Index API."
category: "business-commerce"
subcategory: "logistics-supply-chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - searates
  - freight
  - shipping
  - logistics
related_nodes:
  - searates-geocoding
  - searates-load-calculator
  - searates-distance
---

<!-- SECTION: header -->
# SeaRates Freight Index

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Get the daily changes of sea freight market rates with the [SeaRates](https://www.searates.com) Freight Index API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Freight Index** node calls the SeaRates Freight Index API with your API key. It can list the carriers known by SeaRates, or return the freight rates between an origin port and a destination port.

### Key Features

- **Two operations:** `Get Carriers` and `Get Freight Index`
- **Container filter:** rates for one container type, e.g. `40HC`
- **Raw response:** the SeaRates JSON is returned as is, in `data`

### Use Cases

- Follow the price of a trade lane every day
- Compare rates before booking a shipment
- Fill a list of carriers for a form or a report

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | API key from your SeaRates account |
| `baseUrl` | `string` | ❌ No | `https://rates.searates.com/api/v1/freight-index` | Base address of the API. Keep the default. |
| `operation` | `enum` | ✅ Yes | `Get Carriers` | `Get Carriers` or `Get Freight Index` |
| `origin` | `string` | For `Get Freight Index` | — | Origin port |
| `destination` | `string` | For `Get Freight Index` | — | Destination port |
| `containerType` | `string` | ❌ No | — | Container type, e.g. `20ST`, `40ST`, `40HC` |

`origin`, `destination` and `containerType` are shown only when `operation` is `Get Freight Index`.

### Operations

| Operation | Request sent | Parameters used |
|-----------|--------------|-----------------|
| `Get Carriers` | `GET {baseUrl}/dictionary/carriers` | `apiKey` |
| `Get Freight Index` | `GET {baseUrl}/rates` | `apiKey`, `origin`, `destination`, `containerType` |

The API key is sent in the URL as `api_key`. Write the ports in the format SeaRates expects (see your SeaRates API documentation).

### API Key

Sign in to your SeaRates account, open the API section, and copy the key of the Freight Index API. Store it in Fusion's **Secrets** vault.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is not used, except through expressions in the parameters. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `data` (SeaRates response) and `statusCode` |
| `error` | `object` | Emitted when the key is missing or the API call fails |

### Output Example

```json
{
  "success": true,
  "data": {
    "...": "SeaRates response, unchanged"
  },
  "statusCode": 200
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: List the Carriers

```json
{
  "apiKey": "{{ secrets.SEARATES_API_KEY }}",
  "operation": "Get Carriers"
}
```

### Example 2: Rates from Shanghai to Rotterdam in 40HC

```json
{
  "apiKey": "{{ secrets.SEARATES_API_KEY }}",
  "operation": "Get Freight Index",
  "origin": "CNSHA",
  "destination": "NLRTM",
  "containerType": "40HC"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get SeaRates freight rates
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **SeaRates Freight Index** gets the rates from `CNSHA` to `NLRTM` for `40HC`.
3. **Log** shows the response.

Set your API key, then run the workflow.

### Common Patterns

- **Schedule → Freight Index → Database**: save the rates of a lane every day
- **Geocoding → Freight Index**: find a port, then get its rates

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `SeaRates API key is required`

**Cause:** `apiKey` is empty.

**Solution:** Set the key, for example from a secret.

#### `origin and destination are required for Get Freight Index`

**Cause:** One of the two ports is empty.

**Solution:** Fill `origin` and `destination`.

#### `HTTP error! status: 401` or `403`

**Cause:** The key is wrong, expired, or has no access to the Freight Index API.

**Solution:** Check the key and your plan in the SeaRates account.

#### `HTTP error! status: 404`

**Cause:** `baseUrl` was changed, or the port is not known.

**Solution:** Use the default `baseUrl` and check the port codes.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Geocoding](/docs/searates-geocoding) - Find cities, ports and airports
- [SeaRates Load Calculator](/docs/searates-load-calculator) - Plan the loading of a container
- [SeaRates Distance](/docs/searates-distance) - Get the distance between two places

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
