---
node_id: "teams-on-new-planner-task-trigger"
title: "Microsoft Teams - On New Planner Task Trigger"
description: "Start a workflow when a task is created in a Microsoft Planner plan, by polling"
category: "triggers"
subcategory: "microsoft"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - trigger
  - teams
  - planner
  - task
  - polling
related_nodes:
  - teams-planner
  - teams-on-planner-task-updated-trigger
---

<!-- SECTION: header -->
# Microsoft Teams - On New Planner Task Trigger

> **Category:** Triggers | **Type:** Trigger Node

Start a workflow when a task is created in a [Microsoft Planner](https://www.microsoft.com/microsoft-365/planner) plan.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **On New Planner Task** trigger reads the tasks of a plan when the workflow starts, then every `pollInterval` seconds (`GET /planner/plans/{planId}/tasks`). Each task that was not there before starts one run.

### Key Features

- **Only new tasks:** tasks that exist at start are ignored
- **One run per task**
- **Errors on the `error` output**

### Use Cases

- Notify the people assigned to a new task
- Copy new tasks to another tool (Jira, a sheet)
- Add a default checklist or due date to new tasks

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
| `planId` | `string` | ✅ Yes | — | ID of the Planner plan to watch |
| `pollInterval` | `number` | ❌ No | `30` | Seconds between two checks |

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

None: this is a trigger node.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The new task |
| `error` | `object` | `{ error, reason }` when a check fails |

### Output Example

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

### Example: Watch a Plan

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
title: Log new Planner tasks
```

### How It Flows

1. **Microsoft Teams - On New Planner Task Trigger** checks the plan every 30 seconds and fires for each new task.
2. **Log** shows the new task.

Set the app credentials and `planId`, start the workflow, then add a task to the plan.

### Common Patterns

- **Notify:** On New Planner Task → [Teams - Create Chat Message](/docs/teams-create-chat-message)
- **Sync:** On New Planner Task → Jira or Google Sheets

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### No run starts

**Cause:** Nothing new since the workflow started, or the authentication fails.

**Solution:** Look at the `error` output. Test the same settings with [Teams - List Planner Tasks](/docs/teams-list-planner-tasks).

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
- [Teams - List Planner Tasks](/docs/teams-list-planner-tasks) - List the tasks of a plan
- [Microsoft Teams - On Planner Task Updated Trigger](/docs/teams-on-planner-task-updated-trigger) - Start a workflow when a task changes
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
