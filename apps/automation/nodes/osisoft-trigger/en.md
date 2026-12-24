---
node_id: "osisoft-trigger"
title: "OSIsoft PI Trigger"
description: "Monitor PI Web API stream values. Starts the workflow when a watched value changes."
category: "Triggers & Ingress"
subcategory: "IoT & Industrial Ingress"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - osisoft
  - aveva
  - pi-system
  - trigger
  - polling
  - industrial
related_nodes:
  - osisoft
  - opc-trigger
  - modbus-trigger
---

<!-- SECTION: header -->
# OSIsoft PI Trigger

> **Category:** Triggers & Ingress | **Subcategory:** IoT & Industrial Ingress | **Type:** Trigger Node

Watch the streams of an AVEVA PI instance and start the workflow whenever a value changes.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node watches one or more streams of an AVEVA PI instance and starts the workflow each time a value changes. It reads the streams at a fixed interval rather than waiting for the server to push.

### Use Cases

- Raise an alert when a temperature leaves its range.
- Write every new reading of a sensor into a database.
- Start a maintenance workflow when a counter passes a threshold.

### How It Works

1. The trigger connects to the instance with basic authentication.
2. Every `pollingInterval` milliseconds it reads the streams named in `streamIds` or in `paths`.
3. Each new value starts the workflow on the `success` handle.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | — | Address of your AVEVA PI instance |
| `authType` | `select` | No | `basic` | `basic` or `kerberos`; only `basic` works today |
| `username` | `string` | No | — | User name of the PI account |
| `password` | `string` | No | — | Password of that account |
| `streamIds` | `array` | No | — | Ids of the streams to watch |
| `paths` | `array` | No | — | PI paths to watch, when the ids are unknown |
| `pollingInterval` | `number` | No | `1000` | How often to read, in milliseconds |
| `emitInitialValue` | `boolean` | No | `false` | Also send the current values when the workflow starts |

### Authentication

The node says it plainly: **Kerberos is reserved for future support**, only `basic` works. Leaving `authType` on `basic` is the only setting that runs today.

### Polling interval

The value is in milliseconds, so the default `1000` reads every second. On a slow link, or with many streams, raise it: every stream is read at every cycle.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node is a trigger: it starts the workflow itself and takes no input.

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | A new value read on one of the watched streams |
| `error` | `Error` | The instance is unreachable, or the credentials were refused |

### Output Structure

Each time a watched stream changes, the trigger emits the value with the stream it came from and the time of the reading.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Watch two streams

```json
{
  "baseUrl": "https://pi.example.com",
  "authType": "basic",
  "username": "pi-reader",
  "password": "the-password",
  "streamIds": ["Tank1.Temperature", "Tank1.Pressure"],
  "pollingInterval": 5000
}
```

### Watch by PI path

```json
{
  "baseUrl": "https://pi.example.com",
  "paths": ["\\\\PIServer\\Plant1\\Tank1\\Temperature"],
  "pollingInterval": 10000,
  "emitInitialValue": true
}
```

With `emitInitialValue` the workflow also runs once at the start, which is handy while building it.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Watch a PI stream and log every new value
```

The workflow is **osisoft-trigger -> Log**. The node is a trigger, so it starts the workflow itself: fill the connection fields, run the workflow and read each emitted value in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### Nothing is ever emitted

The streams were named but none of them changed, or the ids are wrong. Set `emitInitialValue` to `true` to check that the connection itself works.

#### `401 Unauthorized`

The user name or the password is wrong, or `authType` was set to `kerberos`, which the node does not support yet.

#### The instance is unreachable

The PI server must answer from where Fusion runs. A server on the plant network needs a published endpoint or a gateway.

#### The workflow runs too often

`pollingInterval` is in milliseconds. `1000` means once a second, which is a lot for a slow sensor; `60000` reads once a minute.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [osisoft](/docs/osisoft)
- [opc-trigger](/docs/opc-trigger)
- [modbus-trigger](/docs/modbus-trigger)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
