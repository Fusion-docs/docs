---
node_id: "teams-on-new-channel-trigger"
title: "Microsoft Teams - On New Channel Trigger"
description: "Start a workflow when a channel is created in a Microsoft Teams team, by polling"
category: "triggers"
subcategory: "microsoft"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - trigger
  - teams
  - channel
  - polling
related_nodes:
  - teams-channel
  - teams-get-channel
---

<!-- SECTION: header -->
# Microsoft Teams - On New Channel Trigger

> **Category:** Triggers | **Type:** Trigger Node

Start a workflow when a channel is created in a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) team.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **On New Channel** trigger reads the channels of a team when the workflow starts, then every `pollInterval` seconds (`GET /teams/{teamId}/channels`). Each channel that was not there before starts one run.

### Key Features

- **Only new channels:** channels that exist at start are ignored
- **One run per channel**
- **Errors on the `error` output**

### Use Cases

- Post a welcome message in each new channel
- Log channel creation for an audit
- Add a tab or a Planner plan when a channel is created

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
| `teamId` | `string` | ✅ Yes | — | ID of the team to watch |
| `pollInterval` | `number` | ❌ No | `30` | Seconds between two checks |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Channel.ReadBasic.All`.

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
| `success` | `object` | The new channel |
| `error` | `object` | `{ error, reason }` when a check fails |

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

### Example: Check Every Minute

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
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
title: Log new Teams channels
```

### How It Flows

1. **Microsoft Teams - On New Channel Trigger** checks the team every 30 seconds and fires for each new channel.
2. **Log** shows the new channel.

Set the app credentials and `teamId`, start the workflow, then create a channel in the team.

### Common Patterns

- **Welcome message:** On New Channel → [Teams - Create Channel Message](/docs/teams-create-channel-message) (`channelId` = `id`)
- **Audit:** On New Channel → database

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### No run starts

**Cause:** Nothing new since the workflow started, or the authentication fails.

**Solution:** Look at the `error` output. Test the same settings with [Teams - List Channels](/docs/teams-list-channels).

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
- [Teams - Create Channel Message](/docs/teams-create-channel-message) - Post a message to a channel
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
