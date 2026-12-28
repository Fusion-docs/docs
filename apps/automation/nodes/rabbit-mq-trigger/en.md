---
node_id: "rabbit-mq-trigger"
title: "RabbitMQ Trigger"
description: "Start a workflow each time a message arrives in a RabbitMQ queue."
category: "Triggers & Ingress"
subcategory: "Messaging & Event Ingress"
version: "1.0.1"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - rabbitmq
  - trigger
  - messaging
  - amqp
  - queue
related_nodes:
  - rabbit-mq-action
  - rabbit-mq-publish
  - kafka-trigger
  - redis-subscribe
---

<!-- SECTION: header -->
# RabbitMQ Trigger

> **Category:** Triggers & Ingress | **Subcategory:** Messaging & Event Ingress | **Type:** Trigger Node

Start a workflow each time a message arrives in a RabbitMQ queue. You need a RabbitMQ server and its login details.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[RabbitMQ](https://www.rabbitmq.com) passes messages between apps. Messages wait in a **queue** until an app reads them.

The **RabbitMQ Trigger** node listens to one queue. It runs the workflow once for each message, and removes the message from the queue. When it starts, it first reads the messages that were already waiting.

### Use Cases

- Process orders sent by another app
- Do slow tasks one by one
- Receive the messages sent by the [RabbitMQ Publish](/docs/rabbit-mq-publish) node

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get a RabbitMQ Server

Use your own server, or create a free one:

1. Sign up on [CloudAMQP](https://customer.cloudamqp.com/signup).
2. Click **Create New Instance** and choose the free **Little Lemur** plan.
3. Open the instance to see the host, the user, the password and the vhost.

CloudAMQP also shows one long address. Do not paste it in `host`. Split it like this:

```
amqps://USER:PASSWORD@HOST/VHOST
```

> ⚠️ Keep the password private. Do not leave it in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Address of the server, without `amqps://`, e.g. `rabbitmq.example.com` |
| `port` | `number` | ✅ Yes | — | Port of the server, usually `5672` |
| `username` | `string` | ✅ Yes | — | RabbitMQ user |
| `password` | `string` | ✅ Yes | — | Password of the user |
| `vhost` | `string` | ❌ No | — | Virtual host, starting with `/`, e.g. `/production`. Leave it empty for the default one |
| `queue` | `string` | ✅ Yes | — | Name of the queue to listen to |
| `prefetch` | `number` | ✅ Yes | `1` | How many messages to take at once before confirming them |
| `noAck` | `boolean` | ✅ Yes | `false` | Remove each message as soon as it is delivered, without confirming it. Faster, but a failed run loses the message |
| `autoCreateQueue` | `boolean` | ✅ Yes | `true` | Create the queue if it does not exist |
| `durable` | `boolean` | ✅ Yes | `true` | When the queue is created, keep it after the server restarts |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input. It starts the workflow when a message arrives.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The message received |
| `error` | `Error` | An error happened |

### Fields of `success`

| Field | Type | Description |
|-------|------|-------------|
| `queue` | `string` | Name of the queue |
| `message` | `any` | The message. JSON is turned into an object, other text stays text |
| `properties` | `object` | Details set by the sender. `deliveryMode` is `2` for a persistent message |
| `fields.exchange` | `string` | Exchange the message came through. Empty if it was sent straight to the queue |
| `fields.routingKey` | `string` | Routing key of the message |
| `fields.deliveryTag` | `number` | Number of the message since the node started |
| `fields.redelivered` | `boolean` | `true` if the message was already delivered before |
| `fields.consumerTag` | `string` | Id of the connection to the queue |
| `timestamp` | `number` | When the node received the message, in milliseconds |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The settings are the same in each example:

```json
{
  "queue": "fusion-test",
  "prefetch": 1,
  "noAck": false,
  "autoCreateQueue": true,
  "durable": true
}
```

### Example 1: Receive a Text Message

**Message sent:** `Hello through an exchange`, through an exchange.

**Result:**

```json
{
  "queue": "fusion-test",
  "message": "Hello through an exchange",
  "properties": {
    "headers": {},
    "deliveryMode": 2
  },
  "fields": {
    "consumerTag": "amq.ctag-SlHnB2ZaSAmIMHtoiPiPNQ",
    "deliveryTag": 2,
    "redelivered": false,
    "exchange": "fusion-test",
    "routingKey": "orders.created"
  },
  "timestamp": 1798198016939
}
```

### Example 2: Receive a JSON Message

**Message sent:** `{"orderId":"4521","status":"created"}`, straight to the queue.

**Result:**

```json
{
  "queue": "fusion-test",
  "message": {
    "orderId": "4521",
    "status": "created"
  },
  "properties": {
    "headers": {},
    "deliveryMode": 2
  },
  "fields": {
    "consumerTag": "amq.ctag-SlHnB2ZaSAmIMHtoiPiPNQ",
    "deliveryTag": 3,
    "redelivered": false,
    "exchange": "",
    "routingKey": "fusion-test"
  },
  "timestamp": 1798198086686
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read messages from RabbitMQ
```

1. Open the **RabbitMQ Trigger** node, fill in `host`, `username`, `password` and `vhost`, and save.
2. Start the workflow. The node creates the `fusion-test` queue if it does not exist.
3. Send a message to `fusion-test`, for example with the [RabbitMQ Publish](/docs/rabbit-mq-publish) node.
4. The **Log** node shows the message.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The node cannot connect

**Cause:** The address, the login details or the virtual host are wrong.

**Solution:** Put only the server name in `host`, without `amqps://` and without the password. Check that `vhost` starts with `/`. On CloudAMQP it is `/` followed by the vhost name, not `/` alone.

#### The node starts but no message arrives

**Cause:** Nothing was sent to this queue, the message expired, or another app already read it.

**Solution:** Check the name in `queue`, then send a test message with [RabbitMQ Publish](/docs/rabbit-mq-publish). If you made a mistake in the name, `autoCreateQueue` creates a new empty queue with the wrong name.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [RabbitMQ Action](/docs/rabbit-mq-action) - Create and manage queues and exchanges
- [RabbitMQ Publish](/docs/rabbit-mq-publish) - Send a message to a queue or exchange
- [Kafka Trigger](/docs/kafka-trigger) - Start a workflow from Kafka messages
- [Redis Subscribe](/docs/redis-subscribe) - Start a workflow from Redis messages

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.1 | 2026-12-25 | Updated the page for RabbitMQ Publish. Added an example workflow and real results |
| 1.0.0 | 2026-03-10 | Initial release |

<!-- /SECTION: changelog -->
