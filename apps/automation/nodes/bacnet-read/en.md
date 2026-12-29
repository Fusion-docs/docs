---
node_id: "bacnet-read"
title: "BACnet Read"
description: "Reads property values from BACnet devices."
category: "security-networking"
subcategory: "industrial-iot-protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["bacnet-read"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# BACnet Read

> **Category:** Security & Networking | **Type:** Action Node

Reads property values from BACnet devices.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an isolated BACnet/IP test device Fusion can reach over UDP. Set the device address, object type and instance, and the property ID for Present Value.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `address` | text | Yes | — | Sets device Address. |
| `objectType` | choice | No | `"analog-input"` | Choices: `analog-input`, `analog-output`, `analog-value`, `binary-input`, `binary-output`, `binary-value`, `device`, `multi-state-input`, `multi-state-output`, `multi-state-value`. |
| `objectInstance` | number | Yes | — | Sets object Instance. |
| `propertyId` | text | No | `"present-value"` | Sets property ID. |
| `port` | number | No | `47809` | Sets local Port. |
| `targetPort` | number | No | `47808` | Sets target Port. |
| `interface` | text | No | — | Sets interface. |
| `timeout` | number | No | `5000` | Sets timeout. |
| `retries` | number | No | `2` | Sets retries. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read a test device’s current value
```

Use an isolated BACnet/IP test device Fusion can reach over UDP. Set the device address, object type and instance, and the property ID for Present Value.

Log shows the selected property value.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
