---
node_id: "scada-trigger"
title: SCADA Trigger
description: Start workflows on reported SCADA data point changes or polling intervals using a selected industrial protocol.
category: Triggers & Ingress
subcategory: IoT & Industrial Ingress
version: 1.0.0
language: en
last_updated: '2026-12-28'
author: Fusion Team
tags:
- scada
- modbus
- industrial
- iot
- trigger
related_nodes:
- log
- websocket-trigger
- manual-trigger
---


<!-- SECTION: header -->
# SCADA Trigger

> **Category:** Triggers & Ingress / IoT & Industrial Ingress | **Type:** Trigger Node

The SCADA Trigger is designed to monitor industrial data points and start a workflow on changes or at configured polling intervals.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node exposes configuration for Modbus, DNP3, BACnet, OPC, IEC 61850 and IEC 104. It emits data point events without requiring an upstream trigger.

### Intended use cases

- Monitor a data point in an authorized industrial environment.
- Start a downstream workflow when a monitored value changes.
- Inspect event data from an isolated development simulator.

Use a permitted endpoint or isolated simulator. Do not expose real industrial equipment through a public TCP tunnel.

**Implementation limitation:** The observed example emitted events, but actual Modbus register retrieval was not established. See the workflow example for the discrepancy.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

These fields and displayed defaults are taken from the supplied node form. Protocol-specific runtime behavior still requires confirmation.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `label` | string | Yes | SCADA Trigger | Display name of the trigger. |
| `description` | string | Yes | — | Description of the trigger. |
| `protocol` | enum | No | `Modbus` | Industrial communication protocol. |
| `connectionString` | string | Yes | — | Connection details of the intended data source. |
| `pointAddress` | string | Yes | — | Data point address; the exact convention depends on the protocol and platform support. |
| `pollInterval` | number | No | `1000` | Polling interval in milliseconds. |
| `changeThreshold` | number | No | Empty | Configured value-change threshold. |
| `dataType` | enum | No | `float` | `boolean`, `integer`, `float`, `string` or `timestamp`. |

Expression mode is available. Confirm the connection string, point addressing and change detection semantics before relying on the node for industrial data acquisition.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

The SCADA Trigger has no input port.

| Output | Description |
|---|---|
| `success` | Emits a reported data point event. |
| `error` | Intended to report connection or execution failures. |

### Observed event

The event below retains the reported values, with the temporary connection endpoint redacted.

```json
{
  "protocol": "Modbus",
  "connectionString": "tcp://<demo-host>:<demo-port>",
  "pointAddress": "0",
  "dataType": "integer",
  "value": 800,
  "previousValue": 476,
  "timestamp": "2026-12-28T23:03:31.432Z"
}
```

| Field | Description |
|---|---|
| `protocol` | Reported protocol. |
| `connectionString` | Reported connection details. |
| `pointAddress` | Configured data point address. |
| `dataType` | Configured value type. |
| `value` | Current value reported by the node. |
| `previousValue` | Previous value reported by the node. |
| `timestamp` | Reported UTC event time. |

The reported values must not be treated as verified readings from the simulator.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

### Monitor a simulated Modbus data point

```fusion-workflow
src: example.workflow.json
title: Inspect SCADA Trigger events
```

1. Prepare an isolated Modbus TCP simulator. The example used PyModbus 3.11.4 in Docker, with holding and input registers initialized to `42` and a local TCP port of 5020.
2. Configure SCADA Trigger with protocol `Modbus`, a reachable authorized demo connection string, point address `0`, polling interval `1000` ms and data type `integer`. Leave the change threshold empty. The connection and addressing syntax are initial candidates and have not been independently validated.
3. Start SCADA Trigger directly and connect Success to Log to inspect the emitted event.

**Execution note:** The original trigger emitted fresh events, but a local Modbus client read register 0 as `42`, while the node reported `800` and previous value `476`. Events also continued with fresh timestamps after the simulator was stopped. This suggests the reported values may be simulated or generated elsewhere; the cause is unconfirmed. The example demonstrates the reported event shape, not verified Modbus acquisition. The expanded graph with Log has not been separately executed, and the temporary endpoint has been removed.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | What to check |
|---|---|
| No events | Confirm the trigger is started, the intended endpoint is reachable and the configuration is supported. |
| Reported value differs from the source | Compare with a local authorized protocol client, confirm point addressing and datatype, and report discrepancies. |
| Events continue after disconnecting the source | Check fresh event timestamps and request clarification of the node's implementation before relying on the readings. |

Use the node only as an illustrative example until the actual register retrieval behavior is confirmed.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Log](/docs/log) — Inspect emitted events.
- [WebSocket Trigger](/docs/websocket-trigger) — Start a workflow from WebSocket messages.
- [Manual Trigger](/docs/manual-trigger) — Start a separate workflow on demand.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial documentation and example graph, including the observed acquisition limitation. |

<!-- /SECTION: changelog -->
