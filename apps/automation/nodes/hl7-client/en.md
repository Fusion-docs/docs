---
node_id: "hl7-client"
title: "HL7 Sender"
description: "Send HL7 v2 messages to a hospital system, lab or integration engine over HTTP POST or MLLP (TCP), and get the response or the ACK."
category: "Healthcare & Life Sciences"
subcategory: "General Healthcare"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - hl7
  - hl7v2
  - mllp
  - healthcare
  - interoperability
related_nodes:
  - hl7-webhook-trigger
  - http-request
---

<!-- SECTION: overview -->
# HL7 Sender

> **Category:** Healthcare & Life Sciences &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send an **HL7 v2** message (ADT, ORM, ORU, SIU...) to another system:

- **MLLP** (`mllp`): the standard HL7 transport over TCP, used by HIS, LIS, RIS and integration engines (Mirth, Rhapsody, Cloverleaf...). The node wraps the message in the MLLP frame and can wait for the **ACK**.
- **HTTP** (`http`): a `POST` of the message to a URL, for systems and APIs that receive HL7 over HTTP(S).

### Use Cases

- **Admissions:** Send an `ADT^A01` to the lab or the radiology system when a patient is admitted.
- **Orders and results:** Push orders (`ORM`) or results (`ORU`) built in a workflow to another system.
- **Integration tests:** Send test messages to an interface engine and check the ACK.
- **Bridging:** Receive data from an API, build an HL7 message and forward it over MLLP.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sendingType` | `enum` | Yes | `mllp` (TCP) or `http` (HTTP POST). Default: `http`. |
| `host` | `string` | Yes | IP or hostname of the receiving system, without protocol or port, e.g. `hl7.hospital.local`. |
| `port` | `number` | Yes | Port of the receiving system. Default `80`: **set it** to the real port, usually `2575` for MLLP, `443` for HTTPS. |
| `message` | `string` | Yes | The HL7 message, starting with `MSH`. Segments separated by line breaks or `\r`. |
| `timeout` | `number` | No | Time to wait in milliseconds. Default `30000`. |

#### MLLP only

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `awaitAck` | `boolean` | No | Wait for the receiver's ACK and return it. Default `true`. With `false`, the node sends the message and closes the connection. |

#### HTTP only

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `protocol` | `enum` | No | `http` or `https`. Default `http`. |
| `path` | `string` | No | Endpoint path, e.g. `/hl7/receive`. Default `/`. |
| `contentType` | `enum` | No | `Content-Type` header: `text/plain`, `application/hl7-v2` or `application/json`. Default `application/json`: for a raw HL7 message, use `application/hl7-v2` or `text/plain`, or what the receiver expects. |
| `headers` | `array` | No | Extra headers, as `key` / `value` pairs, e.g. `Authorization`. |

The HTTP request is `POST <protocol>://<host>:<port><path>` with the message as the body.

### MLLP framing

With `mllp`, the node opens a TCP connection to `host:port` and sends the message between the MLLP start byte `0x0B` and the end bytes `0x1C 0x0D`. The receiver answers with an HL7 **ACK** message, whose `MSA-1` code says whether the message was accepted:

| `MSA-1` | Meaning |
|---------|---------|
| `AA` | Application Accept: the message was processed. |
| `AE` | Application Error: received, but with errors. |
| `AR` | Application Reject: refused. |

`MSA-2` repeats the control ID of your message (`MSH-10`).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values in `message` through expressions to build the HL7 message. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The ACK (MLLP) or the HTTP response (see below). |
| `error` | `Error` | `Socket Error: <reason>` (connection refused, unknown host), `Connection timed out waiting for ACK`, `Request timeout after <ms>ms`, or `HTTP <status> <text>: <body>` when the HTTP receiver answers with an error. |

### Output Examples

#### MLLP with `awaitAck: true`

```json
{
  "success": true,
  "ack": "MSH|^~\\&|LAB|PATHOLOGY|HIS|CENTRAL|20261223120001||ACK|ACK00001|P|2.3\rMSA|AA|MSG00001"
}
```

> Check the `MSA` segment of `ack`: `MSA|AA|...` means the message was accepted.

#### MLLP with `awaitAck: false`

