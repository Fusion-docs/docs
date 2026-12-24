---
node_id: "teams-send-chat-message-and-wait"
title: "Teams - Send Chat Message and Wait"
description: "Send a message to a Microsoft Teams chat, then collect the chat's messages for a while"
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
  - teams-create-chat-message
---

<!-- SECTION: header -->
# Teams - Send Chat Message and Wait

> **Category:** Integrations | **Type:** Action Node

Send a message to a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) chat and wait for an answer.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Send Chat Message and Wait** node posts a message to a chat (`POST /chats/{chatId}/messages`), then reads the chat every `pollIntervalSeconds` (`GET /chats/{chatId}/messages`). As soon as the chat returns messages other than the posted one, it outputs `{ posted, replies }`. If nothing comes within `waitForSeconds`, `replies` is empty.

### Key Features

- **Send and wait in one node**
- **Configurable wait:** how long and how often to check
- **Text or HTML messages**

### Use Cases

- Ask for an approval before going on
- Ask a person for a value the workflow needs
- Check that someone saw an alert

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
| `contentType` | `enum` | ❌ No | `html` | `html` or `text` |
| `content` | `string` | ✅ Yes | — | Text of the message |
| `waitForSeconds` | `number` | ❌ No | `30` | How long to check for answers, in seconds |
| `pollIntervalSeconds` | `number` | ❌ No | `2` | Time between two checks, in seconds |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permissions: `ChatMessage.Send` and `Chat.Read` (delegated, with `accessToken`). Microsoft Graph sends chat messages only on behalf of a user.

To find a chat ID, open the chat in Teams on the web: the ID is in the address after `/conversations/`. It is also returned by the [On New Chat Trigger](/docs/teams-on-new-chat-trigger).

Graph returns the chat's newest messages first: keep the replies whose `createdDateTime` is after `posted.createdDateTime`.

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
| `success` | `object` | `{ posted, replies }`: the posted message and the chat's other messages |
| `error` | `object` | Emitted when the request fails |

### Output Example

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

### Example: Approval with a Two-Minute Wait

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "accessToken": "{{input.userToken}}",
  "chatId": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "contentType": "text",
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
title: Ask in a Teams chat and wait
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Send Chat Message and Wait** posts a question in a chat and checks for answers for 30 seconds.
3. **Log** shows the posted message and the replies.

Set the app fields, a delegated `accessToken` and `chatId` before running it.

### Common Patterns

- **Approval:** Teams - Send Chat Message and Wait → Function (read the newest reply) → continue or stop

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `replies` is empty

**Cause:** No message came within `waitForSeconds`.

**Solution:** Raise `waitForSeconds`, up to the time your workflow can wait.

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
- [Teams - Create Chat Message](/docs/teams-create-chat-message) - Post a message to a chat
- [Teams - List Chat Messages](/docs/teams-list-chat-messages) - List the messages of a chat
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
