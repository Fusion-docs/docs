---
node_id: "teams-on-new-team-member-trigger"
title: "Microsoft Teams - On New Team Member Trigger"
description: "Start a workflow for the members of a Microsoft Teams team, then for each new member, by polling"
category: "triggers"
subcategory: "microsoft"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - trigger
  - teams
  - team-member
  - polling
related_nodes:
  - teams-channel
  - teams-create-chat-message
---

<!-- SECTION: header -->
# Microsoft Teams - On New Team Member Trigger

> **Category:** Triggers | **Type:** Trigger Node

Start a workflow when someone joins a [Microsoft Teams](https://www.microsoft.com/microsoft-teams) team.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **On New Team Member** trigger reads the members of a team every `pollInterval` seconds (`GET /teams/{teamId}/members`). The first check emits every current member; after that, each member not seen before starts one run.

### Key Features

- **One run per member**, with name, email and roles
- **First check lists the whole team:** useful to load the current members

### Use Cases

- Send a welcome message to new members
- Add new members to a CRM or an onboarding list
- Keep a list of team members up to date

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

Graph permission: `TeamMember.Read.All`.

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
| `success` | `object` | One member per run |
| `error` | — | Not used: errors of the checks are written in the engine logs |

### Output Example

```json
{
  "@odata.type": "#microsoft.graph.aadUserConversationMember",
  "id": "MCMjMjQzMmI1N2ItMGFiZC00M2RiLWFhN2ItMTZlYWRkMTE1ZDM0IyMxOWE3ZjQ3MC1iM2VmLTQ5NjYtOWY5Yy1iMTU2ZjA0ZTU2YjU=",
  "roles": ["owner"],
  "displayName": "Ada Lovelace",
  "userId": "8b081ef6-4792-4def-b2c9-c363a1bf41d5",
  "email": "ada@example.com"
}
```

To act only on people who join after the start, skip the runs of the first check, for example by storing the `userId` values in a database.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Watch a Team Every 5 Minutes

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "teamId": "02bd9fd6-8f93-4758-87c3-1fb73740a315",
  "pollInterval": 300
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Log Teams team members
```

### How It Flows

1. **Microsoft Teams - On New Team Member Trigger** checks the team every 30 seconds and fires for each member it has not seen.
2. **Log** shows each member.

Set the app credentials and `teamId`, then start the workflow.

### Common Patterns

- **Welcome:** On New Team Member → [Teams - Create Chat Message](/docs/teams-create-chat-message) or email
- **Onboarding:** On New Team Member → [Teams - Create Planner Task](/docs/teams-create-planner-task)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### No run starts

**Cause:** Nothing new since the last check, or the authentication fails. Errors of the checks are written in the engine logs.

**Solution:** Test the same settings with [Microsoft Teams - Channel](/docs/teams-channel) (`list`): it shows the error on its `error` output.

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
- [Teams - Create Chat Message](/docs/teams-create-chat-message) - Post a message to a chat
- [Teams - Create Planner Task](/docs/teams-create-planner-task) - Create a Planner task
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
