---
node_id: "searates-tracking"
title: "SeaRates Container Tracking"
description: "Track a sea container, bill of lading or booking with SeaRates."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - searates
  - container
  - bill-of-lading
  - sea-freight
  - tracking
related_nodes:
  - searates-vessel-tracking
  - searates-schedules
  - schedule-trigger
---

<!-- SECTION: header -->
# SeaRates Container Tracking

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Follow a sea shipment from its container, bill of lading or booking number.

> ⚠️ **SeaRates is a paid service.** Its API keys are given by a SeaRates account manager. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Container Tracking** node sends a number to SeaRates and returns the tracking information of the sea shipment.

### Use Cases

- Follow your containers every morning
- Send the new arrival date to a customer
- Show the route of a shipment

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
| `number` | `string` | ✅ Yes | — | Container, bill of lading or booking number |
| `type` | `string` | ❌ No | — | Kind of number: `CT`, `BL` or `BK` |
| `sealine` | `string` | ❌ No | — | Shipping line code, e.g. `MAEU`. Leave it empty to let SeaRates detect it |
| `forceUpdate` | `boolean` | ❌ No | `false` | Get fresh data instead of saved data |
| `route` | `boolean` | ❌ No | `false` | Also return the route |
| `ais` | `boolean` | ❌ No | `false` | Also return the live position of the ship |
| `useHeaderAuth` | `boolean` | ❌ No | `false` | Send the key in a header instead of the URL |
| `baseUrl` | `string` | ❌ No | `https://tracking.searates.com` | Address of the SeaRates API. Keep the default value |

### Kinds of Number

| `type` | Number |
|--------|--------|
| `CT` | Container |
| `BL` | Bill of lading, the transport document of the goods |
| `BK` | Booking |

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

### Example: Track a Container

```json
{
  "number": "MSCU1234567",
  "type": "CT",
  "forceUpdate": false,
  "route": false,
  "ais": false,
  "useHeaderAuth": false
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track a container with SeaRates
```

1. Open the **SeaRates Container Tracking** node and put your key in `apiKey`.
2. Put your container number in `number`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The shipment is not found

**Cause:** The value in `number` is wrong, or SeaRates has no data for it.

**Solution:** Check the number, and check that `type` matches it. If SeaRates does not detect the shipping line, fill in `sealine`.

#### SeaRates refuses the key

**Cause:** The key is not valid, or your SeaRates contract does not include this tool.

**Solution:** Check `apiKey`, then ask your SeaRates account manager which tools are included.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Vessel Tracking](/docs/searates-vessel-tracking) - Search for a ship by name, IMO or MMSI number with SeaRates
- [SeaRates Schedules](/docs/searates-schedules) - Find ship departures between two ports with SeaRates
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
