---
node_id: "fluentboards"
title: "FluentBoards"
description: "Manage FluentBoards boards, stages, tasks, assignees, comments and labels on your WordPress site."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - fluentboards
  - wordpress
  - project-management
  - kanban
  - tasks
related_nodes:
  - fluentboards-trigger
  - trello
  - asana
---

<!-- SECTION: overview -->
# FluentBoards

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **FluentBoards**, the project management and Kanban plugin for WordPress, from a workflow: create boards with their stages, create, update, move and complete tasks, assign people, comment, and label tasks. The node talks to your own WordPress site and works with the free plugin. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Requests to tasks:** Create a task in the right stage for each form submission, support ticket or email.
- **Status sync:** Move a task to Done, or mark it complete, when the work is finished in another tool.
- **Team routing:** Assign a task to the right people and label it by priority or type.
- **New projects:** Create a board with its stages when a deal is won.

### Operations

| Operation | FluentBoards endpoint | What it does |
|-----------|-----------------------|--------------|
| `listBoards` | `GET /projects` | Your boards, with paging. |
| `getBoard` | `GET /projects/{id}` | One board with its stages and labels. |
| `createBoard` | `POST /projects` | Creates a board, optionally with its stages. |
| `updateBoard` | `PUT /projects/{id}` | Changes the title or description of a board. |
| `deleteBoard` | `DELETE /projects/{id}` | Deletes a board. |
| `listBoardMembers` | `GET /projects/{id}/users` | The members of a board. |
| `addBoardMember` | `POST /projects/{id}/add-members` | Adds a WordPress user to a board. |
| `createStage` | `POST /projects/{id}/stage-create` | Adds a stage (column) to a board. |
| `listTasks` | `GET /projects/{id}/tasks` | The tasks of a board, with filters. |
| `getTask` | `GET /projects/{id}/tasks/{taskId}` | One task. |
| `createTask` | `POST /projects/{id}/tasks` | Creates a task in a stage, with assignees, labels and dates. |
| `updateTask` | `PUT /projects/{id}/tasks/{taskId}` | Changes the title, description, priority, dates, stage or status of a task. |
| `moveTask` | `PUT /projects/{id}/tasks/{taskId}/move-task` | Moves a task to another stage, or to another board. |
| `assignUsers`, `unassignUsers` | `PUT /projects/{id}/tasks/{taskId}` | Adds or removes assignees. |
| `deleteTask` | `DELETE /projects/{id}/tasks/{taskId}` | Deletes a task. |
| `addComment` | `POST /projects/{id}/tasks/{taskId}/comments` | Comments on a task, or replies to a comment. |
| `listComments` | `GET /projects/{id}/tasks/{taskId}/comments` | The comments of a task, 10 per page. |
| `listLabels` | `GET /projects/{id}/labels` | The labels of a board. |
| `createLabel` | `POST /projects/{id}/labels` | Creates a label. |
| `addLabelToTask` | `POST /projects/{id}/labels/task` | Puts a label on a task. |
| `removeLabelFromTask` | `DELETE /projects/{id}/tasks/{taskId}/labels/{labelId}` | Removes a label from a task. |
| `apiRequest` | any | Any other call under `/wp-json/fluent-boards/v2`. |

Endpoints are under `<your site>/wp-json/fluent-boards/v2`. In FluentBoards' API, boards are called "projects".

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `siteUrl` | `string` | Yes | Address of the WordPress site, e.g. `https://example.com` (a site in a folder, like `https://example.com/blog`, works too). |
| `username` | `string` | Yes | WordPress username of the account the node acts as. It needs access to the boards it works on. |
| `applicationPassword` | `string` | Yes | An Application Password of that user, not the login password. |

