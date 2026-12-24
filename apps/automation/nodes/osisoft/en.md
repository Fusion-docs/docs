---
node_id: "osisoft"
title: "OSIsoft PI"
description: "Interact with OSIsoft PI System (now AVEVA PI). Read and write data, browse, search and manage streams."
category: "Security & Networking"
subcategory: "Industrial & IoT Protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - osisoft
  - aveva
  - pi-system
  - historian
  - industrial
  - iot
related_nodes:
  - opc
  - scada-read
  - ethernet-ip-read
---

<!-- SECTION: header -->
# OSIsoft PI

> **Category:** Security & Networking | **Subcategory:** Industrial & IoT Protocols | **Type:** Action Node

Read and write the streams of an OSIsoft PI System (AVEVA PI), and browse or search them.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node talks to an OSIsoft PI System, now named AVEVA PI: it reads and writes stream values, browses and searches the streams, and creates or removes one.

### Use Cases

- Read a sensor value and send it to a report or a dashboard.
- Write a set point computed by the workflow back into the historian.
- List the streams of a namespace to build the rest of the workflow.

### How It Works

1. The node connects to the instance with the base URL and the API key.
2. It runs the chosen operation on the stream named by `streamId` or by `path`.
3. The answer leaves on `success`; any refusal leaves on `error`.

The node needs a reachable PI instance: the server must answer from where Fusion runs, which usually means a published endpoint rather than a machine on the plant network.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes | — | API key of your AVEVA PI account |
| `baseUrl` | `string` | Yes | — | Address of your AVEVA PI instance. The form shows it as optional, but the workflow does not start when it is empty |
| `operation` | `select` | No | `read` | `read`, `write`, `browse`, `search`, `getAttributes`, `getStreams`, `getEvents`, `createStream`, `updateStream`, `deleteStream` |

### Naming the stream

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `namespaceId` | `string` | No | — | Id of the namespace that holds the stream |
| `streamId` | `string` | No | — | Id of the stream |
| `path` | `string` | No | — | PI path of the stream, used when no `streamId` is set |

### Writing a value

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `value` | `any` | No | — | The value to write |
| `timestamp` | `string` | No | — | Time of the value, in ISO 8601 |
| `dataType` | `string` | No | — | Kept for a later version |

### Searching and creating

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | `string` | No | — | Search text, for the `search` operation |
| `streamName` | `string` | No | — | Name of the stream to create |
| `streamDescription` | `string` | No | — | Description of that stream |
| `streamTypeId` | `string` | No | — | Id of the type of that stream |

### Two fields that do nothing yet

The node itself says so in its own help: `dataType` is **not used yet**, changing it has no effect, and `timestamp` should be **left empty for now**. They are there for a later version, so do not build a workflow that depends on them.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `any` | What the operation returns |
| `error` | `Error` | The key was refused, the stream was not found, or the instance is unreachable |

### Output Structure

What comes back depends on the operation: `read` answers with the values of the stream, `browse` and `getStreams` with the streams that were found, `search` with the matches of the query, `getAttributes` with the attributes of the element, and the write operations with the result of the write.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Read a stream

```json
{
  "apiKey": "your-api-key",
  "baseUrl": "https://pi.example.com",
  "operation": "read",
  "namespaceId": "default",
  "streamId": "Tank1.Temperature"
}
```

### Read by PI path

```json
{
  "apiKey": "your-api-key",
  "baseUrl": "https://pi.example.com",
  "operation": "read",
  "path": "\\\\PIServer\\Plant1\\Tank1\\Temperature"
}
```

Use `path` when the id is unknown; the node falls back to it when `streamId` is empty.

### Write a value

```json
{
  "apiKey": "your-api-key",
  "baseUrl": "https://pi.example.com",
  "operation": "write",
  "streamId": "Tank1.Setpoint",
  "value": {{input.setpoint}}
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read a PI stream and log its values
```

The workflow is **Manual Trigger -> osisoft -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `Setup failed: some node settings are invalid`

`apiKey` or `baseUrl` is empty. With `baseUrl` empty, the details show `baseUrl: Invalid format`. Fill both fields, then run the workflow again.

#### `401` or `403`

The key is wrong, or the account is not allowed on that namespace. PI rights are set per namespace and per stream.

#### The instance is unreachable

`baseUrl` points at a server that does not answer from outside. A PI System on a plant network is usually not reachable from a cloud workflow without a gateway.

#### `404 Not Found`

The stream id or the PI path is wrong. Run `search` or `getStreams` first and take the id from the answer.

#### The write is ignored

Check the operation really is `write` and that the account may write on that stream. Remember that `timestamp` is not used yet, so the value is written with the time of the call.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [opc](/docs/opc)
- [scada-read](/docs/scada-read)
- [ethernet-ip-read](/docs/ethernet-ip-read)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
