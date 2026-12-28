---
node_id: "todoist-reminder-action"
title: "Todoist Reminder"
description: "Create, list, update and delete Todoist task reminders, at a fixed time or relative to the due date."
category: "integrations"
subcategory: "project-management"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - todoist
  - reminders
  - productivity
  - project-management
related_nodes:
  - todoist-task-action
  - todoist-quick-add-action
---

<!-- SECTION: header -->
# Todoist Reminder

> **Category:** Integrations | **Subcategory:** Project Management | **Type:** Action Node

Create and manage [Todoist](https://todoist.com) task reminders.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Todoist Reminder** node adds reminders to tasks. A reminder is **absolute** (at a date and time) or **relative** (a number of minutes before the task's due time).

> Reminders need a paid Todoist plan (Pro or Business).

### Key Features

- **4 operations:** `Create`, `Get Many`, `Update`, `Delete`
- **Absolute dates four ways:** natural language, full day, date and time, date and time in a fixed timezone
- **Delivery:** push or email, urgent flag, user to notify

### Use Cases

- Remind 30 minutes before each meeting task
- Add an email reminder to tasks created from a form

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | ✅ Yes | Todoist API token |

Get it in Todoist: **Settings** → **Integrations** → **Developer** → **API token**. Store it in Fusion's **Secrets** vault.

### Parameters

| Parameter | Type | Shown for | Description |
|-----------|------|-----------|-------------|
| `operation` | `enum` | All | `Create` (default), `Delete`, `Get Many`, `Update` |
| `taskId` | `string` | Create | Task of the reminder (required) |
| `reminderId` | `string` | Update, Delete | Reminder ID |
| `reminderType` | `enum` | Create, Update | `Absolute` (default) or `Relative` |
| `minuteOffset` | `number` | Relative | Minutes before the due time. The task needs a due date **with a time**. |
| `dueDateType` | `enum` | Absolute | How the date is given (see below). Default `Natural Language`. |
| `deliveryService` | `enum` | Create, Update | `Push` or `Email` |
| `notifyUserId` | `string` | Create, Update | User to notify (shared projects) |
| `isUrgent` | `boolean` | Create, Update | Urgent reminder |
| `getManyTaskId` | `string` | Get Many | Reminders of one task |
| `getManyLimit` | `number` | Get Many | Page size, 1 to 200 |
| `getManyCursor` | `string` | Get Many | `nextCursor` of the previous page |

#### Absolute Dates (`dueDateType`)

| `dueDateType` | Fields | Example |
|---------------|--------|---------|
| `Natural Language` | `naturalLanguageRepresentation`, `dueLang` | `tomorrow 9am`, lang `en` |
| `Full-Day Date` | `fullDayDate` | `2026-12-31` or `12/31/2026` |
| `Floating Date With Time` | `floatingDateWithTime` | `2026-12-31T09:00` (user's local time) |
| `Fixed Timezone Date With Time` | `floatingDateWithTime`, `timezone` | `2026-12-31T09:00`, `Europe/Paris` |

`Update` needs at least one value to change. It always sends `reminderType`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use upstream values in the parameters through expressions, e.g. `{{ input.id }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Todoist answer (see below) |
| `error` | `object` | Emitted when a required field is missing or Todoist refuses the request |

| Operation | `success` contains |
|-----------|--------------------|
| `Create`, `Update` | The reminder |
| `Get Many` | `{ "results": [reminders], "nextCursor": "…" or null }` |
| `Delete` | `true` |

### Output Example (`Create`, relative)

```json
{
  "id": "6Jf8VQXxpwv56VR1",
  "itemId": "6X7rM8997g3RQmvh",
  "type": "relative",
  "minuteOffset": 30,
  "isDeleted": false
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: 30 Minutes Before

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Create",
  "taskId": "6X7rM8997g3RQmvh",
  "reminderType": "Relative",
  "minuteOffset": 30
}
```

### Example 2: Tomorrow 9am by Email

```json
{
  "token": "{{ secrets.TODOIST_TOKEN }}",
  "operation": "Create",
  "taskId": "6X7rM8997g3RQmvh",
  "reminderType": "Absolute",
  "dueDateType": "Natural Language",
  "naturalLanguageRepresentation": "tomorrow 9am",
  "deliveryService": "Email"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add a Todoist reminder
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Todoist Reminder** adds a reminder `tomorrow 9am` to the task.
3. **Log** shows the reminder.

Set your token and a task ID, then run the workflow.

### Common Patterns

- **Task Create → Reminder Create**: create a task with its reminder
- **Reminder Get Many → Loop → Reminder Delete**: remove the reminders of a task

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `taskId is required for Create` / `reminderId is required for …`

**Cause:** The field needed by the operation is empty.

**Solution:** Fill it.

#### `Minute Offset is required for relative reminders.`

**Cause:** `reminderType` is `Relative` and `minuteOffset` is empty.

**Solution:** Set the minutes.

#### `Natural Language value is required …` / `Date is required …` / `Date Time and Timezone are required …`

**Cause:** The field of the chosen `dueDateType` is empty.

**Solution:** Fill the field shown for that type.

#### `Update operation requires at least one field to update.`

**Cause:** Nothing to change was set.

**Solution:** Set a date, offset, delivery, user or urgent flag.

#### `HTTP 403: …`

**Cause:** Your Todoist plan has no reminders.

**Solution:** Use a Pro or Business account.

#### `HTTP 400` on a relative reminder

**Cause:** The task has no due date with a time.

**Solution:** Give the task a due time first.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Todoist Task Action](/docs/todoist-task-action) - Manage tasks and their due dates
- [Todoist Quick Add](/docs/todoist-quick-add-action) - Add a task with a reminder in one line

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
