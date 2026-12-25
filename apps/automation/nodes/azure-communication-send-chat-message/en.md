---
node_id: "azure-communication-send-chat-message"
title: "ACS Send Chat Message"
description: "Send a message to a chat conversation of Azure Communication Services."
category: "Communication & Messaging"
subcategory: "SMS"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - chat
  - message
related_nodes:
  - azure-communication-auth
  - azure-communication-create-thread
  - function
---

<!-- SECTION: header -->
# ACS Send Chat Message

> **Category:** Communication & Messaging | **Subcategory:** SMS | **Type:** Action Node

Send a message to a chat conversation of [Azure Communication Services](https://learn.microsoft.com/en-us/azure/communication-services/overview) (ACS).

> **This service is ending.** Microsoft closes ACS Chat on [September 30, 2028](https://learn.microsoft.com/en-us/azure/communication-services/acs-retirement-and-breaking-changes-guide), and it is limited for new customers since October 23, 2026. Microsoft suggests Azure Web PubSub for a new chat.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A conversation is called a **thread**. The node writes one message in a thread that already exists, with the account of a chat user.

### Use Cases

- Welcome a customer in a support chat
- Send the status of an order in the conversation
- Write an automatic answer

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

You need three things, and two other nodes can give them to you:

| What | Where to get it |
|------|-----------------|
| The address of your resource | [Azure portal](https://portal.azure.com) → your **Communication Services** resource → **Settings** → **Keys** → **Endpoint** |
| The token of a chat user | The [ACS Auth](/docs/azure-communication-auth) node, in `token.token` |
| The ID of the thread | The [ACS Create Chat Thread](/docs/azure-communication-create-thread) node, in `threadId` |

1. Drag an **ACS Send Chat Message** node and a **Log** node to the canvas, after the two nodes above. Connect the `success` output to **Log**.
2. Open the **ACS Send Chat Message** node. In **Authentication Type**, choose `userToken`.
3. Fill in **Endpoint**, **User Token**, **Thread ID** and **Content**.
4. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the ID of the message.

### Choose the Right User

Azure accepts a message only from a user who is in the thread. Use the token of the user who created the thread, or of a user in its `participants`.

With `connectionString`, the node writes with a new user, who is not in the thread. Choose `userToken`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Authentication Type | `authType` | `string` | ✅ Yes | — | Choose `userToken` |
| Connection String | `connectionString` | `string` | With `connectionString` | — | The connection string of the resource |
| Endpoint | `endpoint` | `string` | With `userToken` | — | The address of the resource: `https://myresource.communication.azure.com` |
| User Token | `userToken` | `string` | With `userToken` | — | The token of a user who is in the thread. It must allow `chat`, and it is valid for 24 hours |
| Thread ID | `threadId` | `string` | ✅ Yes | — | The ID of the conversation. It starts with `19:` |
| Content | `content` | `string` | ✅ Yes | — | The text of the message |
| Sender Display Name | `senderDisplayName` | `string` | ❌ No | — | The name shown next to the message |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The ID of the message |
| `error` | `Error` | A field is missing, or Azure refused the message |

### Output Structure

```json
{
  "messageId": "1735142400000",
  "raw": { "id": "1735142400000" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Write in a Conversation

| Field | Value |
|-------|-------|
| Authentication Type | `userToken` |
| Endpoint | `https://myresource.communication.azure.com` |
| User Token | **Expression** → **ACS Auth (Identity)** → `success` → `token` → `token` |
| Thread ID | **Expression** → **ACS Create Chat Thread** → `success` → `threadId` |
| Content | `Hello, how can we help you?` |
| Sender Display Name | `Support` |

---

### Example: Write Again Later

Keep the `threadId` and the user ID (`user.communicationUserId`) in your database. Later, use the **ACS Auth** node with the operation `getToken` and this user ID, then send the message with the new token.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a chat and send a message
```

Type your connection string in the **ACS Auth** node, and your address in the two next nodes. Start the workflow and click the **Manual Trigger**. The workflow creates a user, a conversation and a message, and the **Log** node shows the ID of the message.

### Common Patterns

- **Support chat:** Webhook Trigger → ACS Auth → ACS Create Chat Thread → ACS Send Chat Message

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `endpoint and userToken are required` | **Endpoint** or **User Token** is empty | Fill in both |
| `connectionString is required` | `connectionString` is chosen and the field is empty | Choose `userToken` |
| `Unauthorized`, `401` | The token is wrong or too old | Get a new token with **ACS Auth** |
| `Forbidden`, `403` | The user is not in the thread, or the token does not allow `chat` | Add the user to the thread, or use another token |
| `404` | The thread does not exist in this resource | Check **Thread ID** and **Endpoint** |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ACS Auth (Identity)](/docs/azure-communication-auth) - Create a chat user and a token
- [ACS Create Chat Thread](/docs/azure-communication-create-thread) - Create a conversation
- [Function](/docs/function) - Prepare the text of the message

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
