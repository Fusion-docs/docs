---
node_id: "teams-on-new-chat-trigger"
title: "Microsoft Teams - On New Chat Trigger"
description: "Start a workflow when a new Microsoft Teams chat appears for the signed-in user, by polling"
category: "triggers"
subcategory: "microsoft"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - trigger
  - teams
  - chat
  - polling
related_nodes:
  - teams-chat
  - teams-on-new-chat-message-trigger
---

<!-- SECTION: header -->
# Microsoft Teams - On New Chat Trigger

> **Category:** Triggers | **Type:** Trigger Node

Start a workflow when a new [Microsoft Teams](https://www.microsoft.com/microsoft-teams) chat appears for a user.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **On New Chat** trigger reads the chats of the signed-in user when the workflow starts, then every `pollInterval` seconds (`GET /me/chats`). Each chat that was not there before (a new one-on-one, group or meeting chat) starts one run.

### Key Features

- **Only new chats:** chats that exist at start are ignored
- **One run per chat**, with its ID and type
- **Errors on the `error` output**

### Use Cases

- Send a welcome or info message in each new chat
- Start watching new chats with the chat message trigger
- Log who starts chats with a support account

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
| `pollInterval` | `number` | ❌ No | `30` | Seconds between two checks |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Chat.ReadBasic` (delegated).

This trigger reads the chats of **the user who owns the token** (`/me`), so it needs `accessToken`: a delegated Graph token of that user. Fill the three app fields too. A delegated token lasts about one hour.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

None: this is a trigger node.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The new chat |
| `error` | `object` | `{ error, reason }` when a check fails |

### Output Example

```json
{
  "id": "19:2da4c29f6d7041eca70b638b43d45437@thread.v2",
  "topic": null,
  "createdDateTime": "2026-12-24T09:30:00.000Z",
  "lastUpdatedDateTime": "2026-12-24T09:30:00.000Z",
  "chatType": "oneOnOne",
  "webUrl": "https://teams.microsoft.com/l/chat/19%3A2da4c29f...%40thread.v2/0?tenantId=..."
}
```

`chatType` is `oneOnOne`, `group` or `meeting`. Use `id` as `chatId` in the other chat nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Watch a Support Account

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "accessToken": "{{input.userToken}}",
  "pollInterval": 60
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Log new Teams chats
```

### How It Flows

1. **Microsoft Teams - On New Chat Trigger** checks the user's chats every 30 seconds and fires for each new chat.
2. **Log** shows the new chat.

Set the app fields and a delegated `accessToken`, start the workflow, then start a new chat with that user.

### Common Patterns

- **Welcome:** On New Chat → [Teams - Create Chat Message](/docs/teams-create-chat-message) (`chatId` = `id`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### No run starts

**Cause:** Nothing new since the workflow started, or the authentication fails.

**Solution:** Look at the `error` output. Test the same settings with [Microsoft Teams - Chat](/docs/teams-chat).

#### `Graph error: 400 ... /me request is only valid with delegated authentication flow`

**Cause:** No `accessToken`: the app's own token has no user.

**Solution:** Set `accessToken` to a delegated token of the user to watch.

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
- [Microsoft Teams - On New Chat Message Trigger](/docs/teams-on-new-chat-message-trigger) - Start a workflow on new chat messages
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
