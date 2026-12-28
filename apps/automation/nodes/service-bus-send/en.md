---
node_id: "service-bus-send"
title: "Azure Service Bus - Send"
description: "Send a message to an Azure Service Bus queue or topic."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
version: "1.0.1"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - service-bus
  - queue
  - topic
  - messaging
related_nodes:
  - service-bus-queue
  - service-bus-topic
  - service-bus-receive
---

<!-- SECTION: header -->
# Azure Service Bus - Send

> **Category:** Communication & Messaging | **Subcategory:** Queues & Event Streams | **Type:** Action Node

Send a message to an Azure Service Bus queue or topic.

> ⚠️ **Azure is a paid service.** This page describes the settings of the node, but the node was not tested with a real Azure account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Azure Service Bus keeps messages until another program reads them. A **queue** gives each message to one reader. A **topic** gives a copy to each subscription. The **Azure Service Bus - Send** node sends one message.

### Use Cases

- Send an order to another program
- Tell several programs about the same event
- Plan a message for later

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection String

1. Open your Service Bus namespace in the [Azure portal](https://portal.azure.com).
2. Go to **Settings → Shared access policies**.
3. Choose a policy with the **Send** right, and copy its connection string.
4. Put it in `connectionString`.

> ⚠️ Keep the connection string private. Remove it before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `connectionString` | `string` | ✅ Yes | — | Connection string of the namespace |
| `entityType` | `select` | ✅ Yes | — | `queue` or `topic` |
| `entity` | `string` | ✅ Yes | — | Name of the queue or topic |
| `messageBody` | `string` | ❌ No | — | Text of the message. Leave it empty to send the incoming data |
| `contentType` | `string` | ❌ No | — | Type of the text, e.g. `application/json` |
| `messageId` | `string` | ❌ No | — | Your own ID for the message, used to find duplicates |
| `correlationId` | `string` | ❌ No | — | ID that links a reply to this message |
| `timeToLiveMs` | `number` | ❌ No | — | Delete the message if nobody reads it in this time, in milliseconds |
| `scheduledEnqueueTimeUtc` | `string` | ❌ No | — | Deliver later, e.g. `2027-01-15T10:00:00Z` |
| `replyTo` | `string` | ❌ No | — | Queue or topic for the replies |
| `to` | `string` | ❌ No | — | Your own address for the message |
| `sessionId` | `string` | ❌ No | — | Session of the message. Only for `queue` |
| `partitionKey` | `string` | ❌ No | — | Messages with the same key stay together. Only for `topic` |
| `subject` | `string` | ❌ No | — | Label that a subscription can filter on. Only for `topic` |
| `applicationProperties` | `object` | ❌ No | — | Extra data, see below |

> ⚠️ `applicationProperties` has two fields, `key` and `value`. The node sends them as two properties with the names `key` and `value`, so you cannot choose your own property name.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the message when `messageBody` is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | The message was sent |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get. An earlier version of this page showed `{ "status": "sent", "messageId": "..." }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Send to a Queue

```json
{
  "entityType": "queue",
  "entity": "orders",
  "messageBody": "New order 1001",
  "contentType": "text/plain"
}
```

### Example 2: Send to a Topic

```json
{
  "entityType": "topic",
  "entity": "news",
  "messageBody": "{\"title\": \"Hello\"}",
  "contentType": "application/json",
  "subject": "new-article"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send a message to Azure Service Bus
```

1. Open the **Service Bus Send** node and fill in `connectionString`.
2. Change `entity` to the name of your queue.
3. Save the workflow, start it and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Azure refuses the connection

**Cause:** The connection string is wrong or incomplete, or its policy does not have the **Send** right.

**Solution:** Copy the full connection string again, and check the rights of the policy.

#### The queue or topic is not found

**Cause:** `entity` does not exist, or `entityType` is not the right type.

**Solution:** Check the name in the Azure portal, and choose `queue` or `topic`.

#### Topics are not available

**Cause:** Your namespace uses the **Basic** plan, which only has queues.

**Solution:** Use the **Standard** or **Premium** plan.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Azure Service Bus - Receive](/docs/service-bus-receive) - Read messages
- [Azure Service Bus - Queue](/docs/service-bus-queue) - Manage queues
- [Azure Service Bus - Topic](/docs/service-bus-topic) - Manage topics

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.1 | 2026-12-25 | Page rewritten from the real settings of the node. Added an example workflow |
| 1.0.0 | 2026-03-11 | Initial release |

<!-- /SECTION: changelog -->
