---
node_id: "io-t-hub-device-to-cloud-trigger"
title: "Azure IoT Hub - Device-to-Cloud Trigger"
description: "Receive IoT telemetry from Event Hubs-compatible endpoint"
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
  - telemetry
related_nodes:
  - io-t-hub-cloud-to-device
---

# Azure IoT Hub - Device-to-Cloud Trigger

> **Category:** Triggers | **Type:** Trigger Node

Subscribes to IoT telemetry events via Event Hubs-compatible endpoint.

## Configuration

| Parameter          | Type     | Required | Default    |
| ------------------ | -------- | -------- | ---------- |
| `connectionString` | `string` | ✅ Yes   | —          |
| `eventHubName`     | `string` | ✅ Yes\* | —          |
| `consumerGroup`    | `string` | ❌ No    | `$Default` |
| `startingPosition` | `enum`   | ❌ No    | `latest`   |
| `isoTimestamp`     | `string` | ❌ No    | —          |

\* Required with `Endpoint=...` event hub connection strings.

Output includes: `body`, `properties`, `systemProperties`, `enqueuedTime`, `deviceId`.
Errors go to `error`.

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Receive one telemetry message from a test device
```

Use an Azure test IoT Hub. Set the Event Hubs-compatible connection string, hub name and consumer group. Choose Latest and start the workflow before sending a synthetic telemetry event.

Log shows the event read from the test device.
<!-- /SECTION: workflow-example -->
