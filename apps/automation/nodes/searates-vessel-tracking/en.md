---
node_id: "searates-vessel-tracking"
title: "SeaRates Vessel Tracking"
description: "Search for a ship by name, IMO or MMSI number with SeaRates."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - searates
  - vessel
  - ship
  - imo
  - ais
related_nodes:
  - vessel-finder
  - searates-tracking
  - schedule-trigger
---

<!-- SECTION: header -->
# SeaRates Vessel Tracking

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Find a ship and get its information.

> ⚠️ **SeaRates is a paid service.** Its API keys are given by a SeaRates account manager. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Vessel Tracking** node searches for a ship and returns its information. It can also return its live position.

A ship has two numbers: the **IMO** number, which never changes, and the **MMSI** number of its radio, which can change.

### Use Cases

- Find where a ship is
- Check the ship that carries your goods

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
| `search` | `string` | ✅ Yes | — | Name, IMO number or MMSI number of the ship |
| `ais` | `boolean` | ❌ No | `false` | Also return the live position |
| `baseUrl` | `string` | ❌ No | `https://tracking.searates.com/api` | Address of the SeaRates API. Keep the default value |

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

### Example: Find a Ship by IMO Number

```json
{
  "search": "9175717",
  "ais": true
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find a ship with SeaRates
```

1. Open the **SeaRates Vessel Tracking** node and put your key in `apiKey`.
2. Put the name or number of the ship in `search`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The ship is not found

**Cause:** The value in `search` is wrong, or SeaRates has no data for it.

**Solution:** Search by IMO number instead of the name. Several ships can have the same name.

#### SeaRates refuses the key

**Cause:** The key is not valid, or your SeaRates contract does not include this tool.

**Solution:** Check `apiKey`, then ask your SeaRates account manager which tools are included.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [VesselFinder](/docs/vessel-finder) - Track ships, port calls and sea distances with VesselFinder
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
