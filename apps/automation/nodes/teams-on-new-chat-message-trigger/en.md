---
node_id: "teams-on-new-chat-message-trigger"
title: "Microsoft Teams - On New Chat Message Trigger"
description: "Start a workflow from the messages of a Microsoft Teams chat, by polling"
category: "triggers"
subcategory: "microsoft"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - trigger
  - teams
  - chat-message
  - polling
related_nodes:
  - teams-chat
  - teams-list-chat-messages
---

<!-- SECTION: header -->
# Microsoft Teams - On New Chat Message Trigger

> **Category:** Triggers | **Type:** Trigger Node

Start a workflow from the messages of a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) chat.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **On New Chat Message** trigger checks a chat every `pollInterval` seconds (`GET /chats/{chatId}/messages`). It emits the messages it reads one by one, oldest first, each as a workflow run.

### Key Features

- **Polling:** no webhook or public URL needed
- **One run per message**, oldest first
- **Any chat:** one-on-one, group or meeting

### Use Cases

- Build a chat bot that answers in a chat
- Copy chat messages to a database
- Alert when a message mentions a keyword

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `tenantId` | `string` | ✅ Yes | — | Directory (tenant) ID of your Azure app |
| `clientId` | `string` | ✅ Yes | — | Application (client) ID of your Azure app |
| `clientSecret` | `string` | ✅ Yes | — | Client secret of your Azure app |
| `accessToken` | `string` | ❌ No | — | Microsoft Graph token. When set, it is used instead of the app credentials |
| `chatId` | `string` | ✅ Yes | — | ID of the chat to watch |
| `pollInterval` | `number` | ❌ No | `10` | Seconds between two checks |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Chat.Read.All` (application) or `Chat.Read` (delegated).

To find a chat ID, open the chat in Teams on the web: the ID is in the address after `/conversations/`. It is also returned by the [On New Chat Trigger](/docs/teams-on-new-chat-trigger).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

None: this is a trigger node.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One chat message per run |
| `error` | — | Not used: errors of the checks are written in the engine logs |

### Output Example

```json
{
  "id": "1735032600000",
  "messageType": "message",
  "createdDateTime": "2026-12-24T09:30:00.000Z",
  "from": { "user": { "id": "8b081ef6-4792-4def-b2c9-c363a1bf41d5", "displayName": "Ada Lovelace" } },
  "body": { "contentType": "html", "content": "<b>Build passed</b> on main" },
  "webUrl": "https://teams.microsoft.com/l/message/..."
}
```

Each check reads the latest page of messages. Use `id` or `createdDateTime` to keep only the messages you have not handled yet, for example in a Function node or a database.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Watch a Chat Every 30 Seconds

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "chatId": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "pollInterval": 30
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Log Teams chat messages
```

### How It Flows

1. **Microsoft Teams - On New Chat Message Trigger** checks the chat every 10 seconds and emits its messages.
2. **Log** shows each message.

Set the authentication and `chatId`, then start the workflow.

### Common Patterns

- **Chat bot:** On New Chat Message → LLM → [Teams - Create Chat Message](/docs/teams-create-chat-message)
- **Archive:** On New Chat Message → database (`id` as unique key)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### No run starts

**Cause:** Nothing new since the last check, or the authentication fails. Errors of the checks are written in the engine logs.

**Solution:** Test the same settings with [Teams - List Chat Messages](/docs/teams-list-chat-messages): it shows the error on its `error` output.

#### `Failed to get token: 400 ...` / `401 ...`

**Cause:** `tenantId`, `clientId` or `clientSecret` is wrong, or the secret has expired.

**Solution:** Copy the IDs again from the app's **Overview** page, and create a new client secret if needed.

#### `Graph error: 401 ... InvalidAuthenticationToken`

**Cause:** The `accessToken` has expired (about one hour) or is not a Microsoft Graph token.

**Solution:** Get a new token, or leave `accessToken` empty to use the app credentials.

#### `Graph error: 403 ... Forbidden`

**Cause:** The token lacks the permission, admin consent was not granted, or the action needs a user token.

**Solution:** Add the permission from **Configuration**, click **Grant admin consent**, and use a delegated `accessToken` where the table says so.

#### `Graph error: 404 ... NotFound`

**Cause:** An ID is wrong, or the app or user has no access to the team, channel, chat or plan.

**Solution:** Check the IDs. A team ID is the `groupId` in a link to the team; channel IDs look like `19:...@thread.tacv2`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Microsoft Teams - Chat](/docs/teams-chat) - Read and send chat messages
- [Teams - List Chat Messages](/docs/teams-list-chat-messages) - List the messages of a chat
- [Teams - Get Chat Message](/docs/teams-get-chat-message) - Get one chat message
- [Teams - Create Chat Message](/docs/teams-create-chat-message) - Post a message to a chat
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-11 | Initial release |
| 1.1.0 | 2026-12-24 | Full documentation and example workflow |

<!-- /SECTION: changelog -->
