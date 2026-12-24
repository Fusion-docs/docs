---
node_id: "teams-create-chat-message"
title: "Teams - Create Chat Message"
description: "Post a text or HTML message to a Microsoft Teams chat"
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
  - teams-create-channel-message
---

<!-- SECTION: header -->
# Teams - Create Chat Message

> **Category:** Integrations | **Type:** Action Node

Post a message to a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) chat.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Create Chat Message** node sends a message to a one-on-one, group or meeting chat through Microsoft Graph (`POST /chats/{chatId}/messages`). The message is sent on behalf of the user whose token you give.

### Key Features

- **HTML or plain text:** bold, links and lists with `html`
- **Any chat:** one-on-one, group or meeting

### Use Cases

- Notify a person directly
- Send a reminder to a group chat
- Answer a message received by a chat trigger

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
| `chatId` | `string` | ✅ Yes | — | ID of the chat, e.g. `19:2da4c29f6d7041eca70b638b43d45437@thread.v2` |
| `contentType` | `enum` | ❌ No | `html` | `html` or `text` |
| `content` | `string` | ✅ Yes | — | Text of the message |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `ChatMessage.Send` (delegated). Microsoft Graph sends messages to channels and chats only on behalf of a user: set `accessToken` to a delegated token with the permission in the table. The app's own credentials (application permissions) cannot post messages.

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
| `success` | `object` | The posted message |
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

### Example: Reminder

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "accessToken": "{{input.userToken}}",
  "chatId": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "contentType": "text",
  "content": "Reminder: the sprint review starts at 14:00."
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Post a message to a Teams chat
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Create Chat Message** sends `Hello from Fusion!` to a chat.
3. **Log** shows the posted message.

Set the app fields, a delegated `accessToken` and `chatId` before running it.

### Common Patterns

- **Direct notification:** any event → Teams - Create Chat Message
- **Auto-reply:** [On New Chat Message Trigger](/docs/teams-on-new-chat-message-trigger) → LLM → Teams - Create Chat Message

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
- [Teams - Create Channel Message](/docs/teams-create-channel-message) - Post a message to a channel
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
