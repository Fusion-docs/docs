---
node_id: "bacnet-trigger"
title: "BACnet Trigger"
description: "Polls a BACnet property and triggers on changes."
category: "triggers-ingress"
subcategory: "iot-industrial-ingress"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["bacnet-trigger"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# BACnet Trigger

> **Category:** Triggers & Ingress | **Type:** Trigger Node

Polls a BACnet property and triggers on changes.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a reachable isolated BACnet/IP test point. Specify its address, object type, instance, Present Value property, and poll interval. Start the trigger and change that test value.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `address` | text | Yes | — | Sets device Address. |
| `objectType` | choice | No | `"analog-input"` | Choices: `analog-input`, `analog-output`, `analog-value`, `binary-input`, `binary-output`, `binary-value`, `device`, `multi-state-input`, `multi-state-output`, `multi-state-value`. |
| `objectInstance` | number | Yes | — | Sets object Instance. |
| `propertyId` | text | No | `"present-value"` | Sets property ID. |
| `port` | number | No | `47809` | Sets local Port. |
| `targetPort` | number | No | `47808` | Sets target Port. |
| `interface` | text | No | — | Sets interface. |
| `pollInterval` | number | No | `1000` | Sets poll Interval. |
| `timeout` | number | No | `5000` | Sets timeout. |
| `retries` | number | No | `2` | Sets retries. |
| `changeThreshold` | number | No | — | Sets change Threshold. |
| `triggerOnFirstRead` | boolean | No | `true` | Sets trigger On First Read. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

This trigger starts a workflow when it receives an event. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Watch a sample BACnet value change
```

Use a reachable isolated BACnet/IP test point. Specify its address, object type, instance, Present Value property, and poll interval. Start the trigger and change that test value.

Log shows an event for the observed value change.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
