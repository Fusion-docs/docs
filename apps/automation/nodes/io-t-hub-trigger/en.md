---
node_id: "io-t-hub-trigger"
title: "IoT Hub Trigger"
description: "Receive messages from IoT devices"
category: "triggers-ingress"
subcategory: "iot-industrial-ingress"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["io-t-hub-trigger"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# IoT Hub Trigger

> **Category:** Triggers & Ingress | **Type:** Trigger Node

Receive messages from IoT devices.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an Azure test IoT Hub and a synthetic device. Set the Event Hubs-compatible connection string, event hub name and consumer group. Start the workflow before sending a test message.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connectionString` | text | Yes | — | Sets connectionString. |
| `consumerGroup` | text | Yes | `"$Default"` | Sets consumerGroup. |
| `eventHubName` | text | Yes | — | Sets eventHubName. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

This trigger starts a workflow when it receives an event. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Receive a sample IoT Hub message
```

Use an Azure test IoT Hub and a synthetic device. Set the Event Hubs-compatible connection string, event hub name and consumer group. Start the workflow before sending a test message.

Log shows the event received for the sample device.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
