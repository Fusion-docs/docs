---
node_id: "rabbit-mq-action"
title: "RabbitMQ Action"
description: "Create, read, empty and delete RabbitMQ queues, and manage exchanges and bindings."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
version: "1.0.1"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - rabbitmq
  - messaging
  - amqp
  - queue
  - exchange
related_nodes:
  - rabbit-mq-trigger
  - kafka-publish
  - redis-action
---

<!-- SECTION: header -->
# RabbitMQ Action

> **Category:** Communication & Messaging | **Subcategory:** Queues & Event Streams | **Type:** Action Node

Manage the queues and exchanges of a RabbitMQ server. You need a RabbitMQ server and its login details.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[RabbitMQ](https://www.rabbitmq.com) passes messages between apps. Messages wait in a **queue** until an app reads them. An **exchange** receives messages and sends them to the right queues. A **binding** links a queue to an exchange.

The **RabbitMQ Action** node manages queues, exchanges and bindings. It does not send messages: use the **RabbitMQ Publish** node for that.

### Use Cases

- Create the queues and exchanges your workflows need
- Check how many messages are waiting in a queue
- Empty a test queue between two runs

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
| `operation` | `select` | ✅ Yes | — | What to do, see below |
| `queue` | `string` | See below | — | Name of the queue |
| `exchange` | `string` | See below | — | Name of the exchange |
| `exchangeType` | `select` | See below | — | How the exchange sends messages, see below |
| `routingKey` | `string` | See below | — | Key that links the queue to the exchange, e.g. `orders.created` |
| `durable` | `boolean` | ✅ Yes | `true` | Keep the queue or exchange after the server restarts |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `createQueue` | Creates a queue | `queue`, `durable` |
| `getQueueInfo` | Counts the messages and consumers of a queue | `queue` |
| `purgeQueue` | Deletes all the messages of a queue | `queue` |
| `deleteQueue` | Deletes a queue | `queue` |
| `createExchange` | Creates an exchange | `exchange`, `exchangeType`, `durable` |
| `deleteExchange` | Deletes an exchange | `exchange` |
| `bindQueue` | Links a queue to an exchange | `queue`, `exchange`, `routingKey` |
| `unbindQueue` | Removes this link | `queue`, `exchange`, `routingKey` |

> ⚠️ `purgeQueue` and `deleteQueue` delete the messages. You cannot get them back.

### Exchange Types

| Type | Sends the message to |
|------|----------------------|
| `direct` | The queues with exactly the same routing key |
| `fanout` | All the linked queues |
| `topic` | The queues whose routing key matches a pattern, e.g. `orders.*` |
| `headers` | The queues whose headers match |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Result of the operation |
| `error` | `Error` | The connection or the operation failed |

### Fields of `success`

| Operation | Fields |
|-----------|--------|
| `createQueue` | `success`, `queue`, `durable` |
| `getQueueInfo` | `queue`, `messageCount`, `consumerCount` |
| `purgeQueue` | `success`, `queue`, `messagesPurged` |
| `deleteQueue` | `success`, `queue`, `messageCount` |
| `createExchange` | `success`, `exchange`, `type`, `durable` |
| `deleteExchange` | `success`, `exchange` |
| `bindQueue`, `unbindQueue` | `success`, `queue`, `exchange`, `routingKey` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login fields are the same in each example, so they are not repeated.

### Example 1: Create a Queue

```json
{
  "operation": "createQueue",
  "queue": "fusion-test",
  "durable": true
}
```

**Result:**

```json
{
  "success": true,
  "queue": "fusion-test",
  "durable": true
}
```

### Example 2: Count the Messages of a Queue

```json
{
  "operation": "getQueueInfo",
  "queue": "fusion-test"
}
```

**Result:**

```json
{
  "queue": "fusion-test",
  "messageCount": 0,
  "consumerCount": 0
}
```

### Example 3: Link a Queue to an Exchange

First create the exchange:

```json
{
  "operation": "createExchange",
  "exchange": "fusion-test",
  "exchangeType": "direct",
  "durable": true
}
```

Then link the queue to it:

```json
{
  "operation": "bindQueue",
  "queue": "fusion-test",
  "exchange": "fusion-test",
  "routingKey": "orders.created"
}
```

**Result:**

```json
{
  "success": true,
  "queue": "fusion-test",
  "exchange": "fusion-test",
  "routingKey": "orders.created"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a RabbitMQ queue
```

1. Open the **RabbitMQ Action** node, fill in `host`, `username`, `password` and `vhost`, and save.
2. Start the workflow and fire the **Manual Trigger**.
3. The **Log** node shows the new queue.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Operation failed: QueueDeclare; 404 (NOT-FOUND) with message "NOT_FOUND - no queue '...' in vhost '...'"`

**Cause:** The queue does not exist in this virtual host.

**Solution:** Check the name in `queue` and the `vhost`, or create the queue with `createQueue`.

#### The node cannot connect

**Cause:** The address, the login details or the virtual host are wrong.

**Solution:** Put only the server name in `host`, without `amqps://` and without the password. Check that `vhost` starts with `/`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [RabbitMQ Trigger](/docs/rabbit-mq-trigger) - Start a workflow when a message arrives
- [Kafka Publish](/docs/kafka-publish) - Send messages with Kafka
- [Redis Action](/docs/redis-action) - Work with a Redis database

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.1 | 2026-12-25 | Removed the `publish` operation, which is now in RabbitMQ Publish. Added an example workflow |
| 1.0.0 | 2026-03-10 | Initial release |

<!-- /SECTION: changelog -->
