---
node_id: "teams-list-channels"
title: "Teams - List Channels"
description: "List the channels of a Microsoft Teams team"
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
  - list
  - microsoft-graph
related_nodes:
  - teams-channel
  - teams-get-channel
---

<!-- SECTION: header -->
# Teams - List Channels

> **Category:** Integrations | **Type:** Action Node

List the channels of a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) team.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - List Channels** node reads the channels of a team through Microsoft Graph (`GET /teams/{teamId}/channels`). The channels are in `value`.

### Key Features

- **Every channel of the team** with its ID, name and type
- **App or user authentication**

### Use Cases

- Find a channel's ID from its name
- Loop over the channels of a team
- Audit the channels of a team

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
| `top` | `number` | ❌ No | — | Maximum number of channels. Leave empty to get every channel |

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

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the action. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ value: [channels] }` |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#...",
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

### Example: List Channels

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Teams channels
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - List Channels** lists the channels of a team.
3. **Log** shows the channels in `value`.

Set the app credentials and `teamId` before running it.

### Common Patterns

- **Find a channel:** Teams - List Channels → Function (match `displayName`) → [Teams - Create Channel Message](/docs/teams-create-channel-message)
- **Audit:** Schedule → Teams - List Channels → Google Sheets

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
- [Teams - Get Channel](/docs/teams-get-channel) - Get one channel
- [Teams - Create Channel](/docs/teams-create-channel) - Create a channel
- [Teams - List Channel Messages](/docs/teams-list-channel-messages) - List the messages of a channel
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
