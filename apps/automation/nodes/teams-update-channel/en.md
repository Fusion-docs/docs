---
node_id: "teams-update-channel"
title: "Teams - Update Channel"
description: "Rename a Microsoft Teams channel or change its description"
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
  - teams-get-channel
---

<!-- SECTION: header -->
# Teams - Update Channel

> **Category:** Integrations | **Type:** Action Node

Rename a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) channel or change its description.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Update Channel** node changes a channel through Microsoft Graph (`PATCH /teams/{teamId}/channels/{channelId}`). Only the fields you fill are changed.

### Key Features

- **Rename** a channel
- **Change the description**
- **Only filled fields change**

### Use Cases

- Add a prefix such as `[Closed]` when a project ends
- Keep a channel description in sync with a project tool
- Rename channels in bulk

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
| `displayName` | `string` | ❌ No | — | New name of the channel |
| `description` | `string` | ❌ No | — | New description of the channel |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `ChannelSettings.ReadWrite.All`.

To find a team ID, open the team in Teams, choose **Get link to team**: the `groupId` in the link is the team ID. A channel ID (`19:...@thread.tacv2`) is in the link of the channel. The **General** channel cannot be renamed.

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
| `success` | `object` | Graph's response |
| `error` | `object` | Emitted when the request fails |

Graph answers an update with no content. Read the channel with [Teams - Get Channel](/docs/teams-get-channel) to see its new values.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Mark a Channel as Closed

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
  "channelId": "19:4a95f7d8db4c4e7fae857bcebe0623e6@thread.tacv2",
  "displayName": "[Closed] Project Alpha",
  "description": "Project closed on {{input.closedAt}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Update a Teams channel
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Update Channel** changes the description of a channel.
3. **Log** shows the result.

Set the app credentials, `teamId` and `channelId` before running it.

### Common Patterns

- **Project closing:** Webhook (project closed) → Teams - Update Channel (`[Closed]` prefix)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Graph error: 400 ... channel name already existed`

**Cause:** Another channel has this name.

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

- [Microsoft Teams - Channel](/docs/teams-channel) - All channel and channel message actions in one node
- [Teams - Get Channel](/docs/teams-get-channel) - Get one channel
- [Teams - Create Channel](/docs/teams-create-channel) - Create a channel
- [Teams - Delete Channel](/docs/teams-delete-channel) - Delete a channel
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
