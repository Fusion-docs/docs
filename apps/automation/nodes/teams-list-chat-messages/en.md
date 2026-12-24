---
node_id: "teams-list-chat-messages"
title: "Teams - List Chat Messages"
description: "List the latest messages of a Microsoft Teams chat"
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
  - list
  - microsoft-graph
related_nodes:
  - teams-chat
  - teams-get-chat-message
---

<!-- SECTION: header -->
# Teams - List Chat Messages

> **Category:** Integrations | **Type:** Action Node

List the latest messages of a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) chat.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - List Chat Messages** node reads the messages of a one-on-one, group or meeting chat, newest first, through Microsoft Graph (`GET /chats/{chatId}/messages`). The messages are in `value`.

### Key Features

- **Newest first:** up to 50 messages per call
- **Full message data:** author, HTML body, date

### Use Cases

- Summarise a group chat
- Archive a chat
- Look for an answer in a chat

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
| `top` | `number` | ❌ No | 50 (Graph default) | Number of messages, up to 50 |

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

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the action. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ value: [messages] }`, newest first. `@odata.nextLink` points to older messages |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#...",
  "value": [
    {
      "id": "1735032612000",
      "createdDateTime": "2026-12-24T09:30:12.000Z",
      "from": { "user": { "displayName": "Alan Turing" } },
      "body": { "contentType": "text", "content": "See you at 2pm" }
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Last 20 Messages

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "chatId": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "top": 20
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Teams chat messages
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - List Chat Messages** reads the last 10 messages of a chat.
3. **Log** shows the messages in `value`.

Set the authentication and `chatId` before running it.

### Common Patterns

- **Summary:** Schedule → Teams - List Chat Messages → LLM → [Teams - Create Chat Message](/docs/teams-create-chat-message)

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
- [Teams - Get Chat Message](/docs/teams-get-chat-message) - Get one chat message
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
