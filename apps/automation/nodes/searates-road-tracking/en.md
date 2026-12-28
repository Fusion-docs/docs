---
node_id: "searates-road-tracking"
title: "SeaRates Road Tracking"
description: "Track a road shipment by its tracking number with SeaRates."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - searates
  - road
  - truck
  - tracking
  - logistics
related_nodes:
  - searates-rail-tracking
  - searates-parcel-tracking
  - schedule-trigger
---

<!-- SECTION: header -->
# SeaRates Road Tracking

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Follow a shipment that travels by truck.

> ⚠️ **SeaRates is a paid service.** Its API keys are given by a SeaRates account manager. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Road Tracking** node sends a tracking number to SeaRates and returns the tracking information of the road shipment.

### Use Cases

- Follow a truck delivery
- Compare the expected and the real delivery date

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
| `number` | `string` | ✅ Yes | — | Tracking number of the shipment |
| `carrier` | `string` | ❌ No | — | Code of the road carrier |
| `type` | `string` | ❌ No | — | Kind of number. The accepted values could not be checked |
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

### Example: Track a Road Shipment

```json
{
  "number": "TEST123456"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a road shipment with SeaRates
```

1. Open the **SeaRates Road Tracking** node and put your key in `apiKey`.
2. Put your tracking number in `number`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The shipment is not found

**Cause:** The value in `number` is wrong, or SeaRates has no data for it.

**Solution:** Check the tracking number, and add the code of the road company in `carrier`.

#### SeaRates refuses the key

**Cause:** The key is not valid, or your SeaRates contract does not include this tool.

**Solution:** Check `apiKey`, then ask your SeaRates account manager which tools are included.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Rail Tracking](/docs/searates-rail-tracking) - Track a rail shipment by container or wagon number with SeaRates
- [SeaRates Parcel Tracking](/docs/searates-parcel-tracking) - Track a parcel by its tracking number with SeaRates
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
