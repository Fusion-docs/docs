---
node_id: "searates-geocoding"
title: "SeaRates Geocoding"
description: "Find cities, sea ports and airports by name, then get the details of a place, with the SeaRates Geocoding API."
category: "business-commerce"
subcategory: "logistics-supply-chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - searates
  - geocoding
  - ports
  - logistics
related_nodes:
  - searates-freight-index
  - searates-load-calculator
  - searates-world-sea-ports
---

<!-- SECTION: header -->
# SeaRates Geocoding

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Find cities, sea ports and airports with the [SeaRates](https://www.searates.com) Geocoding API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Geocoding** node searches places by name (`Autocomplete`), then gets the details of one place from its ID (`Lookup`).

### Key Features

- **Autocomplete:** places that match a text, filtered by country and region
- **Lookup:** details of one place from its ID
- **Raw response:** the SeaRates JSON is returned as is, in `data`

### Use Cases

- Find the ID of a port before other SeaRates calls
- Suggest places in a form while the user types
- Get the coordinates of a city or an airport

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ❌ No | — | API key from your SeaRates account (see the note below) |
| `baseUrl` | `string` | ❌ No | `https://geocoding.searates.com` | Base address of the API. Keep the default. |
| `operation` | `enum` | ✅ Yes | `Autocomplete` | `Autocomplete` or `Lookup` |
| `query` | `string` | ❌ No | — | Place to search for, e.g. `Rotterdam` (`Autocomplete`) |
| `countryCode` | `string` | ❌ No | — | Two-letter country code, e.g. `NL` (`Autocomplete`) |
| `adminCode` | `string` | ❌ No | — | Region code. Used only with `countryCode` (`Autocomplete`) |
| `locationId` | `string` | For `Lookup` | — | ID of the place, from an `Autocomplete` result |

### Operations

| Operation | Request sent | Body |
|-----------|--------------|------|
| `Autocomplete` | `POST {baseUrl}/geo/autocomplete` | `{ "query", "country": { "code" }, "admin": { "code" } }` (empty fields left out) |
| `Lookup` | `POST {baseUrl}/geo/lookup` | `{ "id": locationId }` |

> **Note:** in this version the node does **not** send `apiKey` to SeaRates. If your SeaRates account asks for a key on this API, the calls fail with `401` or `403`.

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
| `error` | `object` | Emitted when `locationId` is missing for `Lookup` or the API call fails |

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

### Example 1: Search "Rotterdam" in the Netherlands

```json
{
  "operation": "Autocomplete",
  "query": "Rotterdam",
  "countryCode": "NL"
}
```

### Example 2: Details of a Place

```json
{
  "operation": "Lookup",
  "locationId": "{{ input.data.id }}"
}
```

Adapt the expression to the shape of the `Autocomplete` response.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search a place with SeaRates Geocoding
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **SeaRates Geocoding** searches `Rotterdam` in `NL`.
3. **Log** shows the places found.

### Common Patterns

- **Autocomplete → Lookup**: find a place, then get its details
- **Geocoding → Freight Index**: find a port, then get its rates

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `locationId is required for Lookup operation`

**Cause:** `operation` is `Lookup` and `locationId` is empty.

**Solution:** Fill `locationId`, for example from an `Autocomplete` result.

#### `HTTP error! status: 401` or `403`

**Cause:** The API asks for a key, and the node does not send it (see the note in Configuration).

**Solution:** Contact SeaRates about the access, or call the API with an HTTP Request node.

#### No result for a place

**Cause:** `adminCode` or `countryCode` is too strict, or `query` is misspelled.

**Solution:** Remove the filters and try again.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Freight Index](/docs/searates-freight-index) - Freight rates between two ports
- [SeaRates Load Calculator](/docs/searates-load-calculator) - Plan the loading of a container
- [SeaRates World Sea Ports](/docs/searates-world-sea-ports) - Data on sea ports

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
