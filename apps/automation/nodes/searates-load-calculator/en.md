---
node_id: "searates-load-calculator"
title: "SeaRates Load Calculator"
description: "Calculate how to load cargo into a container with the SeaRates Load Calculator API."
category: "business-commerce"
subcategory: "logistics-supply-chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - searates
  - container
  - load-planning
  - logistics
related_nodes:
  - searates-freight-index
  - searates-geocoding
  - searates-booking
---

<!-- SECTION: header -->
# SeaRates Load Calculator

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Calculate the best way to load cargo into a container with the [SeaRates](https://www.searates.com) Load Calculator API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Load Calculator** node sends a container type and a list of cargo items to SeaRates, and returns the loading plan it calculates.

### Key Features

- **One operation:** `Calculate Load`
- **Cargo as JSON:** the cargo list is written as JSON text
- **Raw response:** the SeaRates JSON is returned as is, in `data`

### Use Cases

- Check that an order fits in one container
- Choose between a 20' and a 40' container
- Plan the loading before a booking

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | API key from your SeaRates account |
| `baseUrl` | `string` | ❌ No | `https://loadcalculator.searates.com/api/v2` | Base address of the API. Keep the default. |
| `operation` | `enum` | ✅ Yes | `Calculate Load` | Only `Calculate Load` |
| `containerType` | `string` | ❌ No | — | Container type, e.g. `20ST`, `40ST`, `40HC` |
| `cargoData` | `string` | ❌ No | — | Cargo items, as JSON text |

### What the Node Sends

`POST {baseUrl}/calculate`, with the key in the `X-API-KEY` header and this body:

```json
{
  "container_type": "<containerType>",
  "cargo": <cargoData parsed as JSON>
}
```

If `cargoData` is not valid JSON, it is sent as plain text. Empty fields are left out. The fields of each cargo item (sizes, weight, quantity…) must follow your SeaRates API documentation.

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

### Example: Boxes in a 20' Container

```json
{
  "apiKey": "{{ secrets.SEARATES_API_KEY }}",
  "operation": "Calculate Load",
  "containerType": "20ST",
  "cargoData": "[{\"name\":\"Box A\",\"length\":120,\"width\":80,\"height\":100,\"weight\":250,\"quantity\":10}]"
}
```

The item fields above are an example: use the names and units of the SeaRates API.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Calculate a container load with SeaRates
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **SeaRates Load Calculator** sends 10 boxes for a `20ST` container.
3. **Log** shows the loading plan.

Set your API key, then run the workflow.

### Common Patterns

- **Order → Load Calculator → Booking**: plan the container, then book it
- **Load Calculator → Freight Index**: choose the container, then compare its rates

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `SeaRates API key is required`

**Cause:** `apiKey` is empty.

**Solution:** Set the key, for example from a secret.

#### `HTTP error! status: 400` or `422`

**Cause:** `cargoData` is not valid JSON (sent as plain text), or an item field is missing.

**Solution:** Check the JSON with a validator and use the fields of the SeaRates API.

#### `HTTP error! status: 401` or `403`

**Cause:** The key is wrong or has no access to the Load Calculator API.

**Solution:** Check the key and your plan in the SeaRates account.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Freight Index](/docs/searates-freight-index) - Freight rates between two ports
- [SeaRates Geocoding](/docs/searates-geocoding) - Find cities, ports and airports
- [SeaRates Booking](/docs/searates-booking) - Book a shipment

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