To get an Application Password: in WordPress, open **Users → Profile → Application Passwords**, give it a name and click **Add New Application Password**. WordPress offers them over HTTPS, or on a local site (`WP_ENVIRONMENT_TYPE` set to `local`). Pretty permalinks must be on (**Settings → Permalinks**).

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `createTask` | One of the operations above. |
| `boardId` | `string` | all but listBoards, createBoard | | ID of the board, from `listBoards` or the board URL (`#/boards/1`). |
| `taskId` | `string` | task operations, comments, labels on tasks | | ID of the task, from `listTasks`, `createTask` or the **FluentBoards Trigger**. |
| `title` | `string` | createBoard, updateBoard, createStage, createTask, updateTask | | Title. Required to create; empty on update keeps the current one. |
| `description` | `string` | createBoard, updateBoard, createTask, updateTask | | Description (Markdown works). Empty on update keeps the current one. |
| `stages` | `string` | createBoard | | Stages of the new board, separated by commas, e.g. `To Do, Doing, Done`. Empty: FluentBoards' default stages. |
| `stageId` | `string` | createTask, updateTask, moveTask, listTasks | | ID of a stage, from `getBoard`. Required to create or move a task; on update, moves the task; on lists, only tasks in this stage. |
| `targetBoardId` | `string` | moveTask | | To move the task to another board: that board's ID (`stageId` is then a stage of that board). |
| `priority` | `enum` | createTask, updateTask, listTasks | `none` | `low`, `medium`, `high` or `urgent`. `none`: no priority on create, unchanged on update, any on lists. |
| `status` | `enum` | updateTask | `unchanged` | `closed` marks the task complete; `open` reopens it. |
| `taskStatus` | `enum` | listTasks | `any` | Only `open` (not completed) or `closed` (completed) tasks. |
| `dueAt`, `startAt` | `string` | createTask, updateTask | | Dates as `2026-12-31` or `2026-12-31 17:00`, in the site's time zone. On update, `none` removes the date. |
| `userIds` | `string` | createTask, assignUsers, unassignUsers | | WordPress user IDs, separated by commas. They must be members of the board. |
| `labelIds` | `string` | createTask | | Label IDs from `listLabels`, separated by commas. |
| `memberId` | `string` | addBoardMember | | WordPress user ID of the person to add. |
| `viewerOnly` | `boolean` | addBoardMember | `false` | On: the member can see the board but not change it. |
| `comment` | `string` | addComment | | Text of the comment. |
| `parentCommentId` | `string` | addComment | | ID of a comment to reply to. |
| `labelId` | `string` | addLabelToTask, removeLabelFromTask | | ID of a label of the board. |
| `labelName` | `string` | createLabel | | Name of the label. Empty makes a color-only label. |
| `labelColor` | `string` | createLabel | `#4bce97` | Background color, as `#rrggbb`. The text color is chosen to stay readable. |
| `search` | `string` | listBoards, listTasks | | Only boards or tasks whose title contains this text. |
| `includeArchived` | `boolean` | listBoards, listTasks | `false` | `listBoards`: list archived boards instead. `listTasks`: include archived tasks. |
| `orderBy` | `enum` | listBoards | `created_at` | `created_at`, `updated_at`, `title` or `id`, newest or last first. |
| `page` | `number` | listBoards, listComments | `1` | Page of results. |
| `perPage` | `number` | listBoards | `20` | Boards per page, from 1 to 100. |
| `method` | `enum` | apiRequest | `GET` | `GET`, `POST`, `PUT` or `DELETE`. |
| `path` | `string` | apiRequest | | Path under `/wp-json/fluent-boards/v2`, e.g. `/projects/1/activities`. |
| `query` | `object` | apiRequest | | Query parameters; a list is sent as `key[]=a&key[]=b`. |
| `body` | `object` | apiRequest | | JSON body for `POST` and `PUT`. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for the site, from 1000 to 300000 ms. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.subject }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result described below. |
| `error` | `object` | The error, as `{ name, message, status }` (`status` is the HTTP status from the site, when there is one). |

### Output Examples

#### createTask

```json
{
  "task": {
    "id": 42,
    "title": "Call back Acme",
    "board_id": 3,
    "stage_id": 7,
    "status": "open",
    "priority": "high",
    "due_at": "2026-12-31 17:00:00",
    "assignees": [{ "ID": 2, "display_name": "Jane" }]
  },
  "message": "Task has been created"
}
```

