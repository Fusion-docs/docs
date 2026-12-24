---
node_id: "teams-delete-planner-task"
title: "Teams - Delete Planner Task"
description: "Delete a Microsoft Planner task"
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
  - delete
  - microsoft-graph
related_nodes:
  - teams-planner
  - teams-get-planner-task
---

<!-- SECTION: header -->
# Teams - Delete Planner Task

> **Category:** Integrations | **Type:** Action Node

Delete a task of a [Microsoft Planner](https://www.microsoft.com/microsoft-365/planner) plan.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Delete Planner Task** node deletes a task through Microsoft Graph (`DELETE /planner/tasks/{taskId}`). A deleted task cannot be restored.

### Key Features

- **One step:** the task ID
- **Simple result:** `{ success: true }` when done

### Use Cases

- Remove tasks of a cancelled project
- Clean up tasks created for tests
- Delete duplicate tasks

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
| `taskId` | `string` | ✅ Yes | — | ID of the task to delete |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Tasks.ReadWrite.All` (application) or `Tasks.ReadWrite` (delegated).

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
| `success` | `object` | `{ success: true }` |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{ "success": true }
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Delete a Task

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "taskId": "{{input.taskId}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete a Planner task
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Delete Planner Task** deletes one task.
3. **Log** shows `{ success: true }`.

Set the app credentials and `taskId` before running it. The task is deleted.

### Common Patterns

- **Cleanup:** [Teams - List Planner Tasks](/docs/teams-list-planner-tasks) → Function (pick tasks) → Loop → Teams - Delete Planner Task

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
- [Teams - List Planner Tasks](/docs/teams-list-planner-tasks) - List the tasks of a plan
- [Teams - Create Planner Task](/docs/teams-create-planner-task) - Create a Planner task
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
