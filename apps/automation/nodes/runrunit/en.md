---
node_id: "runrunit"
title: "Runrun.it"
description: "Manage the tasks, comments, checklists, projects, clients, boards, teams and hours of Runrun.it."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - runrunit
  - tasks
  - projects
  - time-tracking
  - productivity
related_nodes:
  - asana
  - clickup
  - trello
---

<!-- SECTION: overview -->
# Runrun.it

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage the work of a team in **Runrun.it** from your workflows: create and move tasks, comment them, follow their checklists, log the hours, and organize the projects, clients, boards and teams. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Requests:** Create a task from a form, an email or a support ticket.
- **Follow-up:** Move a task to the next stage when a file is approved, then comment it.
- **Hours:** Log the time worked in another tool, and send a weekly report.
- **New customer:** Create the client, its project and the first tasks in one workflow.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `task` | `getAll` (default), `get`, `create`, `update`, `delete`, `assign`, `move`, `moveToNextStage`, `play`, `pause`, `deliver`, `reopen`, `markUrgent`, `unmarkUrgent`, `clone`, `getDescription`, `getSubtasks`, `getDocuments` |
| `comment` | `getAll`, `create`, `update`, `delete` |
| `checklist` | `get`, `create`, `update`, `delete`, `addItem`, `updateItem`, `deleteItem` |
| `timeEntry` | `getAll`, `create`, `update`, `delete` |
| `project` | `getAll`, `get`, `create`, `update`, `close`, `reopen` |
| `client` | `getAll`, `get`, `create`, `update` |
| `board` | `getAll`, `getStages`, `createStage`, `updateStage`, `deleteStage` |
| `taskType` | `getAll`, `create` |
| `team` | `getAll`, `get`, `create`, `update`, `delete`, `addMember`, `removeMember` |
| `user` | `getMe`, `getAll`, `get` |
| `report` | `timeWorked` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `appKey` | `string` | Yes | Key of the account. In Runrun.it: **Integrations and Apps → API and Webhooks → Open**. |
| `userToken` | `string` | Yes | Token of the user, on the same page. The node acts in the name of this user, with the same rights. |

> Some operations need an option of the Runrun.it account: **clients and projects** (`client`, `project`), **time tracking** (`play`, `pause`, `timeEntry`) and **Scrum score** (`points`). An administrator turns them on in the account settings.

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `task`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `taskOperation`, `projectOperation`. |

### Task

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `taskId` | all except getAll and create | Yes | Task, from `getAll`. |
| `title`, `typeId` | create, update | To create | Title, and task type (from taskType → `getAll`). |
| `projectId` | getAll, create, update | If the account uses projects | Project, from project → `getAll`. |
| `description` | create, update | No | Text or HTML. Read it with `getDescription`. |
| `assigneeIds`, `teamId` | create, assign | To assign | Users separated by commas, e.g. `john-smith, anna-lee`, and their team. |
| `boardId` | getAll, create | No | Board, from board → `getAll`. A new task goes to the default board when empty. |
| `stageId`, `position` | move | `stageId` | Column of the board (from board → `getStages`), and place in it. |
| `desiredStartDate`, `desiredDate` | create, update | No | Start and due dates, e.g. `2027-02-10T18:00:00Z`. `none` removes them in an update. |
| `tags` | getAll, create, update | No | Separated by commas, with a color if needed: `urgent, web:#0088FF`. An update replaces them all; `none` removes them. |
| `points` | create, update | No | Effort, in points. |
| `parentTaskId` | create | No | Creates the task as a subtask of this one. |
| `customFieldsJson` | create, update | No | e.g. `{"custom_1":"Text","custom_2":12}`. |
| `taskStatus` | getAll | No | `open` (default), `closed` or `all`. |
| `search`, `assignedTo`, `clientId`, `typeId` | getAll | No | Part of the title, user, client and type. |

> Deleting a task can also delete its subtasks. `clone` makes the copy in the background: find it with `getAll` a moment later.

### Comment, Checklist and Hours

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `taskId` or `projectId` | comment create | One of them | What to comment. |
| `text`, `commentId` | comment create, update, delete | Yes | Text, and comment to change (from `getAll`). |
| `taskId`, `title` | checklist get, create, update, delete | Yes | A task has one checklist. |
| `checklistId`, `itemId` | checklist addItem, updateItem, deleteItem | Yes | IDs given by checklist → `get` and `addItem`. |
| `description`, `checked`, `position` | checklist addItem, updateItem | `description` for a new item | Text, `yes` or `no`, and place in the list. |
| `minutes`, `workDate` | timeEntry create, update | `minutes` for a new entry | Time worked, e.g. `90`, and day (today when empty). |
| `timeEntryId` | timeEntry update, delete | Yes | Entry, from `getAll`. |
| `taskId`, `userId`, `from`, `to` | timeEntry getAll | No | Filters. Without task or user: your own hours. Without dates: the last month. |

> comment → `getAll` also gives the messages written by Runrun.it, with `is_system_message` set to `true`.

