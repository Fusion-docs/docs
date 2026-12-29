---
node_id: "bacnet-write"
title: "BACnet Write"
description: "Writes property values to BACnet devices."
category: "security-networking"
subcategory: "industrial-iot-protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["bacnet-write"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# BACnet Write

> **Category:** Security & Networking | **Type:** Action Node

Writes property values to BACnet devices.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a writable sample point on an isolated BACnet/IP test device. Specify the address, object type and instance, property, and a permitted value; set priority only if required by the test point.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `address` | text | Yes | — | Sets device Address. |
| `objectType` | choice | No | `"analog-output"` | Choices: `analog-input`, `analog-output`, `analog-value`, `binary-input`, `binary-output`, `binary-value`, `device`, `multi-state-input`, `multi-state-output`, `multi-state-value`. |
| `objectInstance` | number | Yes | — | Sets object Instance. |
| `propertyId` | text | No | `"present-value"` | Sets property ID. |
| `value` | any | Yes | — | Sets value. |
| `priority` | number | No | `16` | Sets priority. |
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
title: Write a value to a disposable BACnet point
```

Use a writable sample point on an isolated BACnet/IP test device. Specify the address, object type and instance, property, and a permitted value; set priority only if required by the test point.

Log shows the write response. Read the same property to check the resulting value.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
