---
node_id: "todoist-comment-action"
title: "Todoist Comment"
description: "Add, read, update and delete comments on Todoist tasks and projects."
category: "integrations"
subcategory: "project-management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - todoist
  - comments
  - productivity
  - project-management
related_nodes:
  - todoist-task-action
  - todoist-project-action
---

<!-- SECTION: overview -->
# Todoist Comment

> **Category:** Integrations | **Subcategory:** Project Management &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage **comments** in [Todoist](https://todoist.com): add a comment to a task, list the comments of a task or a project, read, edit or delete one comment. The node uses the official Todoist SDK (`@doist/todoist-sdk`, Todoist API v1).

### Use Cases

- **Status updates:** Add a comment to a task when a related ticket, order or build changes.
- **Audit trail:** Log what an automation did directly on the task.
- **Reports:** Collect the comments of a project for a weekly summary.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | Yes | Todoist API token: **Settings → Integrations → Developer → API token**. |

### Operations

| Operation | Required fields | SDK call |
|-----------|-----------------|----------|
| `Create` (default) | `taskId`, `content` | `addComment` |
| `Get` | `commentId` | `getComment` |
| `Get Many` | `filters` + `filterTaskId` or `filterProjectId` | `getComments` |
| `Update` | `commentId`, `content` | `updateComment` |
| `Delete` | `commentId` | `deleteComment` |

### Parameters

| Parameter | Type | Operations | Description |
|-----------|------|------------|-------------|
| `taskId` | `string` | Create | Task to comment on. |
| `content` | `string` | Create, Update | Text of the comment. Markdown works. |
| `commentId` | `string` | Get, Update, Delete | Comment ID (from Create or Get Many). |
| `filters` | `enum` | Get Many | `By Task` (default) or `By Project`. Todoist takes one or the other, never both. |
| `filterTaskId` | `string` | Get Many, By Task | Task whose comments to list. |
| `filterProjectId` | `string` | Get Many, By Project | Project whose comments to list (project comments only, not the comments of its tasks). |

IDs are the Todoist v1 IDs (letters and numbers, e.g. `6X7rfFVPjhvv84XG`). Get them from the **Todoist Task** or **Todoist Project** nodes, or from the task link in Todoist (**Copy link to task**).

`Create` only takes a task. The Todoist API can also comment on a **project** (`project_id`), but the node does not offer it: use the HTTP Request node for that.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` / `boolean` | The Todoist answer (below). |
| `error` | `Error` | `HTTP <status>: <message> \| Todoist response: {...}`. |

#### Create / Get / Update

```json
{
  "id": "6X7rM8997g3RQmvh",
  "itemId": "6X7rfFVPjhvv84XG",
  "taskId": "6X7rfFVPjhvv84XG",
  "projectId": null,
  "content": "Waiting for the client's answer",
  "postedAt": "2026-12-28T10:30:00.000000Z",
  "postedUid": "2671355",
  "fileAttachment": null,
  "uidsToNotify": null,
  "reactions": null,
  "isDeleted": false
}
```

#### Get Many

```json
{
  "results": [
    {
      "id": "6X7rM8997g3RQmvh",
      "itemId": "6X7rfFVPjhvv84XG",
      "taskId": "6X7rfFVPjhvv84XG",
      "projectId": null,
      "content": "Waiting for the client's answer",
      "postedAt": "2026-12-28T10:30:00.000000Z",
      "postedUid": "2671355",
      "fileAttachment": null,
      "uidsToNotify": null,
      "reactions": null,
      "isDeleted": false
    }
  ],
  "nextCursor": null
}
```

> **First page only:** `Get Many` returns one page of comments (`results`). If `nextCursor` is not `null`, there are more comments that the node does not fetch.

#### Delete

```json
true
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Comment on a Todoist task
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Todoist Comment Node:** Adds a comment to a task.
3. **Log Node:** Displays the result.

### Example Configurations

#### Add a comment

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Create",
  "taskId": "{{ input.taskId }}",
  "content": "Build **#128** deployed to staging."
}
```

#### List the comments of a project

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Get Many",
  "filters": "By Project",
  "filterProjectId": "6Jf8VQXxpwv56VQ7"
}
```

#### Edit a comment

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Update",
  "commentId": "6X7rM8997g3RQmvh",
  "content": "Answer received, closing."
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The API token gives full access to the Todoist account. Reset it in **Settings → Integrations → Developer** if it leaks.
- `Delete` cannot be undone.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `HTTP 401` / `HTTP 403`
- **Cause:** Wrong or reset token.
- **Solution:** Copy the token again from Todoist settings.

#### `HTTP 404`
- **Cause:** Unknown task, project or comment ID, or an old numeric ID.
- **Solution:** Use the v1 IDs returned by the Todoist nodes.

#### `taskId is required for Create` (or `content`, `commentId`, `filterTaskId`, `filterProjectId`)
- **Cause:** A required field is empty.
- **Solution:** Fill the field for the chosen operation.

#### `Get Many` misses comments
- **Cause:** Only the first page is returned.
- **Solution:** Check `nextCursor`; for long threads, use the HTTP Request node with `cursor`.

#### `Todoist Connection is not setup`
- **Cause:** The node was not set up before running (internal error).
- **Solution:** Run the workflow again.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
