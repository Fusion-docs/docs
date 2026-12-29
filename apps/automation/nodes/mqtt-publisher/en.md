---
node_id: "mqtt-publisher"
title: "MQTT Publisher"
description: "Publishes messages to an MQTT broker."
category: "communication-messaging"
subcategory: "queues-event-streams"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["mqtt-publisher"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# MQTT Publisher

> **Category:** Communication & Messaging | **Type:** Action Node

Publishes messages to an MQTT broker.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a reachable test broker and a private topic such as `example/demo`. Enter the broker URL and credentials if required. Connect an upstream value, keep Retain off, and start a separate subscriber before publishing.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `brokerUrl` | text | Yes | — | Broker URL must be a valid URL |
| `topic` | text | Yes | — | Sets topic. |
| `username` | text | No | — | Sets username. |
| `password` | text | No | — | Connection credential. Bind securely through Fusion Secrets. |
| `clientId` | text | No | `"mqtt_49d0e3a8-eb9c-40ad-8396-9b221f8d8e3f"` | Sets clientId. |
| `qos` | choice | No | `"0"` | Choices: `0`, `1`, `2`. |
| `retain` | boolean | No | `false` | Sets retain. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Publish a sample message to an MQTT broker
```

Use a reachable test broker and a private topic such as `example/demo`. Enter the broker URL and credentials if required. Connect an upstream value, keep Retain off, and start a separate subscriber before publishing.

The test subscriber receives the sample on the chosen topic.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
