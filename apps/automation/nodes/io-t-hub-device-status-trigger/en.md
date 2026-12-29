---
node_id: "io-t-hub-device-status-trigger"
title: "Azure IoT Hub - Device Status Trigger"
description: "Emit events when devices connect or disconnect"
category: "triggers"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-03-11"
author: "Fusion Team"
tags:
  - trigger
  - azure
  - iothub
  - lifecycle
related_nodes:
  - io-t-hub-device-manager
---

# Azure IoT Hub - Device Status Trigger

> **Category:** Triggers | **Type:** Trigger Node

Consumes lifecycle events and emits `connected`/`disconnected` status.

## Configuration

| Parameter          | Type     | Required | Default    |
| ------------------ | -------- | -------- | ---------- |
| `connectionString` | `string` | ✅ Yes   | —          |
| `eventHubName`     | `string` | ✅ Yes   | —          |
| `consumerGroup`    | `string` | ❌ No    | `$Default` |
| `status`           | `enum`   | ❌ No    | `both`     |
| `deviceId`         | `string` | ❌ No    | —          |
| `retryTimeoutMs`   | `number` | ❌ No    | `20000`    |

Output includes: `deviceId`, `status`, `enqueuedTime`, `body`, `properties`.
Errors go to `error` output.

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Watch a sample device connect or disconnect
```

Use an Azure test IoT Hub and its Event Hubs-compatible connection string and name. Set a consumer group and the event type, then connect or disconnect a synthetic device.

Log shows the selected test-device lifecycle event.
<!-- /SECTION: workflow-example -->
