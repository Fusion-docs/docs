---
node_id: "teams-delete-channel"
title: "Teams - Delete Channel"
description: "Delete a channel from a Microsoft Teams team"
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
  - delete
  - microsoft-graph
related_nodes:
  - teams-channel
  - teams-get-channel
---

<!-- SECTION: header -->
# Teams - Delete Channel

> **Category:** Integrations | **Type:** Action Node

Delete a channel of a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) team.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Delete Channel** node deletes a channel through Microsoft Graph (`DELETE /teams/{teamId}/channels/{channelId}`). An owner can restore a deleted channel from the team's **Manage team → Channels** page for 30 days.

### Key Features

- **One step:** team ID and channel ID
- **Simple result:** `{ ok: true }` when done

### Use Cases

- Remove a project channel when the project closes
- Clean up channels created for tests or events
- Delete incident channels after the review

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
| `channelId` | `string` | ✅ Yes | — | ID of the channel to delete |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Channel.Delete.All`.

To find a team ID, open the team in Teams, choose **Get link to team**: the `groupId` in the link is the team ID. A channel ID (`19:...@thread.tacv2`) is in the link of the channel. The **General** channel cannot be deleted.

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
| `success` | `object` | `{ ok: true }` |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{ "ok": true }
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Delete a Project Channel

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
  "channelId": "{{input.channelId}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete a Teams channel
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Delete Channel** deletes a channel of a team.
3. **Log** shows `{ ok: true }`.

Set the app credentials, `teamId` and `channelId` before running it. The channel is deleted.

### Common Patterns

- **Project closing:** Webhook (project closed) → [Teams - Get Channel](/docs/teams-get-channel) → Teams - Delete Channel
- **Cleanup:** [Teams - List Channels](/docs/teams-list-channels) → Function (pick old ones) → Loop → Teams - Delete Channel

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Graph error: 400 ... General channel cannot be deleted`

**Cause:** The channel is the team's **General** channel.

**Solution:** Choose another channel.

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
- [Teams - List Channels](/docs/teams-list-channels) - List the channels of a team
- [Teams - Get Channel](/docs/teams-get-channel) - Get one channel
- [Teams - Create Channel](/docs/teams-create-channel) - Create a channel
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
