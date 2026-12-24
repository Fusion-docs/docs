---
node_id: "teams-planner"
title: "Microsoft Teams - Planner"
description: "Create, get, list, update and delete Microsoft Planner tasks"
category: "integrations"
subcategory: "microsoft"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - teams
  - planner
  - task
  - microsoft-graph
related_nodes:
  - teams-create-planner-task
  - teams-on-new-planner-task-trigger
---

<!-- SECTION: header -->
# Microsoft Teams - Planner

> **Category:** Integrations | **Type:** Action Node

Manage the tasks of a [Microsoft Planner](https://www.microsoft.com/microsoft-365/planner) plan through Microsoft Graph.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Planner** node runs one task action, chosen in `operation`:

| `operation` | What it does | Graph request |
|-------------|--------------|---------------|
| `create` | Create a task | `POST /planner/tasks` |
| `get` | Get one task | `GET /planner/tasks/{taskId}` |
| `list` | List the tasks of a plan | `GET /planner/plans/{planId}/tasks` |
| `update` | Change a task's progress | `PATCH /planner/tasks/{taskId}` |
| `delete` | Delete a task | `DELETE /planner/tasks/{taskId}` |

### Key Features

- **Five task actions** in one node
- **Buckets and assignments** when creating
- **App or user authentication**

### Use Cases

- Create tasks from tickets, emails or forms
- Mark a task as done when a workflow finishes
- Report on the tasks of a plan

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

Graph permission: `Tasks.ReadWrite.All` (application) or `Tasks.ReadWrite` (delegated). `Tasks.Read.All` is enough for `get` and `list`.

### Operation Settings

| Parameter | Type | Default | Used by | Description |
|-----------|------|---------|---------|-------------|
| `operation` | `enum` | `list` | — | `create`, `get`, `list`, `update` or `delete` |
| `planId` | `string` | — | `create`, `list` | ID of the plan |
| `title` | `string` | — | `create` | Title of the task |
| `bucketId` | `string` | — | `create` | ID of the bucket (column) |
| `assignments` | `object` | — | `create` | Who the task is assigned to, keyed by user ID (format in [Teams - Create Planner Task](/docs/teams-create-planner-task)) |
| `taskId` | `string` | — | `get`, `update`, `delete` | ID of the task |
| `percentComplete` | `number` | — | `update` | `0` (not started), `50` (in progress) or `100` (completed) |
| `etag` | `string` | — | `update` | The task's `@odata.etag`, from `get`. Planner needs it to change a task |
| `top` | `number` | — | `list` | Leave empty to get every task |

A plan ID is in the address of the plan in Planner on the web (`/plan/<planId>`), or from `GET /groups/{groupId}/planner/plans`. A task ID is the `id` returned by [Teams - Create Planner Task](/docs/teams-create-planner-task) or [Teams - List Planner Tasks](/docs/teams-list-planner-tasks).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the action. Its values can be used in fields through expressions, e.g. `{{input.taskId}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Graph's response: a task, or a list in `value`. `{ ok: true }` for `update` and `delete` |
| `error` | `object` | Emitted when the request fails |

### Output Example (`create`, `get`)

```json
{
  "id": "01gzSlKkIUSUl6DF_EilrmQAKDhh",
  "planId": "xqQg5FS2LkCp935s-FIFm2QAFkHM",
  "bucketId": "gcrYAaAkgU2EQUvpkNNXLGQAGTtu",
  "title": "Prepare the Q1 budget",
  "percentComplete": 50,
  "priority": 5,
  "dueDateTime": "2027-01-15T17:00:00Z",
  "createdDateTime": "2026-12-24T09:30:00.000Z",
  "assignments": {
    "8b081ef6-4792-4def-b2c9-c363a1bf41d5": { "assignedDateTime": "2026-12-24T09:30:00.000Z", "orderHint": "8585..." }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List the Tasks of a Plan

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "operation": "list",
  "planId": "xqQg5FS2LkCp935s-FIFm2QAFkHM"
}
```

### Example: Mark a Task as Completed

First read the task with `get` to have its `@odata.etag`, then:

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "operation": "update",
  "taskId": "{{input.id}}",
  "percentComplete": 100,
  "etag": "{{input['@odata.etag']}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Planner tasks with the Planner node
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Microsoft Teams - Planner** lists the tasks of a plan (`list`).
3. **Log** shows the tasks in `value`.

Set the app credentials and `planId` before running it.

### Common Patterns

- **Close a task:** Planner (`get`) → Planner (`update`, `percentComplete: 100`, `etag` from `get`)
- **Ticket to task:** helpdesk trigger → Planner (`create`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Graph error: 412 ... precondition`

**Cause:** The `etag` is old: the task changed since you read it.

**Solution:** Read the task again with `get` and use its new `@odata.etag`.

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

- [Teams - Create Planner Task](/docs/teams-create-planner-task) - Create a Planner task
- [Teams - Get Planner Task](/docs/teams-get-planner-task) - Get one Planner task
- [Teams - List Planner Tasks](/docs/teams-list-planner-tasks) - List the tasks of a plan
- [Teams - Update Planner Task](/docs/teams-update-planner-task) - Change a task's title, progress or assignees
- [Microsoft Teams - On New Planner Task Trigger](/docs/teams-on-new-planner-task-trigger) - Start a workflow on new tasks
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
