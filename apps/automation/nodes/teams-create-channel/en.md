---
node_id: "teams-create-channel"
title: "Teams - Create Channel"
description: "Create a channel in a Microsoft Teams team"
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
  - microsoft-graph
related_nodes:
  - teams-channel
  - teams-create-channel-message
---

<!-- SECTION: header -->
# Teams - Create Channel

> **Category:** Integrations | **Type:** Action Node

Create a channel in a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) team.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Create Channel** node creates a standard channel in a team through Microsoft Graph (`POST /teams/{teamId}/channels`) and returns the new channel, with its ID.

### Key Features

- **One step:** team, name and description
- **Channel ID in the output:** ready to post a first message
- **App or user authentication**

### Use Cases

- Create a channel for each new project or client
- Open an incident channel when an alert fires
- Set up channels from a list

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
| `displayName` | `string` | ✅ Yes | — | Name of the channel, up to 50 characters |
| `description` | `string` | ❌ No | — | Description of the channel |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Channel.Create`.

To find a team ID, open the team in Teams, choose **Get link to team**: the `groupId` in the link is the team ID. A channel ID (`19:...@thread.tacv2`) is in the link of the channel.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the action. Its values can be used in fields through expressions, e.g. `{{input.projectName}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The new channel |
| `error` | `object` | Emitted when the request fails |

### Output Example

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

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Channel per Project

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
  "displayName": "Project {{input.projectName}}",
  "description": "Updates for {{input.projectName}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Teams channel
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Create Channel** creates the channel `Fusion Demo` in a team.
3. **Log** shows the new channel and its `id`.

Set the app credentials and `teamId` before running it.

### Common Patterns

- **Project setup:** Webhook (new project) → Teams - Create Channel → [Teams - Create Channel Message](/docs/teams-create-channel-message) (channel ID from the output)
- **Incident room:** monitoring alert → Teams - Create Channel

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Graph error: 400 ... channel name already existed`

**Cause:** A channel with this name exists, or existed and was deleted recently.

**Solution:** Choose another `displayName`.

#### `Graph error: 400 ... invalid characters`

**Cause:** The name contains characters Teams does not allow, such as `~ # % & * { } + / \ : < > ? | ' "`.

**Solution:** Remove them from `displayName`.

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
- [Microsoft Teams - On New Channel Trigger](/docs/teams-on-new-channel-trigger) - Start a workflow when a channel is created
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
