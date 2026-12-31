---
node_id: "fluentboards-trigger"
title: "FluentBoards Trigger"
description: "Start a workflow when a FluentBoards task is added, updated, moved or completed, or when a board is created."
category: "triggers"
subcategory: "FluentBoards"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - fluentboards
  - wordpress
  - tasks
  - trigger
  - polling
related_nodes:
  - fluentboards
---

<!-- SECTION: overview -->
# FluentBoards Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **when a FluentBoards task is added, updated, moved to another stage or completed**, or when a board is created. The free FluentBoards plugin sends no webhooks (they are a Pro feature), so the node checks your site on a timer: nothing has to be set up in WordPress.

### Use Cases

- **Done notifications:** When a task is completed, tell the client or the team chat.
- **Stage automation:** When a task moves to Review, assign a reviewer or open a pull request checklist.
- **New work:** When a task is added to a board, copy it to your time tracker.
- **Board setup:** When a board is created, add the default members and labels.

### How it works

1. **Workflow starts:** The node reads the board's tasks (or the newest boards). What exists already is remembered and never starts the workflow.
2. **Every few minutes:** The node reads them again and compares each task with the previous check: new, changed, in another stage, or newly completed.
3. **The workflow runs** once per change, oldest change first.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `siteUrl` | `string` | Yes | Address of the WordPress site, e.g. `https://example.com`. |
| `username` | `string` | Yes | WordPress username the trigger reads with. It needs access to the board. |
| `applicationPassword` | `string` | Yes | An Application Password of that user, from **Users → Profile → Application Passwords**. |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `event` | `enum` | Yes | `newTask` | What starts the workflow (see below). |
| `boardId` | `string` | For task events | | ID of the board to watch, from the board URL (`#/boards/1`) or the **FluentBoards** node's `listBoards`. |
| `stageId` | `string` | No | | For `newTask` and `taskMoved`: only tasks added to, or moved into, this stage. |
| `intervalMinutes` | `number` | No | `5` | How often to check, from 1 to 1440 minutes. |

| Event | When |
|-------|------|
| `newTask` | A task is added to the board. |
| `taskUpdated` | Any change to a task of the board. |
| `taskMoved` | A task changes stage. |
| `taskCompleted` | A task is marked complete. |
| `newBoard` | A board is created. |

Sub-tasks are not included.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per change (see below). |
| `error` | `object` | A check that failed while the workflow was running, as `{ name, message, status }`. Only the first failure of an outage is sent; the next successful check ends it. |

Problems when the workflow starts (wrong password, unknown board) are shown as a start error of the workflow.

### Event fields: tasks

| Field | Description |
|-------|-------------|
| `event` | The event, e.g. `taskMoved`. |
| `taskId`, `boardId` | IDs of the task and its board, to use with the **FluentBoards** node. |
| `title`, `status`, `priority` | The task's title, status (`open` or `closed`) and priority. |
| `stageId`, `stageName` | The task's current stage. |
| `previousStageId` | For `taskMoved`: the stage it came from. |
| `dueAt`, `createdAt`, `updatedAt` | The task's dates. |
| `task` | The whole task as FluentBoards returns it. |

### Event fields: boards

| Field | Description |
|-------|-------------|
| `boardId`, `title`, `createdAt` | The new board's ID, title and creation date. |
| `board` | The whole board as FluentBoards returns it. |

### Output Example

```json
{
  "event": "taskMoved",
  "taskId": 42,
  "boardId": 3,
  "title": "Call back Acme",
  "status": "open",
  "priority": "high",
  "stageId": 8,
  "stageName": "Review",
  "previousStageId": 7,
  "dueAt": "2026-12-31 17:00:00",
  "createdAt": "2026-12-30 09:12:00",
  "updatedAt": "2026-12-31 10:05:41"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a FluentBoards task is completed
```

### How it flows

1. **FluentBoards Trigger:** Starts the workflow when a task of the board is completed.
2. **Log Node:** Displays the event.

### Example Configurations

#### Completed tasks of a board

```json
{
  "siteUrl": "https://example.com",
  "username": "automation",
  "applicationPassword": "{{ secrets.WP_APP_PASSWORD }}",
  "event": "taskCompleted",
  "boardId": "3"
}
```

#### Tasks moved into a stage

```json
{
  "siteUrl": "https://example.com",
  "username": "automation",
  "applicationPassword": "{{ secrets.WP_APP_PASSWORD }}",
  "event": "taskMoved",
  "boardId": "3",
  "stageId": "8",
  "intervalMinutes": 2
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the Application Password in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only reads: it never changes anything on the site.
- It only calls your site, and never follows a redirect, so the password cannot be sent to another host.
- The password is never logged and is replaced by `[REDACTED]` if it shows up in an error.
- When the site limits requests, the node waits for the time the site gives (or a minute) before checking again.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `FluentBoards Trigger: boardId is required for task events ...`
- **Cause:** Task events watch one board.
- **Solution:** Set `boardId`, from the board URL or `listBoards`.

#### `FluentBoards error [401 ...]` when the workflow starts
- **Cause:** The username or Application Password is wrong, or the site is not in HTTPS (and not a local site).
- **Solution:** Create a new Application Password and use HTTPS.

#### `FluentBoards error [404]: ...` when the workflow starts
- **Cause:** The board ID is wrong, or the user cannot see the board.
- **Solution:** Check the ID and add the user to the board.

#### A change did not start the workflow
- **Cause:** It happened before the workflow started, on a sub-task, or between two checks and was undone in between.
- **Solution:** Only changes seen between two checks run the workflow; lower `intervalMinutes` to catch quick changes.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
