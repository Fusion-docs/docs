---
node_id: "service-bus-subscription"
title: "Azure Service Bus - Subscription"
description: "List, create, change and delete the subscriptions of an Azure Service Bus topic."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
version: "1.0.1"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - service-bus
  - subscription
  - topic
  - messaging
related_nodes:
  - service-bus-topic
  - service-bus-send
  - service-bus-receive
---

<!-- SECTION: header -->
# Azure Service Bus - Subscription

> **Category:** Communication & Messaging | **Subcategory:** Queues & Event Streams | **Type:** Action Node

List, create, change and delete the subscriptions of an Azure Service Bus topic.

> ⚠️ **Azure is a paid service.** This page describes the settings of the node, but the node was not tested with a real Azure account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A **subscription** receives a copy of each message sent to a topic. The **Azure Service Bus - Subscription** node manages the subscriptions of one topic.

### Use Cases

- List who receives the messages of a topic
- Add a subscription for a new program

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection String

1. Open your Service Bus namespace in the [Azure portal](https://portal.azure.com).
2. Go to **Settings → Shared access policies**.
3. Choose a policy with the **Manage** right, and copy its connection string.
4. Put it in `connectionString`.

> ⚠️ Keep the connection string private. Remove it before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `connectionString` | `string` | ✅ Yes | — | Connection string of the namespace |
| `topic` | `string` | ✅ Yes | — | Name of the topic |
| `method` | `select` | ✅ Yes | `POST` | What to do, see below |
| `subscription` | `string` | For `POST`, `PATCH` and `DELETE` | — | Name of the subscription |
| `options` | `object` | ❌ No | — | Does not work yet, see below |

### Methods

| Method | What it does |
|--------|--------------|
| `GET` | List or read |
| `POST` | Create |
| `PATCH` | Change |
| `DELETE` | Delete |

> ⚠️ `method` is `POST` by default, which creates a subscription. Choose `GET` if you only want to read. `DELETE` also deletes the messages that wait in the subscription.

> ⚠️ `options` does not work yet. The node says that Azure does not read this setting, so it is not applied. Change the options in the Azure portal.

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
| `success` | `any` | The list of subscriptions for `GET`, or the answer from Azure |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: List the Subscriptions

```json
{
  "topic": "news",
  "method": "GET"
}
```

### Example 2: Create a Subscription

```json
{
  "topic": "news",
  "subscription": "email-team",
  "method": "POST"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the subscriptions of a topic
```

1. Open the **Service Bus Subscription** node and fill in `connectionString`.
2. Change `topic` to the name of your topic.
3. Save the workflow, start it and fire the **Manual Trigger**.

The **Log** node shows the subscriptions. This example only reads.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Azure refuses the connection

**Cause:** The connection string is wrong or incomplete, or its policy does not have the **Manage** right.

**Solution:** Copy the full connection string again, and check the rights of the policy.

#### The topic is not found

**Cause:** `topic` does not exist in this namespace.

**Solution:** List the topics with the [Topic](/docs/service-bus-topic) node.

#### Topics are not available

**Cause:** Your namespace uses the **Basic** plan, which only has queues.

**Solution:** Use the **Standard** or **Premium** plan.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Azure Service Bus - Topic](/docs/service-bus-topic) - Manage topics
- [Azure Service Bus - Send](/docs/service-bus-send) - Send a message
- [Azure Service Bus - Receive](/docs/service-bus-receive) - Read messages

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.1 | 2026-12-25 | Page rewritten from the real settings of the node. `options` is not applied by the node. Added an example workflow |
| 1.0.0 | 2026-03-11 | Initial release |

<!-- /SECTION: changelog -->
