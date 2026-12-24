---
node_id: "teams-on-new-channel-message-trigger"
title: "Teams: On New Channel Message"
description: "Start a workflow from the messages of a Microsoft Teams channel, by polling"
category: "triggers"
subcategory: "microsoft"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - teams
  - trigger
  - channel
  - message
  - polling
  - microsoft-graph
related_nodes:
  - teams-channel
  - teams-list-channel-messages
---

<!-- SECTION: header -->
# Teams: On New Channel Message

> **Category:** Triggers | **Type:** Trigger Node

Start a workflow from the messages of a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) channel.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams: On New Channel Message** trigger checks a channel every `pollInterval` seconds through Microsoft Graph (`GET /teams/{teamId}/channels/{channelId}/messages`). It emits the messages it reads one by one, oldest first, each as a workflow run.

### Key Features

- **Polling:** no webhook or public URL needed
- **One run per message**, oldest first
- **App or user authentication**

### Use Cases

- Answer questions posted in a support channel
- Copy channel messages to a database or a ticket tool
- Send alerts when a message mentions a keyword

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
| `teamId` | `string` | ✅ Yes | — | ID of the team |
| `channelId` | `string` | ✅ Yes | — | ID of the channel to watch |
| `pollInterval` | `number` | ❌ No | `15` | Seconds between two checks |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `ChannelMessage.Read.All`. As an application permission it is a protected API: Microsoft must approve its use for your app. A delegated `accessToken` of a member of the team works without approval, for about one hour.

To find a team ID, open the team in Teams, choose **Get link to team**: the `groupId` in the link is the team ID. A channel ID (`19:...@thread.tacv2`) is in the link of the channel.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

None: this is a trigger node.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One channel message per run |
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

Each check reads the latest page of messages. Use `id` or `createdDateTime` to keep only the messages you have not handled yet, for example in a Function node or a database.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Watch a Support Channel Every Minute

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
  "channelId": "19:4a95f7d8db4c4e7fae857bcebe0623e6@thread.tacv2",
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
title: Log new Teams channel messages
```

### How It Flows

1. **Teams: On New Channel Message** checks the channel every 15 seconds and emits its messages.
2. **Log** shows each message.

Set the authentication, `teamId` and `channelId`, then start the workflow.

### Common Patterns

- **Support bot:** Teams: On New Channel Message → LLM → [Teams - Create Channel Message](/docs/teams-create-channel-message)
- **Keyword alert:** Teams: On New Channel Message → Function (look for the keyword) → Slack or email
- **Archive:** Teams: On New Channel Message → database (`id` as unique key)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### No run starts

**Cause:** The authentication fails, or the app has no access to the channel. Errors of the checks are written in the engine logs.

**Solution:** Test the same settings with [Teams - List Channel Messages](/docs/teams-list-channel-messages): it shows the error on its `error` output.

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

- [Teams - List Channel Messages](/docs/teams-list-channel-messages) - List the messages of a channel
- [Microsoft Teams - Channel](/docs/teams-channel) - All channel and channel message actions in one node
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
