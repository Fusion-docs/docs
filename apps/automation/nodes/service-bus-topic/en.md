---
node_id: "service-bus-topic"
title: "Azure Service Bus - Topic"
description: "List, create, change and delete Azure Service Bus topics."
category: "Communication & Messaging"
subcategory: "Queues & Event Streams"
version: "1.0.1"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - service-bus
  - topic
  - messaging
related_nodes:
  - service-bus-subscription
  - service-bus-send
  - service-bus-receive
---

<!-- SECTION: header -->
# Azure Service Bus - Topic

> **Category:** Communication & Messaging | **Subcategory:** Queues & Event Streams | **Type:** Action Node

List, create, change and delete Azure Service Bus topics.

> ⚠️ **Azure is a paid service.** This page describes the settings of the node, but the node was not tested with a real Azure account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A **topic** receives messages and gives a copy to each of its subscriptions. The **Azure Service Bus - Topic** node manages the topics. To send a message, use the [Send](/docs/service-bus-send) node.

### Use Cases

- List the topics of a namespace
- Create a topic for a new project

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
| `method` | `select` | ✅ Yes | `POST` | What to do, see below |
| `topic` | `string` | For `POST`, `PATCH` and `DELETE` | — | Name of the topic |
| `options` | `object` | ❌ No | — | Does not work yet, see below |

### Methods

| Method | What it does |
|--------|--------------|
| `GET` | List or read |
| `POST` | Create |
| `PATCH` | Change |
| `DELETE` | Delete |

> ⚠️ `method` is `POST` by default, which creates a topic. Choose `GET` if you only want to read. `DELETE` deletes the topic and its subscriptions.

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
| `success` | `any` | The list of topics for `GET`, or the answer from Azure |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: List the Topics

```json
{
  "method": "GET"
}
```

### Example 2: Create a Topic

```json
{
  "method": "POST",
  "topic": "news"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Azure Service Bus topics
```

1. Open the **Service Bus Topic** node and fill in `connectionString`.
2. Save the workflow, start it and fire the **Manual Trigger**.

The **Log** node shows the topics. This example only reads.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Azure refuses the connection

**Cause:** The connection string is wrong or incomplete, or its policy does not have the **Manage** right.

**Solution:** Copy the full connection string again, and check the rights of the policy.

#### Topics are not available

**Cause:** Your namespace uses the **Basic** plan, which only has queues.

**Solution:** Use the **Standard** or **Premium** plan.

#### `options` changes nothing

**Cause:** The node does not apply this setting yet.

**Solution:** Change the options in the Azure portal.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Azure Service Bus - Subscription](/docs/service-bus-subscription) - Manage the subscriptions of a topic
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