### Project, Client, Board and Team

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `projectId` | project get, update, close, reopen | Yes | Project, from `getAll`. |
| `name`, `clientId` | project create, update | To create | Name, and client of the project. |
| `startDate`, `desiredDate` | project create, update | No | e.g. `2027-02-01`. |
| `clientId` | client get, update | Yes | Client, from `getAll`. |
| `name`, `visible`, `budgetHours`, `budgetCost` | client create, update | `name` to create | `visible: no` hides the client. Hours and cost planned each month. |
| `boardId`, `stageId` | board stages | Yes | Board, and column to change. |
| `name`, `description`, `position` | board createStage, updateStage | `name` to create | Name, text and place of the column. |
| `teamId`, `userId` | team | Yes | Team, and member to add or remove. |
| `name`, `leaderId` | team create, update | To create | Name, and user who leads the team. |

### Report and Lists

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `period` | report | No | `last_seven_days` (default), `current_week`, `current_month`... or `custom_range` with `from` and `to`. |
| `groupBy` | report | No | `project_id` when empty. Also `date`, `client_id`, `task_id`, `team_id`, `type_id`, `user_id`. |
| `projectId`, `clientId`, `userId` | report | No | Filters. |
| `search` | task, project, client, user | No | Part of the name or title. |
| `limit` | lists | No | Empty: 100. `0`: all the results. |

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
| `success` | `object` | `{ success, resource, operation, count?, data }`. `count` is given for the lists. The times of Runrun.it are in seconds. |
| `error` | `Error` | Missing field, or the Runrun.it error, e.g. `Runrun.it error (422): ...`. |

#### task → create (shortened)

```json
{
  "success": true,
  "resource": "task",
  "operation": "create",
  "data": {
    "id": 12,
    "title": "Update the home page",
    "user_id": "john-smith",
    "type_id": 1001,
    "board_id": 2001,
    "board_stage_id": 3001,
    "desired_date": "2027-02-10"
  }
}
```

#### timeEntry → create (shortened)

```json
{
  "success": true,
  "resource": "timeEntry",
  "operation": "create",
  "data": {
    "id": 4001,
    "task_id": 12,
    "seconds": 5400,
    "date_to_apply": "2027-02-01"
  }
}
```

#### report → timeWorked

```json
{
  "success": true,
  "resource": "report",
  "operation": "timeWorked",
  "data": {
    "meta": {
      "period_start": "2027-01-01",
      "period_end": "2027-01-31",
      "unit": "day"
    },
    "result": [
      {
        "project_id": 5001,
        "project_name": "Website",
        "automatic_time": 0,
        "manual_time": 5400,
        "time": 5400
      }
    ],
    "others": []
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Runrun.it tasks
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Runrun.it Node:** Lists the open tasks of the account.
3. **Log Node:** Displays the result.

### Example Configurations

#### Create a task

```json
{
  "appKey": "{{ secrets.RUNRUNIT_APP_KEY }}",
  "userToken": "{{ secrets.RUNRUNIT_USER_TOKEN }}",
  "resource": "task",
  "taskOperation": "create",
  "title": "Update the home page",
  "typeId": "1001",
  "projectId": "5001",
  "assigneeIds": "john-smith",
  "desiredDate": "2027-02-10T18:00:00Z",
  "tags": "web:#0088FF",
  "description": "See the attached brief."
}
```

#### Move a task to another column

```json
{
  "appKey": "{{ secrets.RUNRUNIT_APP_KEY }}",
  "userToken": "{{ secrets.RUNRUNIT_USER_TOKEN }}",
  "resource": "task",
  "taskOperation": "move",
  "taskId": "12",
  "stageId": "3002",
  "position": 1
}
```

#### Log 90 minutes

```json
{
  "appKey": "{{ secrets.RUNRUNIT_APP_KEY }}",
  "userToken": "{{ secrets.RUNRUNIT_USER_TOKEN }}",
  "resource": "timeEntry",
  "timeEntryOperation": "create",
  "taskId": "12",
  "minutes": 90,
  "workDate": "2027-02-01"
}
```

#### Hours of the month by person

```json
{
  "appKey": "{{ secrets.RUNRUNIT_APP_KEY }}",
  "userToken": "{{ secrets.RUNRUNIT_USER_TOKEN }}",
  "resource": "report",
  "reportOperation": "timeWorked",
  "period": "current_month",
  "groupBy": "user_id"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the App Key and the User Token in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- The App Key gives access to the whole account, and the token has the rights of its user. Prefer a user made for the automations.
- `delete` cannot be undone. To keep the history of a task, use `deliver`.
- The API accepts **100 requests a minute**. The node waits and tries again once when the limit is reached.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `... option is disabled in your account settings`
- **Cause:** Clients and projects, time tracking or the Scrum score is turned off in the account.
- **Solution:** Ask an administrator to turn it on in the account settings.

#### `Runrun.it error (401)`
- **Cause:** Wrong App Key or User Token.
- **Solution:** Copy both again from **API and Webhooks**, and check that they are not swapped.

#### `Runrun.it error (403)`
- **Cause:** The user does not have the right, or the plan does not include the API.
- **Solution:** Use the token of a user with more rights, or check the plan.

#### `Runrun.it error (404)`
- **Cause:** The ID does not exist, or the item has been deleted, maybe with its parent task.
- **Solution:** Find the ID again with `getAll`. Use `taskStatus: all` for the delivered tasks.

#### `The task ... is saved, but not its description`
- **Cause:** Runrun.it accepted the task, then refused the text.
- **Solution:** Do not create the task again: use task → `update` with the ID of the message.

#### `Assignee's part of this task is already paused`
- **Cause:** The timer of the task is not running.
- **Solution:** Use `play` before `pause`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
