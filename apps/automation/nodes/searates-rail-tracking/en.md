---
node_id: "searates-rail-tracking"
title: "SeaRates Rail Tracking"
description: "Track a rail shipment by container or wagon number with SeaRates."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - searates
  - rail
  - train
  - tracking
  - logistics
related_nodes:
  - searates-road-tracking
  - searates-tracking
  - schedule-trigger
---

<!-- SECTION: header -->
# SeaRates Rail Tracking

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Follow a container or a wagon that travels by train.

> ⚠️ **SeaRates is a paid service.** Its API keys are given by a SeaRates account manager. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Rail Tracking** node sends a container or wagon number to SeaRates and returns the tracking information of the rail shipment.

### Use Cases

- Follow goods between a port and an inland terminal
- Warn a team when a train shipment is late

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
| `number` | `string` | ✅ Yes | — | Container or wagon number |
| `carrierCode` | `string` | ❌ No | — | Code of the rail carrier |
| `path` | `boolean` | ❌ No | `false` | Also return the route |
| `baseUrl` | `string` | ❌ No | `https://tracking.searates.com` | Address of the SeaRates API. Keep the default value |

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

### Example: Track a Container by Rail

```json
{
  "number": "MSCU1234567",
  "path": false
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a rail shipment with SeaRates
```

1. Open the **SeaRates Rail Tracking** node and put your key in `apiKey`.
2. Put your container or wagon number in `number`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The shipment is not found

**Cause:** The value in `number` is wrong, or SeaRates has no data for it.

**Solution:** Check the number, and add the `carrierCode` of the rail company.

#### SeaRates refuses the key

**Cause:** The key is not valid, or your SeaRates contract does not include this tool.

**Solution:** Check `apiKey`, then ask your SeaRates account manager which tools are included.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Road Tracking](/docs/searates-road-tracking) - Track a road shipment by its tracking number with SeaRates
- [SeaRates Container Tracking](/docs/searates-tracking) - Track a sea container, bill of lading or booking with SeaRates
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
