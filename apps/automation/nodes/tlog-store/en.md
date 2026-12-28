---
node_id: "tlog-store"
title: "TLog Store"
description: "Track an order with the TLog Store API. The default service is currently unavailable."
category: "Business & Commerce"
subcategory: "Logistics & Supply Chain"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - tlog-store
  - tracking
  - orders
  - delivery
  - logistics
related_nodes:
  - track123
  - schedule-trigger
  - if-else
---

<!-- SECTION: header -->
# TLog Store

> **Category:** Business & Commerce | **Subcategory:** Logistics & Supply Chain | **Type:** Action Node

Follow an order from its tracking number with TLog Store.

> ⚠️ **This node does not work with its default address.** The default server, `corecs.tlog.store`, no longer exists. The node can only work if you have the address of another TLog server. The results were not tested.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **TLog Store** node sends a tracking number to a TLog server and returns the status of the order.

### Use Cases

- Check an order every day
- Tell a customer when the status changes

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `Track Order` | The only choice |
| `tracking` | `string` | ❌ No | — | Tracking number of the order |
| `apiKey` | `string` | ❌ No | — | API key of your TLog account |
| `baseUrl` | `string` | ❌ No | `https://corecs.tlog.store` | Address of the TLog server. The default one no longer exists |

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
| `error` | `Error` | A setting is not valid, or the service cannot be reached |

The content of the `success` output could not be checked, because the service does not answer.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Track an Order

```json
{
  "operation": "Track Order",
  "tracking": "TEST123456"
}
```

**Current result** with the default `baseUrl`, on the `error` output:

```json
{
  "name": "Error",
  "message": "TLog Store API error: fetch failed"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Track an order with TLog Store
```

This workflow shows the settings. It ends in `error` with the default server.

1. Open the **TLog Store** node and put the address of your server in `baseUrl`.
2. Put your tracking number in `tracking`, and save.
3. Start the workflow and fire the **Manual Trigger**.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `TLog Store API error: fetch failed`

**Cause:** The node cannot reach the server in `baseUrl`. The default one no longer exists.

**Solution:** Use the address of a TLog server that is online, or track the parcel with [Track123](/docs/track123).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Track123](/docs/track123) - Track parcels with another service
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