#### getBoard

```json
{
  "board": { "id": 3, "title": "Support" },
  "stages": [{ "id": 7, "title": "To Do" }, { "id": 8, "title": "Done" }],
  "labels": [{ "id": 4, "title": "Bug", "bg_color": "#f87168" }]
}
```

#### Other operations

- `listBoards`: `{ "boards", "count", "page", "lastPage", "total", "hasMore" }`.
- `listTasks`: `{ "tasks", "count" }`; `listComments`: `{ "comments", "count", "page", "lastPage", "total" }`; `listLabels`: `{ "labels", "count" }`.
- `listBoardMembers`: `{ "users", "count", "globalAdmins" }`.
- `updateTask`: `{ "task", "updated": [the changed properties] }`.
- `assignUsers`, `unassignUsers`: `{ "task", "changed", "unchanged" }`: users who were already assigned (or not) are left as they are.
- `createStage`: `{ "stage", "updatedStages", "message" }`.
- `deleteBoard`, `deleteTask`: `{ "boardId" or "taskId", "deleted": true }`; `removeLabelFromTask`: `{ "taskId", "labelId", "removed": true }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a FluentBoards task
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **FluentBoards:** Creates the task.
3. **Log Node:** Displays the new task.

### Example Configurations

#### Task from a support request

```json
{
  "siteUrl": "https://example.com",
  "username": "automation",
  "applicationPassword": "{{ secrets.WP_APP_PASSWORD }}",
  "operation": "createTask",
  "boardId": "3",
  "stageId": "7",
  "title": "{{ input.subject }}",
  "description": "{{ input.message }}",
  "priority": "high",
  "dueAt": "2026-12-31 17:00",
  "userIds": "2"
}
```

#### Mark a task complete

```json
{
  "siteUrl": "https://example.com",
  "username": "automation",
  "applicationPassword": "{{ secrets.WP_APP_PASSWORD }}",
  "operation": "updateTask",
  "boardId": "3",
  "taskId": "{{ input.taskId }}",
  "status": "closed"
}
```

#### New board with its stages

```json
{
  "siteUrl": "https://example.com",
  "username": "automation",
  "applicationPassword": "{{ secrets.WP_APP_PASSWORD }}",
  "operation": "createBoard",
  "title": "Project {{ input.client }}",
  "stages": "Backlog, In Progress, Review, Done"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the Application Password in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows. Prefer a dedicated WordPress user that is a member of the boards the workflow needs only.

- The node only calls your site, under `/wp-json/fluent-boards/v2`, and never follows a redirect, so the password cannot be sent to another host.
- IDs and the `apiRequest` path are checked before the request is built.
- The password is never logged and is replaced by `[REDACTED]` if it shows up in an error.
- Use HTTPS for any site reachable from the internet: Application Passwords travel with every request.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `FluentBoards error [401 ...]: ... Check the username and Application Password ...`
- **Cause:** The username or Application Password is wrong, or the site is not in HTTPS (and not a local site).
- **Solution:** Create a new Application Password for this user, and use HTTPS.

#### `FluentBoards error [403 ...]: ...`
- **Cause:** The WordPress user is not a member of the board, or lacks the FluentBoards permission.
- **Solution:** Add the user to the board (or make them a manager), or use a FluentBoards admin.

#### `FluentBoards error [404 rest_no_route]: ...`
- **Cause:** The FluentBoards plugin is not active, `siteUrl` is wrong, or pretty permalinks are off.
- **Solution:** Activate the plugin, check the address, and choose any permalink setting other than **Plain**.

#### `FluentBoards error [404]: ...`
- **Cause:** The board, task, stage or label ID is wrong.
- **Solution:** Get the IDs again with `listBoards`, `getBoard` or `listTasks`.

#### `FluentBoards error: stageId is required to create a task ...`
- **Cause:** Tasks are always created in a stage.
- **Solution:** Get the stage IDs with `getBoard` and set `stageId`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
