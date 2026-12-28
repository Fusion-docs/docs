---
node_id: "todoist-quick-add-action"
title: "Todoist Quick Add"
description: "Add Todoist tasks from one line of natural language, like the Todoist Quick Add box."
category: "integrations"
subcategory: "project-management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - todoist
  - tasks
  - quick-add
  - productivity
related_nodes:
  - todoist-task-action
  - todoist-reminder-action
---

<!-- SECTION: header -->
# Todoist Quick Add

> **Category:** Integrations | **Subcategory:** Project Management | **Type:** Action Node

Add [Todoist](https://todoist.com) tasks from one line of text, with the Quick Add syntax: date, project, labels and priority in the text itself.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Todoist Quick Add** node sends a line such as `Call Anna tomorrow 10am #Work @phone p1` to Todoist, which reads the date, the project, the labels and the priority from it.

> **Important:** this node has the same 9 operations as [Todoist Task Action](/docs/todoist-task-action), and its **default operation is `Create`**, not `Quick Add`. Set `operation` to `Quick Add` to use it as its name says.

### Key Features

- **Natural language:** `tomorrow 10am`, `every friday`, `#Project`, `@label`, `p1`–`p4`
- **Note and reminder** in the same call
- **Other operations:** `Create`, `Get`, `Get Many`, `Update`, `Move`, `Close`, `Reopen`, `Delete` (as in Todoist Task Action)

### Use Cases

- Turn a chat message into a task
- Add tasks written by people or by an AI model, without parsing dates yourself

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | ✅ Yes | Todoist API token |

Get it in Todoist: **Settings** → **Integrations** → **Developer** → **API token**. Store it in Fusion's **Secrets** vault.

### Parameters (`operation` = `Quick Add`)

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operation` | `enum` | ✅ Yes | Set to `Quick Add` (default is `Create`) |
| `quickAddText` | `string` | ✅ Yes | Task in Todoist syntax |
| `quickAddNote` | `string` | ❌ No | Comment added to the task |
| `quickAddReminder` | `string` | ❌ No | Reminder in natural language, e.g. `tomorrow 9am` (paid plans) |
| `quickAddAutoReminder` | `boolean` | ❌ No | Add the default reminder when the due date has a time. Default `false`. |

#### Quick Add Syntax

| In the text | Meaning |
|-------------|---------|
| `tomorrow 10am`, `next monday`, `every day` | Due date |
| `#Work` | Project |
| `/Meetings` | Section |
| `@phone` | Label |
| `p1` … `p4` | Priority (`p1` = urgent) |

For the other operations and their fields, see [Todoist Task Action](/docs/todoist-task-action): the fields are the same.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use upstream values in the parameters through expressions, e.g. `{{ input.message }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | For `Quick Add`: the created task |
| `error` | `object` | Emitted when Todoist refuses the request |

### Output Example

```json
{
  "id": "6X7rM8997g3RQmvj",
  "content": "Call Anna",
  "projectId": "6Jf8VQXxpwv56VQ7",
  "labels": ["phone"],
  "priority": 4,
  "due": {
    "date": "2026-12-28T10:00:00",
    "string": "tomorrow 10am",
    "isRecurring": false
  },
  "url": "https://app.todoist.com/app/task/6X7rM8997g3RQmvj"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Task from a Chat Message

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Quick Add",
  "quickAddText": "{{ input.message }}",
  "quickAddNote": "Added from the support chat"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add a Todoist task with Quick Add
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Todoist Quick Add** adds `Call Anna tomorrow 10am #Inbox @phone p1`.
3. **Log** shows the created task.

Set your token, then run the workflow.

### Common Patterns

- **Chat Trigger → Quick Add**: a task from each message
- **AI model → Quick Add**: let a model write the task line

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A task is created with an empty title, or Todoist answers `400`

**Cause:** `operation` is still `Create` (the default), so `quickAddText` is ignored.

**Solution:** Set `operation` to `Quick Add`.

#### The project or label is in the title

**Cause:** The project or label does not exist, so Todoist keeps the text.

**Solution:** Create it first, or check the spelling (`#Work`, `@phone`).

#### `HTTP 401` / error without details

**Cause:** Wrong token. This node does not add the Todoist response to its errors, and does not check required fields before calling Todoist.

**Solution:** Check the token and the fields; for detailed errors use [Todoist Task Action](/docs/todoist-task-action).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Todoist Task Action](/docs/todoist-task-action) - All task operations, with field checks
- [Todoist Reminder](/docs/todoist-reminder-action) - Manage reminders

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
