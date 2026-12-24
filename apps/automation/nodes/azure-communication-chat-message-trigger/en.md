---
node_id: "azure-communication-chat-message-trigger"
title: "ACS Chat Message Trigger"
description: "Start a workflow when a new message arrives in an Azure Communication Services chat thread, by checking the thread at a regular interval."
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - azure
  - communication-services
  - acs
  - chat
  - trigger
related_nodes:
  - azure-communication-create-thread
  - azure-communication-auth
  - http-request
---

<!-- SECTION: overview -->
# ACS Chat Message Trigger

> **Category:** Azure Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow for each **new message** in an **Azure Communication Services (ACS) chat thread**. The trigger reads the thread every few seconds (polling) and sends each new message to the next node.

### Use Cases

- **Chatbots:** Answer messages with an AI node and **ACS Send Chat Message**.
- **Support:** Copy chat messages into a ticket or a CRM.
- **Moderation:** Check messages and alert on keywords.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authType` | `enum` | Yes | `connectionString` or `userToken`. |
| `connectionString` | `string` | With `connectionString` | Connection string of the ACS resource (**Keys** in the Azure portal). |
| `endpoint` | `string` | With `userToken` | Resource address, e.g. `https://myresource.communication.azure.com`. |
| `userToken` | `string` | With `userToken` | Access token of an ACS user with the `chat` scope (from **ACS Auth**). |

> Use **`userToken`** with the token of a user who is a **participant** of the thread (from **ACS Auth**). With `connectionString`, the trigger creates a new user that is not in the thread, so ACS refuses to show the messages.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `threadId` | `string` | Yes | — | Thread to watch, e.g. `19:acsV1_...@thread.v2` (from **ACS Create Chat Thread**). |
| `pollingIntervalSeconds` | `number` | No | `10` | Seconds between checks. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

None: this is a trigger.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ "message": ... }` for each new message: `id`, `type` (`text`, `html`, or system types such as `participantAdded`), `content.message`, `senderDisplayName`, `sender`, `createdOn`. |
| `error` | `Error` | `Polling error: <status> <details>`, or a connection error. |

```json
{
  "message": {
    "id": "1766577900000",
    "type": "text",
    "sequenceId": "5",
    "version": "1766577900000",
    "content": {
      "message": "Hello, I need help with my order."
    },
    "senderDisplayName": "Amina",
    "createdOn": "2026-12-24T12:05:00Z",
    "sender": {
      "kind": "communicationUser",
      "communicationUserId": "8:acs:1b5cc06b-..._0000001a-..."
    }
  }
}
```

When the trigger starts, it sends the **latest existing message** first, then only new ones.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Watch an ACS chat thread
```

### How it flows

1. **ACS Chat Message Trigger:** Fires for each new message.
2. **Log Node:** Displays the message.

### Example Configuration

#### Watch a thread every 10 seconds

```json
{
  "authType": "userToken",
  "endpoint": "https://myresource.communication.azure.com",
  "userToken": "{{ secrets.ACS_BOT_TOKEN }}",
  "threadId": "19:acsV1_vJp0wQ1gR2k3s4T5u6V7w8X9y0Z@thread.v2",
  "pollingIntervalSeconds": 10
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store tokens and connection strings in Fusion's **Secrets** vault.

- Chat messages may contain personal data: only send them to systems allowed to store them.
- With `connectionString`, the node writes the start of the connection string in the server logs.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Polling error: 403`
- **Cause:** The user of the token is not a participant of the thread. Always the case with `connectionString` (the trigger creates a new user).
- **Solution:** Use `userToken` with a participant's token, or add that user to the thread.

#### `Polling error: 401` after a day
- **Cause:** ACS tokens expire after 24 hours.
- **Solution:** Refresh the token with **ACS Auth** (`getToken`) and update the trigger.

#### Some messages are missed
- **Cause:** When several messages arrive between two checks, only the newest is sent.
- **Solution:** Use a shorter `pollingIntervalSeconds`.

#### System messages arrive (e.g. `participantAdded`)
- **Cause:** All message types are sent.
- **Solution:** Filter on `message.type` = `text` or `html` in the next node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