```json
{
  "success": true,
  "sent": true
}
```

#### HTTP

```json
{
  "success": true,
  "status": 200,
  "statusText": "OK",
  "response": "MSH|^~\\&|LAB|PATHOLOGY|HIS|CENTRAL|20261223120001||ACK|ACK00001|P|2.3\rMSA|AA|MSG00001",
  "headers": {
    "content-type": "text/plain",
    "content-length": "96"
  }
}
```

`response` is the body sent back by the receiver (parsed as JSON when it is JSON).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send an HL7 message
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **HL7 Sender Node:** Sends the message.
3. **Log Node:** Displays the ACK or the response.

### Example Configurations

#### MLLP to an interface engine

```json
{
  "sendingType": "mllp",
  "host": "hl7.hospital.local",
  "port": 2575,
  "awaitAck": true,
  "timeout": 10000,
  "message": "MSH|^~\\&|HIS|CENTRAL|LAB|PATHOLOGY|20261223120000||ADT^A01|MSG00001|P|2.3\nPID|1||123456^^^HOSP^MR||DOE^JOHN||19800101|M\nPV1|1|I|WARD1^101^1"
}
```

#### HTTPS endpoint

```json
{
  "sendingType": "http",
  "protocol": "https",
  "host": "api.example-lab.com",
  "port": 443,
  "path": "/hl7/receive",
  "contentType": "application/hl7-v2",
  "headers": [
    {
      "key": "Authorization",
      "value": "Bearer {{ secrets.LAB_API_TOKEN }}"
    }
  ],
  "message": "MSH|^~\\&|HIS|CENTRAL|LAB|PATHOLOGY|20261223120000||ADT^A01|MSG00001|P|2.3\nPID|1||123456^^^HOSP^MR||DOE^JOHN||19800101|M\nPV1|1|I|WARD1^101^1"
}
```

#### Test with the HL7 Receiver node

Send to a workflow that starts with **HL7 Receiver** in `mllp` mode on port `2575`:

```json
{
  "sendingType": "mllp",
  "host": "<host of the receiving engine>",
  "port": 2575,
  "message": "MSH|^~\\&|HIS|CENTRAL|LAB|PATHOLOGY|20261223120000||ADT^A01|MSG00001|P|2.3\nPID|1||123456^^^HOSP^MR||DOE^JOHN||19800101|M\nPV1|1|I|WARD1^101^1"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> HL7 messages usually contain **patient data** (names, IDs, diagnoses). Send them only to systems you are allowed to, and follow your health data rules.

- MLLP has **no encryption** and no authentication: use it only inside a private network or a VPN, never over the internet.
- For HTTP, prefer `https` and put tokens in `headers` from the **Secrets** vault.
- Do not log full messages in production workflows.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Socket Error: connect ECONNREFUSED <host>:<port>`
- **Cause:** Nothing listens on that host and port, or a firewall blocks it.
- **Solution:** Check the port (often `2575` for MLLP) and that the receiver is reachable from the Fusion engine.

#### `Socket Error: getaddrinfo ENOTFOUND <host>`
- **Cause:** The hostname cannot be resolved.
- **Solution:** Check `host`: no `http://`, no port, no path.

#### `Connection timed out waiting for ACK`
- **Cause:** The receiver did not send an ACK in time, or does not send ACKs.
- **Solution:** Raise `timeout`, or set `awaitAck` to `false` if the receiver never answers.

#### `HTTP 415 ...` or `HTTP 400 ...`
- **Cause:** The receiver does not accept the `Content-Type` or the body format.
- **Solution:** Set `contentType` to what the receiver expects (`application/hl7-v2` or `text/plain` for raw HL7).

#### The ACK says `MSA|AE|...` or `MSA|AR|...`
- **Cause:** The receiver got the message but refused it (wrong message type, missing field, unknown patient...).
- **Solution:** Read the `MSA-3` text and the `ERR` segment of the ACK, fix the message and send it again.

#### `Request timeout after 30000ms`
- **Cause:** The HTTP receiver did not answer in time.
- **Solution:** Check the URL, then raise `timeout`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: MLLP and HTTP sending, ACK handling |

<!-- /SECTION: changelog -->
