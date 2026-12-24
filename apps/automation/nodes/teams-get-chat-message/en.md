---
node_id: "teams-get-chat-message"
title: "Teams - Get Chat Message"
description: "Get one message of a Microsoft Teams chat"
category: "integrations"
subcategory: "microsoft"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - teams
  - chat
  - message
  - microsoft-graph
related_nodes:
  - teams-chat
  - teams-list-chat-messages
---

<!-- SECTION: header -->
# Teams - Get Chat Message

> **Category:** Integrations | **Type:** Action Node

Get one message of a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) chat.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Get Chat Message** node reads one message of a chat through Microsoft Graph (`GET /chats/{chatId}/messages/{messageId}`): author, body, date, attachments and reactions.

### Key Features

- **Full message data:** author, HTML body, attachments, mentions, reactions
- **App or user authentication**

### Use Cases

- Read the full text of a message received by a trigger
- Check the reactions on a message
- Get the attachments of a message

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
| `chatId` | `string` | ✅ Yes | — | ID of the chat |
| `messageId` | `string` | ✅ Yes | — | ID of the message |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Chat.Read.All` (application) or `Chat.Read` (delegated).

To find a chat ID, open the chat in Teams on the web: the ID is in the address after `/conversations/`. It is also returned by the [On New Chat Trigger](/docs/teams-on-new-chat-trigger). Message IDs come from [Teams - List Chat Messages](/docs/teams-list-chat-messages) or a chat trigger.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the action. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The message |
| `error` | `object` | Emitted when the request fails |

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

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Get a Message

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "chatId": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "messageId": "{{input.id}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get a Teams chat message
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Get Chat Message** reads one message of a chat.
3. **Log** shows the message: author, text, date.

Set the authentication, `chatId` and `messageId` before running it.

### Common Patterns

- **Read a trigger's message:** [On New Chat Message Trigger](/docs/teams-on-new-chat-message-trigger) → Teams - Get Chat Message

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues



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
- [Teams - Create Chat Message](/docs/teams-create-chat-message) - Post a message to a chat
- [Microsoft Teams - On New Chat Message Trigger](/docs/teams-on-new-chat-message-trigger) - Start a workflow on new chat messages
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
