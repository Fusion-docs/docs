---
node_id: "teams-list-planner-tasks"
title: "Teams - List Planner Tasks"
description: "List the tasks of a Microsoft Planner plan"
category: "integrations"
subcategory: "microsoft"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - teams
  - planner
  - task
  - list
  - microsoft-graph
related_nodes:
  - teams-planner
  - teams-get-planner-task
---

<!-- SECTION: header -->
# Teams - List Planner Tasks

> **Category:** Integrations | **Type:** Action Node

List the tasks of a [Microsoft Planner](https://www.microsoft.com/microsoft-365/planner) plan.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - List Planner Tasks** node reads the tasks of a plan through Microsoft Graph (`GET /planner/plans/{planId}/tasks`). The tasks are in `value`.

### Key Features

- **Every task of the plan** with title, progress, dates and assignments
- **App or user authentication**

### Use Cases

- Send a weekly list of late tasks
- Export a plan to a sheet
- Count open tasks per person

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
| `planId` | `string` | ✅ Yes | — | ID of the Planner plan |
| `top` | `number` | ❌ No | — | Maximum number of tasks. Leave empty to get every task |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Tasks.Read.All` (application) or `Tasks.Read` (delegated).

A plan ID is in the address of the plan in Planner on the web (`/plan/<planId>`), or from `GET /groups/{groupId}/planner/plans`. A task ID is the `id` returned by [Teams - Create Planner Task](/docs/teams-create-planner-task) or [Teams - List Planner Tasks](/docs/teams-list-planner-tasks).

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
| `success` | `object` | `{ value: [tasks] }` |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#...",
  "value": [
    { "id": "01gzSlKkIUSUl6DF_EilrmQAKDhh", "title": "Prepare the Q1 budget", "percentComplete": 50, "dueDateTime": "2027-01-15T17:00:00Z" },
    { "id": "02hzTmLlJVTVm7EG_FjmsnRBLEii", "title": "Book the venue", "percentComplete": 0, "dueDateTime": null }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List Tasks

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "planId": "xqQg5FS2LkCp935s-FIFm2QAFkHM"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Planner tasks
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - List Planner Tasks** lists the tasks of a plan.
3. **Log** shows the tasks in `value`.

Set the app credentials and `planId` before running it.

### Common Patterns

- **Late tasks report:** Schedule → Teams - List Planner Tasks → Function (past `dueDateTime`, not `100`) → email
- **Export:** Teams - List Planner Tasks → Google Sheets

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

- [Microsoft Teams - Planner](/docs/teams-planner) - All Planner task actions in one node
- [Teams - Get Planner Task](/docs/teams-get-planner-task) - Get one Planner task
- [Teams - Create Planner Task](/docs/teams-create-planner-task) - Create a Planner task
- [Teams - Delete Planner Task](/docs/teams-delete-planner-task) - Delete a Planner task
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
