---
node_id: "teams-create-planner-task"
title: "Teams - Create Planner Task"
description: "Create a task in a Microsoft Planner plan, in a bucket and assigned to users"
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
  - teams-on-new-planner-task-trigger
---

<!-- SECTION: header -->
# Teams - Create Planner Task

> **Category:** Integrations | **Type:** Action Node

Create a task in a [Microsoft Planner](https://www.microsoft.com/microsoft-365/planner) plan, as shown in the Planner tab of Teams.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Teams - Create Planner Task** node creates a task through Microsoft Graph (`POST /planner/tasks`). Choose the plan, and optionally the bucket (column) and the people assigned. It returns the new task.

### Key Features

- **Bucket choice:** put the task in the right column
- **Assignments:** assign one or more users
- **Task ID in the output:** update or track it later

### Use Cases

- Turn a form, email or ticket into a task
- Create follow-up tasks after a meeting
- Assign onboarding tasks to a new employee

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
| `bucketId` | `string` | ❌ No | — | ID of the bucket (column). Empty puts the task in the plan's first bucket |
| `title` | `string` | ✅ Yes | — | Title of the task |
| `assignments` | `object` | ❌ No | — | Who the task is assigned to, keyed by user ID (see below) |

The node calls Microsoft Graph with a token it gets from your Azure app (client credentials), or with the `accessToken` you give.

1. In the [Azure portal](https://portal.azure.com), go to **Microsoft Entra ID → App registrations → New registration**.
2. Copy the **Directory (tenant) ID** and the **Application (client) ID**.
3. Under **Certificates & secrets**, create a client secret and copy its value.
4. Under **API permissions**, add the Microsoft Graph permissions below, then click **Grant admin consent**.

To act as a signed-in user, also set `accessToken` to a delegated Graph token, for example from [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Such a token lasts about one hour.

Graph permission: `Tasks.ReadWrite.All` (application) or `Tasks.ReadWrite` (delegated).

**Assignments format:** one entry per user ID, each with the same value:

```json
{
  "8b081ef6-4792-4def-b2c9-c363a1bf41d5": {
    "@odata.type": "#microsoft.graph.plannerAssignment",
    "orderHint": " !"
  }
}
```

**Finding the IDs:** a plan ID is in the address of the plan in Planner on the web (`/plan/<planId>`), or from `GET /groups/{groupId}/planner/plans`. Bucket IDs come from `GET /planner/plans/{planId}/buckets`. A user ID is the **Object ID** of the user in Microsoft Entra ID.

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
| `success` | `object` | The new task |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "id": "01gzSlKkIUSUl6DF_EilrmQAKDhh",
  "planId": "xqQg5FS2LkCp935s-FIFm2QAFkHM",
  "bucketId": "gcrYAaAkgU2EQUvpkNNXLGQAGTtu",
  "title": "Prepare the Q1 budget",
  "percentComplete": 0,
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

### Example: Task in a Bucket, Assigned to a User

```json
{
  "tenantId": "your-tenant-id",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "planId": "xqQg5FS2LkCp935s-FIFm2QAFkHM",
  "bucketId": "gcrYAaAkgU2EQUvpkNNXLGQAGTtu",
  "title": "Review ticket #{{input.ticketId}}",
  "assignments": {
    "8b081ef6-4792-4def-b2c9-c363a1bf41d5": {
      "@odata.type": "#microsoft.graph.plannerAssignment",
      "orderHint": " !"
    }
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Planner task
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Teams - Create Planner Task** creates the task `Task created by Fusion` in a plan.
3. **Log** shows the new task and its `id`.

Set the app credentials and `planId` before running it.

### Common Patterns

- **Ticket to task:** helpdesk trigger → Teams - Create Planner Task
- **Meeting follow-up:** LLM (extract action items) → Loop → Teams - Create Planner Task
- **Track new tasks:** [On New Planner Task Trigger](/docs/teams-on-new-planner-task-trigger) → notify

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Graph error: 400 ... assignments`

**Cause:** The `assignments` object is not in the Planner format, or a user ID is wrong.

**Solution:** Use the format shown in **Configuration**, with Entra ID object IDs of members of the plan's group.

#### `Graph error: 403 ...` on a plan

**Cause:** The app or user is not allowed in the group that owns the plan.

**Solution:** Grant `Tasks.ReadWrite.All` with admin consent, or use a token of a member of the group.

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
- [Microsoft Teams - On New Planner Task Trigger](/docs/teams-on-new-planner-task-trigger) - Start a workflow on new tasks
- [Microsoft Teams - Channel](/docs/teams-channel) - All channel and channel message actions in one node
- [Microsoft Graph Teams API](https://learn.microsoft.com/graph/api/resources/teams-api-overview) - Full reference of each response

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
