---
node_id: "clickup-trigger"
title: "ClickUp Trigger"
description: "Starts a workflow when tasks are created or updated in a ClickUp list."
category: "triggers"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - trigger
  - integration
related_nodes:
  - clickup
---

<!-- SECTION: overview -->
# ClickUp Trigger

> **Category:** Triggers | **Type:** Trigger Node

Watch one ClickUp list for newly created tasks, updated tasks, or both. The trigger checks the list at a regular interval and starts the workflow when it detects a matching change.
<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Description |
|---|---|
| API Token | A ClickUp personal API token belonging to an account with access to the list. Use a Fusion secret reference. |
| Base URL | ClickUp API base URL. The default is `https://api.clickup.com/api/v2`. |
| List ID | Numeric ID of the ClickUp list to watch. |
| Trigger On | New Task (`newTask`, the default), Updated Task (`updatedTask`), or Both (`both`). |
| Interval (Ms) | Time between polls in milliseconds. The default is 30,000 ms. |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
|---|---|
| Input | None. The trigger polls the configured list. |
| Success | Returns matching events. Each includes an `event` value of `taskCreated` or `taskUpdated` and the corresponding `task` object. |
| Error | Returns polling or configuration errors, such as an invalid token or List ID. |
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

This example sends newly created tasks from one test list to Log. It does not create or edit tasks.

1. Save your ClickUp personal API token as `CLICKUP_TEST` in Fusion Secrets and import it in the workflow settings. Use a token from an account that can read the test list.
2. In ClickUp Trigger, set **API Token** to `secrets.CLICKUP_TEST`, give **List ID** the numeric ID of your test list, and choose **New Task** for **Trigger On**. Leave **Interval (Ms)** at the default to poll every 30 seconds.
3. Start the unpublished draft. Create a disposable task in the test list. On the next poll, Log shows a `taskCreated` event with that task’s name and ID. Stop the draft after the check.

```fusion-workflow
src: example.workflow.json
title: Log a new task from a ClickUp list
```
<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->
## Related

- [ClickUp](/docs/clickup) – Read or update ClickUp tasks from a workflow.
<!-- /SECTION: related -->
