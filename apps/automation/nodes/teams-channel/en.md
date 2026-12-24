---
node_id: "teams-channel"
title: "Microsoft Teams - Channel"
description: "Get, list, create, update and delete Microsoft Teams channels, and post or list channel messages"
category: "integrations"
subcategory: "microsoft"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - teams
  - channel
  - microsoft-graph
related_nodes:
  - teams-chat
  - teams-create-channel
  - teams-create-channel-message
---

<!-- SECTION: header -->
# Microsoft Teams - Channel

> **Category:** Integrations | **Type:** Action Node

Manage the channels of a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) team and their messages through Microsoft Graph.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Channel** node runs one channel action of Microsoft Graph, chosen in `operation`:

| `operation` | What it does | Graph request |
|-------------|--------------|---------------|
| `get` | Get one channel | `GET /teams/{teamId}/channels/{channelId}` |
| `list` | List the channels of a team | `GET /teams/{teamId}/channels` |
| `create` | Create a channel | `POST /teams/{teamId}/channels` |
| `update` | Rename a channel or change its description | `PATCH /teams/{teamId}/channels/{channelId}` |
| `delete` | Delete a channel | `DELETE /teams/{teamId}/channels/{channelId}` |
| `messageCreate` | Post a message to a channel | `POST /teams/{teamId}/channels/{channelId}/messages` |
| `messageList` | List the messages of a channel | `GET /teams/{teamId}/channels/{channelId}/messages` |

### Key Features

- **Seven actions** on channels and channel messages in one node
- **Text or HTML messages**
- **App or user authentication:** Azure app credentials, or a user's access token

### Use Cases

- Create a channel for each new project
- Post build or alert messages to a channel
- Read the latest messages of a channel for a summary
- Archive a channel's name and description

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
| `get`, `list` | `Channel.ReadBasic.All` |
| `create` | `Channel.Create` |
| `update` | `ChannelSettings.ReadWrite.All` |
| `delete` | `Channel.Delete.All` |
| `messageList` | `ChannelMessage.Read.All` |
| `messageCreate` | `ChannelMessage.Send` (delegated, with `accessToken`) |

Microsoft Graph sends messages to channels and chats only on behalf of a user: set `accessToken` to a delegated token with the permission in the table. The app's own credentials (application permissions) cannot post messages.

### Operation Settings

| Parameter | Type | Default | Used by | Description |
|-----------|------|---------|---------|-------------|
| `operation` | `enum` | `get` | — | `get`, `list`, `create`, `update`, `delete`, `messageCreate` or `messageList` |
| `teamId` | `string` | — | all | ID of the team |
| `channelId` | `string` | — | `get`, `update`, `delete`, `messageCreate`, `messageList` | ID of the channel |
| `displayName` | `string` | — | `create`, `update` | Name of the channel |
| `description` | `string` | — | `create`, `update` | Description of the channel |
| `contentType` | `enum` | `text` | `messageCreate` | `text` or `html` |
| `content` | `string` | — | `messageCreate` | Text of the message |
| `top` | `number` | — | `messageList` | Maximum number of messages (up to 50) |

To find a team ID, open the team in Teams, choose **Get link to team**: the `groupId` in the link is the team ID. A channel ID (`19:...@thread.tacv2`) is in the link of the channel.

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
| `success` | `object` | Graph's response: a channel, a message, or a list in `value`. `{ ok: true }` for `delete` |
| `error` | `object` | Emitted when the request fails |

### Output Example (`create`)

```json
{
  "id": "19:4a95f7d8db4c4e7fae857bcebe0623e6@thread.tacv2",
  "createdDateTime": "2026-12-24T09:30:00.000Z",
  "displayName": "Project Alpha",
  "description": "Updates for Project Alpha",
  "email": "",
  "webUrl": "https://teams.microsoft.com/l/channel/19%3a4a95f7d8...%40thread.tacv2/Project%20Alpha?groupId=...",
  "membershipType": "standard"
}
```

### Output Example (`list`, `messageList`)

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#teams('...')/channels",
  "value": [
    { "id": "19:...@thread.tacv2", "displayName": "General", "membershipType": "standard" },
    { "id": "19:...@thread.tacv2", "displayName": "Project Alpha", "membershipType": "standard" }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List the Channels of a Team

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "operation": "list",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315"
}
```

### Example: Create a Channel

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "operation": "create",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
  "displayName": "Project {{input.projectName}}",
  "description": "Updates for the project"
}
```

### Example: Post a Message as a User

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "accessToken": "{{input.userToken}}",
  "operation": "messageCreate",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
  "channelId": "19:4a95f7d8db4c4e7fae857bcebe0623e6@thread.tacv2",
  "contentType": "html",
  "content": "<b>Build passed</b> on main"
}
```

### Example: Read the Last 10 Messages

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "operation": "messageList",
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
title: Get a Teams channel
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Microsoft Teams - Channel** reads one channel of a team (`get`).
3. **Log** shows the channel: name, description, link.

Set the app credentials, `teamId` and `channelId` before running it.

### Common Patterns

- **Project setup:** Webhook (new project) → Channel (`create`) → Channel (`messageCreate`, welcome message)
- **Digest:** Schedule → Channel (`messageList`) → LLM (summarise) → email
- **React to new channels:** [On New Channel Trigger](/docs/teams-on-new-channel-trigger) → Channel (`get`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Graph error: 400 ... channel name already existed`

**Cause:** A channel with this name exists, or existed and was deleted recently.

**Solution:** Choose another `displayName`.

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
- [Microsoft Teams - Planner](/docs/teams-planner) - All Planner task actions in one node
- [Teams - Create Channel](/docs/teams-create-channel) - Create a channel
- [Teams - Create Channel Message](/docs/teams-create-channel-message) - Post a message to a channel
- [Microsoft Teams - On New Channel Trigger](/docs/teams-on-new-channel-trigger) - Start a workflow when a channel is created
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
