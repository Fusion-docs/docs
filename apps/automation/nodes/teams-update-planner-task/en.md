---
node_id: "teams-update-planner-task"
title: "Teams - Update Planner Task"
description: "Change the title, progress or assignees of a Microsoft Planner task"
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
  - microsoft-graph
related_nodes:
  - teams-planner
  - teams-get-planner-task
---

<!-- SECTION: header -->
# Teams - Update Planner Task

> **Category:** Integrations | **Type:** Action Node

Change a task of a [Microsoft Planner](https://www.microsoft.com/microsoft-365/planner) plan.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Update Planner Task** node changes a task through Microsoft Graph (`PATCH /planner/tasks/{taskId}`): its title, its progress or the people assigned. Only the fields you fill are changed. Planner needs the task's current ETag, from [Teams - Get Planner Task](/docs/teams-get-planner-task).

### Key Features

- **Title, progress and assignees**
- **Only filled fields change**
- **Safe updates:** the ETag makes sure nobody changed the task in between

### Use Cases

- Mark a task as completed when a workflow finishes
- Reassign a task
- Rename a task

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
| `taskId` | `string` | ✅ Yes | — | ID of the task |
| `etag` | `string` | ✅ Yes for Planner | — | The task's `@odata.etag`, from [Teams - Get Planner Task](/docs/teams-get-planner-task) |
| `title` | `string` | ❌ No | — | New title |
| `percentComplete` | `number` | ❌ No | — | `0` (not started), `50` (in progress) or `100` (completed) |
| `assignments` | `object` | ❌ No | — | Assignees to add, keyed by user ID. Set a user to `null` to remove them |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Tasks.ReadWrite.All` (application) or `Tasks.ReadWrite` (delegated).

**Assignments format:**

```json
{
  "8b081ef6-4792-4def-b2c9-c363a1bf41d5": {
    "@odata.type": "#microsoft.graph.plannerAssignment",
    "orderHint": " !"
  },
  "5f8c2a19-3b7e-4d61-9a0c-7e2b4d8f1c36": null
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the action. Its values can be used in fields through expressions, e.g. `{{input['@odata.etag']}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | Graph's response body: empty when the update worked |
| `error` | `object` | Emitted when the request fails |

Graph answers an update with no content, so the output is empty. Read the task with [Teams - Get Planner Task](/docs/teams-get-planner-task) to see its new values.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Complete a Task (after Get Planner Task)

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "taskId": "{{input.id}}",
  "etag": "{{input['@odata.etag']}}",
  "percentComplete": 100
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Update a Planner task
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Update Planner Task** sets the progress of a task to 50 % (in progress).
3. **Log** shows the result.

Set the app credentials, `taskId` and `etag` (from [Teams - Get Planner Task](/docs/teams-get-planner-task)) before running it.

### Common Patterns

- **Complete a task:** [Teams - Get Planner Task](/docs/teams-get-planner-task) → Teams - Update Planner Task (`etag` from the previous node)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Graph error: 412 ...` / `400 ... If-Match`

**Cause:** `etag` is empty or old: the task changed since you read it.

**Solution:** Read the task again with [Teams - Get Planner Task](/docs/teams-get-planner-task) and pass its new `@odata.etag`.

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
- [Microsoft Teams - On Planner Task Updated Trigger](/docs/teams-on-planner-task-updated-trigger) - Start a workflow when a task changes
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
