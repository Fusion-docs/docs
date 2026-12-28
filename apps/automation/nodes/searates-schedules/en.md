---
node_id: "searates-schedules"
title: "SeaRates Schedules"
description: "Find ship departures between two ports with SeaRates."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - searates
  - schedules
  - shipping
  - ports
  - sea-freight
related_nodes:
  - searates-tracking
  - searates-world-sea-ports
  - split-out
---

<!-- SECTION: header -->
# SeaRates Schedules

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Find the next ship departures between two ports.

> ⚠️ **SeaRates is a paid service.** Its API keys are given by a SeaRates account manager. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Schedules** node sends two ports to SeaRates and returns the ship departures between them for the next weeks.

### Use Cases

- Choose a departure for your goods
- Compare the travel time of several shipping lines

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

The node needs a SeaRates API key.

1. Contact SeaRates from [searates.com](https://www.searates.com) and ask for API access to this tool.
2. Put the key in the `apiKey` field of the node.

> ⚠️ Keep your key private. Do not leave it in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | API key from your SeaRates account |
| `operation` | `select` | ✅ Yes | `Get Schedules by Points` | The only choice |
| `origin` | `string` | To fill in | — | Code of the departure port, e.g. `MACAS` |
| `destination` | `string` | To fill in | — | Code of the arrival port, e.g. `ESBCN` |
| `cargoType` | `select` | ❌ No | — | Kind of cargo, see below |
| `fromDate` | `string` | ❌ No | — | First departure date |
| `weeks` | `number` | ❌ No | `3` | Number of weeks to show |
| `sort` | `select` | ❌ No | `DEP` | `DEP` departure date, `ARR` arrival date or `TT` travel time |
| `carriers` | `string` | ❌ No | — | Show only these shipping lines |
| `directOnly` | `boolean` | ❌ No | `false` | Show only direct trips |
| `baseUrl` | `string` | ❌ No | `https://schedules.searates.com/api/v2` | Address of the SeaRates API. Keep the default value |

### Kinds of Cargo

| `cargoType` | Cargo |
|-------------|-------|
| `GC` | Standard container |
| `REEF` | Refrigerated container |
| `LCL` | Goods that share a container with others |
| `RORO` | Vehicles that drive onto the ship |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from the service |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Casablanca to Barcelona

```json
{
  "operation": "Get Schedules by Points",
  "origin": "MACAS",
  "destination": "ESBCN",
  "cargoType": "GC",
  "weeks": 3,
  "sort": "DEP",
  "directOnly": false
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find ship departures with SeaRates
```

1. Open the **SeaRates Schedules** node and put your key in `apiKey`.
2. Choose your ports in `origin` and `destination`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### No departure is found

**Cause:** No ship goes between these ports in this period, or a port code is wrong.

**Solution:** Check `origin` and `destination`, increase `weeks`, and turn off `directOnly`.

#### SeaRates refuses the key

**Cause:** The key is not valid, or your SeaRates contract does not include this tool.

**Solution:** Check `apiKey`, then ask your SeaRates account manager which tools are included.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Container Tracking](/docs/searates-tracking) - Track a sea container, bill of lading or booking with SeaRates
- [SeaRates World Sea Ports](/docs/searates-world-sea-ports) - Get information about a sea port with SeaRates
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
