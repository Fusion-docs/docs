---
node_id: "todoist-task-action"
title: "Todoist Task Action"
description: "Create, read, update, move, close, reopen and delete Todoist tasks, or add them with Quick Add."
category: "integrations"
subcategory: "project-management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - todoist
  - tasks
  - productivity
  - project-management
related_nodes:
  - todoist-project-action
  - todoist-section-action
  - todoist-label-action
  - todoist-reminder-action
  - todoist-quick-add-action
---

<!-- SECTION: header -->
# Todoist Task Action

> **Category:** Integrations | **Subcategory:** Project Management | **Type:** Action Node

Create and manage [Todoist](https://todoist.com) tasks: due dates, priorities, labels, moves, and Quick Add.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Todoist Task Action** node calls the Todoist API with your API token. One node covers the whole life of a task: create it, read it, change it, move it, close it, reopen it, or delete it.

### Key Features

- **9 operations:** `Create`, `Get`, `Get Many`, `Update`, `Move`, `Close`, `Reopen`, `Delete`, `Quick Add`
- **Due dates three ways:** natural language (`tomorrow 9am`), date, or date and time
- **Advanced fields:** priority, labels, assignee, duration, deadline, parent task, section
- **Filters and pages:** list tasks by project, section, parent, label or IDs, with a cursor

### Use Cases

- Create a task when a form is sent or an email arrives
- Close a task when a ticket is solved
- List the tasks of a project for a daily report

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | ✅ Yes | Todoist API token |

Get it in Todoist: **Settings** → **Integrations** → **Developer** → **API token**. Store it in Fusion's **Secrets** vault.

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `Create` | Creates a task | `content`, `projectId` (both required), `labelNames`, advanced fields |
| `Get` | Gets one task | `taskId` |
| `Get Many` | Lists tasks (one page) | `getManyProjectId`, `getManySectionId`, `getManyParentId`, `getManyLabel`, `getManyTaskIds`, `getManyCursor`, `getManyLimit` |
| `Update` | Changes a task | `taskId`, `contentOptional`, `labelNames`, advanced fields |
| `Move` | Moves a task | `taskId`, `moveTo`, then `targetProjectId`, `targetSectionId` or `targetParentId` |
| `Close` | Completes a task | `taskId` |
| `Reopen` | Reopens a completed task | `taskId` |
| `Delete` | Deletes a task | `taskId` |
| `Quick Add` | Adds a task from one line of Todoist syntax | `quickAddText`, `quickAddNote`, `quickAddReminder`, `quickAddAutoReminder` |

### Parameters

| Parameter | Type | Shown for | Description |
|-----------|------|-----------|-------------|
| `operation` | `enum` | All | Default `Create` |
| `taskId` | `string` | Get, Update, Move, Close, Reopen, Delete | Task ID |
| `content` | `string` | Create | Task title |
| `contentOptional` | `string` | Update | New task title |
| `projectId` | `string` | Create | Project of the new task. Required by the node. |
| `labelNames` | `string` | Create, Update | Label names, comma-separated, e.g. `urgent, client` |
| `additionalFields` | `enum` | Create, Update | `Show` to display the advanced fields. Default `Hide`. |

#### Advanced Fields (`additionalFields` = `Show`)

| Parameter | Type | Description |
|-----------|------|-------------|
| `description` | `string` | Task description |
| `dueString` | `string` | Due date in natural language, e.g. `every monday 9am` |
| `dueStringLocale` | `string` | Language of `dueString`, e.g. `fr` |
| `dueDateTime` | `datetime` | Due date and time |
| `dueDate` | `string` | Due date, `YYYY-MM-DD` or `MM/DD/YYYY` |
| `priority` | `number` | `1` (normal) to `4` (urgent) |
| `order` | `number` | Position in the list |
| `assigneeID` | `string` | User ID to assign (shared projects) |
| `duration` / `durationUnit` | `number` / `Minute`, `Day` | Task duration. Set both or none. |
| `deadlineDate` | `string` | Deadline, `YYYY-MM-DD` or `MM/DD/YYYY` |
| `parentID` | `string` | Parent task, to create a sub-task (Create only) |
| `sectionID` | `string` | Section of the new task (Create only) |

Only one due date is sent: `dueString` first, then `dueDateTime`, then `dueDate`.

#### Get Many

| Parameter | Type | Description |
|-----------|------|-------------|
| `getManyProjectId` | `string` | Tasks of a project |
| `getManySectionId` | `string` | Tasks of a section |
| `getManyParentId` | `string` | Sub-tasks of a task |
| `getManyLabel` | `string` | Tasks with a label name |
| `getManyTaskIds` | `string` | Task IDs, comma-separated |
| `getManyLimit` | `number` | Page size, 1 to 200 |
| `getManyCursor` | `string` | `nextCursor` of the previous page |

#### Quick Add

| Parameter | Type | Description |
|-----------|------|-------------|
| `quickAddText` | `string` | Todoist syntax, e.g. `Call Anna tomorrow 10am #Work @phone p1` |
| `quickAddNote` | `string` | Comment added to the task |
| `quickAddReminder` | `string` | Reminder in natural language |
| `quickAddAutoReminder` | `boolean` | Add the default reminder when the due date has a time. Default `false`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use upstream values in the parameters through expressions, e.g. `{{ input.title }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Todoist answer (see below) |
| `error` | `object` | Emitted when a required field is missing or Todoist refuses the request |

| Operation | `success` contains |
|-----------|--------------------|
| `Create`, `Get`, `Update`, `Move`, `Quick Add` | The task |
| `Get Many` | `{ "results": [tasks], "nextCursor": "…" or null }` |
| `Close`, `Reopen`, `Delete` | `true` |

### Output Example (`Create`)

```json
{
  "id": "6X7rM8997g3RQmvh",
  "content": "Prepare the monthly report",
  "description": "",
  "projectId": "6Jf8VQXxpwv56VQ7",
  "sectionId": null,
  "parentId": null,
  "labels": ["urgent"],
  "priority": 4,
  "due": {
    "date": "2026-12-28",
    "string": "tomorrow",
    "isRecurring": false
  },
  "url": "https://app.todoist.com/app/task/6X7rM8997g3RQmvh"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Create an Urgent Task for Tomorrow

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Create",
  "content": "Prepare the monthly report",
  "projectId": "6Jf8VQXxpwv56VQ7",
  "labelNames": "urgent",
  "additionalFields": "Show",
  "dueString": "tomorrow",
  "priority": 4
}
```

### Example 2: Close a Task

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Close",
  "taskId": "{{ input.id }}"
}
```

### Example 3: Quick Add

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Quick Add",
  "quickAddText": "Call Anna tomorrow 10am #Work p1"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Todoist task
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Todoist Task Action** creates the task `Prepare the monthly report`, urgent, due tomorrow.
3. **Log** shows the created task.

Set your token and a project ID (from [Todoist Project](/docs/todoist-project-action) → `Get Many`), then run the workflow.

### Common Patterns

- **Form → Task Create**: one task per request
- **Task Get Many → Loop → Task Close**: close a list of tasks
- **Task Create → Reminder Create**: add a reminder to the new task

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `content is required for Create` / `projectId is required for Create`

**Cause:** The node needs both fields to create a task.

**Solution:** Fill them. Get the project ID with [Todoist Project](/docs/todoist-project-action).

#### `taskId is required for …`

**Cause:** The operation works on an existing task and `taskId` is empty.

**Solution:** Fill `taskId`, for example from `Create` or `Get Many`.

#### `Update operation requires at least one field to update.`

**Cause:** No field to change was set.

**Solution:** Set `contentOptional`, `labelNames`, or an advanced field.

#### `Both Duration and Duration Unit are required when setting task duration.`

**Cause:** Only one of the two is set.

**Solution:** Set both, or none.

#### `HTTP 401: …`

**Cause:** Wrong or revoked token.

**Solution:** Copy the token again from Todoist.

#### `HTTP 400: … | Todoist response: …`

**Cause:** Todoist refused a value, e.g. a wrong ID or date format.

**Solution:** Read the Todoist response in the message.

#### `Get Many` misses tasks

**Cause:** Only one page is returned.

**Solution:** Run again with `getManyCursor` = `nextCursor`, until it is `null`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Todoist Project](/docs/todoist-project-action) - Manage projects
- [Todoist Section](/docs/todoist-section-action) - Manage sections
- [Todoist Label](/docs/todoist-label-action) - Manage labels
- [Todoist Reminder](/docs/todoist-reminder-action) - Manage reminders
- [Todoist Quick Add](/docs/todoist-quick-add-action) - Add tasks in natural language

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
