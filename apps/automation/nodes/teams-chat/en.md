---
node_id: "teams-chat"
title: "Microsoft Teams - Chat"
description: "List, get and send Microsoft Teams chat messages, and send a message then wait for replies"
category: "integrations"
subcategory: "microsoft"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - teams
  - chat
  - microsoft-graph
related_nodes:
  - teams-channel
  - teams-create-chat-message
  - teams-on-new-chat-message-trigger
---

<!-- SECTION: header -->
# Microsoft Teams - Chat

> **Category:** Integrations | **Type:** Action Node

Read and send messages in a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) chat through Microsoft Graph.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Chat** node works on the messages of one Teams chat (a one-on-one, group or meeting chat), chosen in `operation`:

| `operation` | What it does | Graph request |
|-------------|--------------|---------------|
| `list` | List the latest messages of the chat | `GET /chats/{chatId}/messages` |
| `get` | Get one message | `GET /chats/{chatId}/messages/{messageId}` |
| `create` | Send a message | `POST /chats/{chatId}/messages` |
| `sendAndWait` | Send a message, then check the chat for other messages for a while | `POST`, then `GET /chats/{chatId}/messages` |

### Key Features

- **Read and send** chat messages
- **Text or HTML messages**
- **Send and wait:** post a question and collect the chat's messages for up to 5 minutes
- **App or user authentication:** Azure app credentials, or a user's access token

### Use Cases

- Send a notification to a person or a group chat
- Ask a question in a chat and use the answer
- Read the latest messages of a chat
- Archive a chat's messages

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `tenantId` | `string` | ✅ Yes | — | Directory (tenant) ID of your Azure app |
| `clientId` | `string` | ✅ Yes | — | Application (client) ID of your Azure app |
| `clientSecret` | `string` | ✅ Yes | — | Client secret of your Azure app |
| `accessToken` | `string` | ❌ No | — | Microsoft Graph token. When set, it is used instead of the app credentials |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

| Operations | Graph permission |
|------------|------------------|
| `list`, `get` | `Chat.Read.All` (application) or `Chat.Read` (delegated) |
| `create`, `sendAndWait` | `ChatMessage.Send` (delegated, with `accessToken`) |

Microsoft Graph sends messages to channels and chats only on behalf of a user: set `accessToken` to a delegated token with the permission in the table. The app's own credentials (application permissions) cannot post messages.

### Operation Settings

| Parameter | Type | Default | Used by | Description |
|-----------|------|---------|---------|-------------|
| `operation` | `enum` | `list` | — | `list`, `get`, `create` or `sendAndWait` |
| `chatId` | `string` | — | all | ID of the chat, e.g. `19:2da4c29f6d7041eca70b638b43d45437@thread.v2` |
| `messageId` | `string` | — | `get` | ID of the message |
| `contentType` | `enum` | `text` | `create`, `sendAndWait` | `text` or `html` |
| `content` | `string` | — | `create`, `sendAndWait` | Text of the message |
| `top` | `number` | — | `list` | Maximum number of messages (up to 50) |
| `waitForSeconds` | `number` | `30` | `sendAndWait` | How long to check for messages, 1 to 300 seconds |
| `pollIntervalSeconds` | `number` | `2` | `sendAndWait` | Time between checks, 1 to 30 seconds |

To find a chat ID, open the chat in Teams on the web: the ID is in the address after `/conversations/`. It is also returned by the [On New Chat Trigger](/docs/teams-on-new-chat-trigger).

### Send and Wait

`sendAndWait` posts the message, then reads the chat every `pollIntervalSeconds`. As soon as the chat returns messages other than the posted one, it outputs `{ posted, replies }`. If nothing comes within `waitForSeconds`, `replies` is empty. Graph returns the newest messages first: keep the replies whose `createdDateTime` is after `posted.createdDateTime`.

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
| `success` | `object` | Graph's response: a message, or a list in `value`. `{ posted, replies }` for `sendAndWait` |
| `error` | `object` | Emitted when the request fails |

### Output Example (`create`, `get`)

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

### Output Example (`sendAndWait`)

```json
{
  "posted": { "id": "1735032600000", "createdDateTime": "2026-12-24T09:30:00.000Z", "body": { "content": "Approve the release?" } },
  "replies": [
    { "id": "1735032612000", "createdDateTime": "2026-12-24T09:30:12.000Z", "from": { "user": { "displayName": "Alan Turing" } }, "body": { "content": "Yes, go ahead" } }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Read the Last 20 Messages

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "operation": "list",
  "chatId": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "top": 20
}
```

### Example: Send a Message

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "accessToken": "{{input.userToken}}",
  "operation": "create",
  "chatId": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "contentType": "text",
  "content": "Your report is ready: {{input.reportUrl}}"
}
```

### Example: Ask and Wait Two Minutes for an Answer

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "accessToken": "{{input.userToken}}",
  "operation": "sendAndWait",
  "chatId": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "content": "Approve the release of version {{input.version}}? Reply yes or no.",
  "waitForSeconds": 120,
  "pollIntervalSeconds": 5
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
2. **Microsoft Teams - Chat** reads one message of a chat (`get`).
3. **Log** shows the message: author, text, date.

Set the app credentials (or `accessToken`), `chatId` and `messageId` before running it.

### Common Patterns

- **Notify a person:** any event → Chat (`create`)
- **Approval:** Chat (`sendAndWait`) → Function (read the answer) → continue or stop
- **React to messages:** [On New Chat Message Trigger](/docs/teams-on-new-chat-message-trigger) → Chat (`create`, reply)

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

- [Microsoft Teams - Channel](/docs/teams-channel) - All channel and channel message actions in one node
- [Teams - Create Chat Message](/docs/teams-create-chat-message) - Post a message to a chat
- [Microsoft Teams - On New Chat Message Trigger](/docs/teams-on-new-chat-message-trigger) - Start a workflow on new chat messages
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
