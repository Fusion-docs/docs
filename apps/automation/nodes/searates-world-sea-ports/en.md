---
node_id: "searates-world-sea-ports"
title: "SeaRates World Sea Ports"
description: "Get information about a sea port with SeaRates."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - searates
  - port
  - sea-freight
  - locode
  - logistics
related_nodes:
  - searates-schedules
  - searates-terminal-tracking
  - if-else
---

<!-- SECTION: header -->
# SeaRates World Sea Ports

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Get the information of a sea port from its code.

> ⚠️ **SeaRates is a paid service.** Its API keys are given by a SeaRates account manager. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates World Sea Ports** node sends the ID or the code of a port to SeaRates and returns the information of this port.

### Use Cases

- Add port details to a shipment
- Check a port code before a booking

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
| `apiKey` | `string` | ❌ No | — | API key from your SeaRates account. The node does not require it, but SeaRates may |
| `portId` | `string` | ✅ Yes | — | ID or code of the port, e.g. `MACAS` for Casablanca |
| `baseUrl` | `string` | ❌ No | `https://geocoding.searates.com` | Address of the SeaRates API. Keep the default value |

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

### Example: Get a Port

```json
{
  "portId": "MACAS"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a sea port with SeaRates
```

1. Open the **SeaRates World Sea Ports** node and put your key in `apiKey`.
2. Put the code of the port in `portId`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The port is not found

**Cause:** The value in `portId` is wrong, or SeaRates has no data for it.

**Solution:** Check the code. A UN/LOCODE has 5 characters: 2 for the country and 3 for the place.

#### SeaRates refuses the key

**Cause:** The key is not valid, or your SeaRates contract does not include this tool.

**Solution:** Check `apiKey`, then ask your SeaRates account manager which tools are included.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Schedules](/docs/searates-schedules) - Find ship departures between two ports with SeaRates
- [SeaRates Terminal Tracking](/docs/searates-terminal-tracking) - Track a container inside a port terminal with SeaRates
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
