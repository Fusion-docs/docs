---
node_id: "hl7-webhook-trigger"
title: "HL7 Receiver"
description: "Start a workflow when an HL7 v2 message is received over HTTP POST or MLLP (TCP), and answer with an ACK."
category: "triggers"
subcategory: "hl7"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - hl7
  - hl7v2
  - mllp
  - healthcare
  - trigger
related_nodes:
  - hl7-client
  - if-else
---

<!-- SECTION: overview -->
# HL7 Receiver

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow each time an **HL7 v2** message arrives. The node opens a server on a **port of the Fusion engine** and listens in one of two modes:

- **MLLP** (`mllp`): the standard HL7 transport over TCP. The node reads the MLLP frame and answers with an **HL7 ACK** (`MSA|AA`).
- **HTTP** (`http`): an HTTP server that accepts `POST` requests with the HL7 message as the body on one path.

For each message the workflow gets the raw message, its type (`MSH-9`), its control ID (`MSH-10`) and the list of segments.

### Use Cases

- **ADT feed:** Start a workflow on each admission, transfer or discharge (`ADT^A01`, `A02`, `A03`) sent by the HIS.
- **Lab results:** Receive `ORU^R01` results and store them or notify a doctor.
- **Integration engine output:** Receive messages routed by Mirth or Rhapsody and process them in Fusion.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `receivingType` | `enum` | Yes | `mllp` (TCP) or `http` (HTTP POST). Default: `http`. |
| `port` | `number` | Yes | Port to listen on. Default `3000`; usually `2575` for MLLP. |
| `path` | `string` | HTTP only | Path that receives the messages. Default `/hl7-webhook`. |
| `responseType` | `enum` | HTTP only | What the HTTP caller gets back: `simple_200` (the text `Received`) or `hl7_ack` (an HL7 ACK message). Default `simple_200`. |
| `sendAck` | `boolean` | MLLP only | Send an HL7 ACK back to the sender. Default `true`. |

### Requirements

- The port is opened **on the machine that runs the Fusion engine**. The sending system must be able to reach that host and port (same network, VPN or an exposed port), and the port must not be used by another service or another HL7 Receiver.
- Each workflow with an HL7 Receiver needs its own port.

### Sending messages to it

- **MLLP:** point the HIS or interface engine to `<engine host>:<port>` with MLLP framing (`0x0B` ... `0x1C 0x0D`), or use the **HL7 Sender** node with `sendingType: mllp`.
- **HTTP:** `POST http://<engine host>:<port><path>` with the HL7 message as the body, e.g.:

```bash
curl -X POST http://<engine host>:3000/hl7-webhook \
  -H "Content-Type: text/plain" \
  --data-binary $'MSH|^~\\&|HIS|CENTRAL|LAB|PATHOLOGY|20261223120000||ADT^A01|MSG00001|P|2.3\rPID|1||123456^^^HOSP^MR||DOE^JOHN'
```

The body must start with `MSH`. The path must match exactly (no query string).

### Responses

| Mode | Valid message | Invalid message (does not start with `MSH`) |
|------|---------------|---------------------------------------------|
| HTTP, `simple_200` | `200` with `Received` | `400` with `Invalid HL7: Missing MSH segment` |
| HTTP, `hl7_ack` | `200` with an HL7 ACK | `400` with `Invalid HL7: Missing MSH segment` |
| MLLP, `sendAck: true` | ACK in an MLLP frame, then the connection is closed | Connection closed without answer |
| MLLP, `sendAck: false` | Connection closed | Connection closed without answer |

The ACK is `MSH|^~\&|WORKFLOW|LOCAL|||<time>||ACK|<control ID>|P|2.3` followed by `MSA|AA|<control ID>`, where `<control ID>` is the `MSH-10` of the received message.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

None: this is a trigger node.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per received message. |

### Event fields

| Field | Description |
|-------|-------------|
| `raw` | The full HL7 message as received. |
| `messageType` | `MSH-9`, e.g. `ADT^A01`, `ORU^R01`. |
| `controlId` | `MSH-10`, the message control ID. |
| `timestamp` | When the message was received (ISO 8601). |
| `segments` | The segments as an array of strings (`MSH|...`, `PID|...`). |

### Output Example

```json
{
  "raw": "MSH|^~\\&|HIS|CENTRAL|LAB|PATHOLOGY|20261223120000||ADT^A01|MSG00001|P|2.3\rPID|1||123456^^^HOSP^MR||DOE^JOHN||19800101|M\rPV1|1|I|WARD1^101^1",
  "messageType": "ADT^A01",
  "controlId": "MSG00001",
  "timestamp": "2026-12-23T12:00:00.512Z",
  "segments": [
    "MSH|^~\\&|HIS|CENTRAL|LAB|PATHOLOGY|20261223120000||ADT^A01|MSG00001|P|2.3",
    "PID|1||123456^^^HOSP^MR||DOE^JOHN||19800101|M",
    "PV1|1|I|WARD1^101^1"
  ]
}
```

> To read a field, split a segment on `|`: in `PID|1||123456^^^HOSP^MR||DOE^JOHN`, `PID-3` (patient ID) is `123456^^^HOSP^MR` and `PID-5` (name) is `DOE^JOHN`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Receive HL7 messages
```

### How it flows

1. **HL7 Receiver:** Starts the workflow when a message arrives.
2. **Log Node:** Displays the message type, control ID and segments.

In a real workflow, add an **If-Else** node on `messageType` to handle each type differently.

### Example Configurations

#### MLLP listener with ACK

```json
{
  "receivingType": "mllp",
  "port": 2575,
  "sendAck": true
}
```

#### HTTP endpoint that answers with an ACK

```json
{
  "receivingType": "http",
  "port": 3000,
  "path": "/hl7-webhook",
  "responseType": "hl7_ack"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> HL7 messages usually contain **patient data**. Receive them only on networks you control and follow your health data rules.

- The receiver has **no authentication** and no encryption (plain HTTP and MLLP): keep the port inside a private network or a VPN, and do not expose it to the internet.
- Restrict the port with a firewall to the IPs of the sending systems.
- Do not log full messages in production workflows.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The sender gets `connection refused` / no answer
- **Cause:** The workflow is not running, the port is wrong, or a firewall blocks it between the sender and the engine.
- **Solution:** Start the workflow, check the port, and test from the sender's network (e.g. with the **HL7 Sender** node or `curl`).

#### HTTP `404` with an empty body
- **Cause:** The request is not a `POST`, or the path differs from `path` (case, trailing `/`, query string).
- **Solution:** Send a `POST` to the exact `path`.

#### HTTP `400 Invalid HL7: Missing MSH segment`
- **Cause:** The body does not start with `MSH` (e.g. JSON, a leading space or an empty line).
- **Solution:** Send the raw HL7 message as the body.

#### MLLP connection closed without ACK
- **Cause:** The message inside the frame does not start with `MSH`, or `sendAck` is `false`.
- **Solution:** Check the message and `sendAck`.

#### The workflow does not start on a second workflow
- **Cause:** Another workflow or service already uses the port.
- **Solution:** Use a different `port` for each HL7 Receiver.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: MLLP and HTTP receiving, ACK responses, event fields |

<!-- /SECTION: changelog -->
