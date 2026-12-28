---
node_id: "searates-route-planner"
title: "SeaRates Route Planner"
description: "List, create, read, change and delete routes with SeaRates."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - searates
  - routes
  - planning
  - delivery
  - logistics
related_nodes:
  - searates-road-tracking
  - schedule-trigger
  - split-out
---

<!-- SECTION: header -->
# SeaRates Route Planner

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Manage your delivery routes in SeaRates Route Planner.

> ⚠️ **SeaRates is a paid service.** Its API keys are given by a SeaRates account manager. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **SeaRates Route Planner** node works with the routes saved in your SeaRates account: it can list, create, read, change and delete them.

### Use Cases

- Create a route for the orders of the day
- List the planned routes every morning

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
| `operation` | `select` | ✅ Yes | `List Routes` | What to do, see below |
| `routeNumber` | `string` | See below | — | ID of the route |
| `routeData` | `string` | See below | — | Details of the route, in JSON |
| `baseUrl` | `string` | ❌ No | `https://routeplanner.searates.com` | Address of the SeaRates API. Keep the default value |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `List Routes` | Lists the routes | — |
| `Create Route` | Creates a route | `routeData` |
| `Get Route` | Reads a route | `routeNumber` |
| `Update Route` | Changes a route | `routeNumber`, `routeData` |
| `Delete Route` | Deletes a route | `routeNumber` |

> ⚠️ `Update Route` and `Delete Route` change your real data. The format of `routeData` could not be checked.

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

### Example: List Your Routes

```json
{
  "operation": "List Routes"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your SeaRates routes
```

1. Open the **SeaRates Route Planner** node, put your key in `apiKey`, and save.
2. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The route is not created or changed

**Cause:** `routeData` is not valid JSON, or a field that SeaRates needs is missing.

**Solution:** Check the JSON, and use the fields from the API documentation that SeaRates gives you.

#### The route is not found

**Cause:** The value in `routeNumber` is wrong, or SeaRates has no data for it.

**Solution:** Use **List Routes** to find the right ID.

#### SeaRates refuses the key

**Cause:** The key is not valid, or your SeaRates contract does not include this tool.

**Solution:** Check `apiKey`, then ask your SeaRates account manager which tools are included.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [SeaRates Road Tracking](/docs/searates-road-tracking) - Track a road shipment by its tracking number with SeaRates
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
