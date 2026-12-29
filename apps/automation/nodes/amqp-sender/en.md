---
node_id: "amqp-sender"
title: AMQP Sender
description: Send messages to an AMQP 1.0 broker using a configured destination and optional authentication and TLS.
category: Communication & Messaging
subcategory: Queues & Event Streams
version: 1.0.0
language: en
last_updated: '2026-12-28'
author: Fusion Team
tags:
- amqp
- messaging
- queue
- broker
- action
related_nodes:
- manual-trigger
- log
- websocket-send
---


<!-- SECTION: header -->
# AMQP Sender

> **Category:** Communication & Messaging / Queues & Event Streams | **Type:** Action Node

Send a message to an AMQP 1.0 broker, such as Apache Artemis, Azure Service Bus, Solace or Qpid.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The AMQP Sender action publishes workflow data to a configured AMQP destination. It accepts an upstream event, connects to the broker and reports the send result.

### Use cases

- Publish a notification to a messaging queue.
- Forward workflow events to a downstream messaging application.
- Send a synthetic message to an authorized development broker.

### Prerequisites

- A reachable broker supporting AMQP 1.0.
- An authorized destination address and any required credentials.
- For remote connections, prefer AMQPS with certificate validation.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

The following fields and displayed defaults are based on the node configuration form.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `label` | string | Yes | AMQP Sender | Display name of the node. |
| `description` | string | Yes | — | Description of the action. |
| `host` | string | Yes | — | Broker hostname, without a URI scheme. |
| `port` | number | No | `5672` | Broker connection port. |
| `username` | string | No | Empty | Broker account, if required. |
| `password` | string | No | Empty | Broker credential; use a secure secret reference. |
| `useTls` | boolean | No | `false` | Enable TLS for encrypted transport. |
| `address` | string | Yes | — | AMQP destination address. |
| `message` | string | No | Empty | Message content to send. |

Expression mode is available for configurable values. Match the port and TLS setting to the broker endpoint. Do not publish credentials or use an unencrypted remote connection for sensitive data.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Direction | Description |
|---|---|---|
| `input` | Input | Receives an upstream event and initiates the send operation. |
| `success` | Output | Reports the send result. |
| `error` | Output | Reports an execution failure. |

### Example Success output

The following output was observed when sending a synthetic message:

```json
{
  "message": "Message sent to AMQP 1.0 address",
  "address": "fusion-example",
  "settled": true,
  "data": "Hello from Fusion Automation!"
}
```

| Field | Description |
|---|---|
| `message` | Reported send result. |
| `address` | Target AMQP address. |
| `settled` | Delivery settlement reported by the sender. |
| `data` | Message content reported by the node. |

Settlement does not independently establish that a downstream consumer received or processed the message.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Example Workflow

### Send a message to an AMQP broker

```fusion-workflow
src: example.workflow.json
title: Send a message to an AMQP 1.0 broker
```

1. Start an authorized AMQP 1.0 development broker. The example used [Apache Artemis in Docker](https://artemis.apache.org/components/artemis/documentation/latest/docker.html), with authentication enabled and host port 5672 mapped to its AMQP-capable port 61616.
2. Connect Manual Trigger to AMQP Sender. Enter the reachable broker hostname, port and authorized credentials. Set `address` to `fusion-example` and `message` to `Hello from Fusion Automation!`.
3. Enable TLS if using an AMQPS endpoint. The observed example used an isolated demo broker, synthetic data, disposable credentials and a temporary TCP tunnel with TLS disabled. Do not use that transport choice for production or sensitive data.
4. Connect Success to Log and inspect the send result. Do not log credentials or sensitive payloads.

The AMQP Sender reported successful settlement in the original two-node example. The additional Log node illustrates how the result can be inspected; the expanded graph was not separately executed. Credential fields are empty and the temporary endpoint is excluded from the graph. Use a fresh authorized endpoint, and close any temporary tunnel after use.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

| Issue | What to check |
|---|---|
| Hostname cannot be resolved | Verify DNS and whether the endpoint or temporary tunnel is still active. |
| Connection fails | Confirm the broker is listening on the configured port and permits the client connection. |
| TLS or protocol mismatch | Ensure the TLS setting and port match the broker listener. |
| Authentication rejected | Verify account permissions and credential validity. |
| Destination rejected | Confirm that the address exists or that the account may create it. |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger) — Start the workflow on demand.
- [Log](/docs/log) — Inspect the send result.
- [WebSocket Send](/docs/websocket-send) — Send messages using WebSocket connections.

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial documentation and example workflow. |

<!-- /SECTION: changelog -->
