---
node_id: "teams-list-channel-messages"
title: "Teams - List Channel Messages"
description: "List the latest messages of a Microsoft Teams channel"
category: "integrations"
subcategory: "microsoft"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - teams
  - channel
  - message
  - list
  - microsoft-graph
related_nodes:
  - teams-channel
  - teams-create-channel-message
---

<!-- SECTION: header -->
# Teams - List Channel Messages

> **Category:** Integrations | **Type:** Action Node

List the latest messages of a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) channel.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - List Channel Messages** node reads the top-level messages of a channel, newest first, through Microsoft Graph (`GET /teams/{teamId}/channels/{channelId}/messages`). Replies are not included. The messages are in `value`.

### Key Features

- **Newest first:** up to 50 messages per call
- **Full message data:** author, HTML body, date, link

### Use Cases

- Summarise a channel's activity with an LLM
- Archive the messages of a channel
- Find messages that mention a keyword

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
| `channelId` | `string` | ✅ Yes | — | ID of the channel |
| `top` | `number` | ❌ No | 20 (Graph default) | Number of messages, up to 50 |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `ChannelMessage.Read.All`.

To find a team ID, open the team in Teams, choose **Get link to team**: the `groupId` in the link is the team ID. A channel ID (`19:...@thread.tacv2`) is in the link of the channel.

`ChannelMessage.Read.All` as an application permission is a protected API: Microsoft must approve its use for your app. A delegated `accessToken` of a member of the team works without approval.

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
      "id": "1735032600000",
      "createdDateTime": "2026-12-24T09:30:00.000Z",
      "from": { "user": { "displayName": "Ada Lovelace" } },
      "body": { "contentType": "html", "content": "<p>Release is out</p>" }
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Last 10 Messages

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
  "channelId": "19:4a95f7d8db4c4e7fae857bcebe0623e6@thread.tacv2",
  "top": 10
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Teams channel messages
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - List Channel Messages** reads the last 10 messages of a channel.
3. **Log** shows the messages in `value`.

Set the authentication, `teamId` and `channelId` before running it.

### Common Patterns

- **Daily digest:** Schedule → Teams - List Channel Messages → LLM (summarise) → email
- **Archive:** Schedule → Teams - List Channel Messages → database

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
- [Teams - Create Channel Message](/docs/teams-create-channel-message) - Post a message to a channel
- [Teams: On New Channel Message](/docs/teams-on-new-channel-message-trigger) - Start a workflow from channel messages
- [Teams - List Channels](/docs/teams-list-channels) - List the channels of a team
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
