---
node_id: "rabbit-mq-publish"
title: "RabbitMQ Publish"
description: "Send a message to a RabbitMQ queue or exchange."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - rabbitmq
  - messaging
  - amqp
  - queue
  - publish
related_nodes:
  - rabbit-mq-action
  - rabbit-mq-trigger
  - kafka-publish
---

<!-- SECTION: header -->
# RabbitMQ Publish

> **Category:** Communication & Messaging | **Subcategory:** Queues & Event Streams | **Type:** Action Node

Send a message to a RabbitMQ queue or exchange. You need a RabbitMQ server and its login details.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[RabbitMQ](https://www.rabbitmq.com) passes messages between apps. Messages wait in a **queue** until an app reads them. An **exchange** receives messages and sends them to the right queues.

The **RabbitMQ Publish** node sends one message each time it runs. You can send it:

- **Straight to a queue**: fill in `queue` and leave `exchange` empty.
- **Through an exchange**: fill in `exchange` and `routingKey`.

### Use Cases

- Send a new order to the app that prepares it
- Put slow tasks in a queue so another workflow does them later
- Send one event to several apps through an exchange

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

### Create the Queue

Create the queue before you send a message to it, for example with the [RabbitMQ Action](/docs/rabbit-mq-action) node and its `createQueue` operation.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Address of the server, without `amqps://`, e.g. `rabbitmq.example.com` |
| `port` | `number` | ✅ Yes | — | Port of the server, usually `5672` |
| `username` | `string` | ✅ Yes | — | RabbitMQ user |
| `password` | `string` | ✅ Yes | — | Password of the user |
| `vhost` | `string` | ❌ No | — | Virtual host, starting with `/`, e.g. `/production`. Leave it empty for the default one |
| `message` | `string` | ✅ Yes | — | Message to send |
| `exchange` | `string` | ❌ No | — | Name of the exchange. Leave it empty to send straight to `queue` |
| `queue` | `string` | ❌ No | — | Name of the queue, when `exchange` is empty |
| `routingKey` | `string` | ❌ No | — | Key the exchange uses to choose the queues, e.g. `orders.created` |
| `persistent` | `boolean` | ✅ Yes | `true` | Save the message to disk, so it survives a restart of the server. The queue must be durable too |
| `priority` | `number` | ❌ No | — | Priority of the message. It only has an effect on a queue created with priorities |
| `expiration` | `string` | ❌ No | — | How long the message stays valid, in milliseconds, e.g. `30000` for 30 seconds |

> 💡 An expired message can still be counted in the queue for a while. RabbitMQ removes it when it reaches the front of the queue.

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
| `success` | `object` | The message was sent to the server |
| `error` | `Error` | The message could not be sent |

### Fields of `success`

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the message was sent |
| `target` | `string` | Name of the exchange, or of the queue when there is no exchange |
| `routingKey` | `string` | Routing key used. Without an exchange, it is the name of the queue |
| `message` | `string` | Message sent |

> ⚠️ `success` does not mean that a queue received the message. If the routing key matches no queue, RabbitMQ drops the message and the node still returns `success`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login fields are the same in each example, so they are not repeated.

### Example 1: Send a Message to a Queue

```json
{
  "message": "Hello from Fusion",
  "queue": "fusion-test",
  "persistent": true
}
```

**Result:**

```json
{
  "success": true,
  "target": "fusion-test",
  "routingKey": "fusion-test",
  "message": "Hello from Fusion"
}
```

### Example 2: Send a Message Through an Exchange

The queue must be linked to the exchange with the same routing key. Use the `bindQueue` operation of [RabbitMQ Action](/docs/rabbit-mq-action).

```json
{
  "message": "Hello through an exchange",
  "exchange": "fusion-test",
  "routingKey": "orders.created",
  "persistent": true
}
```

**Result:**

```json
{
  "success": true,
  "target": "fusion-test",
  "routingKey": "orders.created",
  "message": "Hello through an exchange"
}
```

### Example 3: Send a Message That Expires

```json
{
  "message": "This message expires",
  "queue": "fusion-test",
  "persistent": true,
  "priority": 5,
  "expiration": "30000"
}
```

**Result:**

```json
{
  "success": true,
  "target": "fusion-test",
  "routingKey": "fusion-test",
  "message": "This message expires"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a message to RabbitMQ
```

1. Create a queue named `fusion-test`.
2. Open the **RabbitMQ Publish** node, fill in `host`, `username`, `password` and `vhost`, and save.
3. Start the workflow and fire the **Manual Trigger**.
4. The **Log** node shows the message sent.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Failed to connect to RabbitMQ: Error: Expected ConnectionOpenOk; got <ConnectionClose channel:0>`

**Cause:** The virtual host is wrong. The node does not start.

**Solution:** Check `vhost`. On CloudAMQP it is `/` followed by the vhost name, not `/` alone.

#### The node returns `success` but the message is not in the queue

**Cause:** The routing key matches no queue, so RabbitMQ dropped the message.

**Solution:** Check that the queue is linked to the exchange with the same `routingKey`. If you do not use an exchange, check the name in `queue`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [RabbitMQ Action](/docs/rabbit-mq-action) - Create and manage queues and exchanges
- [RabbitMQ Trigger](/docs/rabbit-mq-trigger) - Start a workflow when a message arrives
- [Kafka Publish](/docs/kafka-publish) - Send messages with Kafka

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
