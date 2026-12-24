---
node_id: "invoice-ninja-tasks"
title: "Invoice Ninja Tasks"
description: "Create, find, update and delete tasks in Invoice Ninja."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - invoice-ninja
  - task
  - project
  - time-tracking
related_nodes:
  - invoice-ninja-clients
  - invoice-ninja-invoices
  - invoice-ninja-quotes
  - function
---

<!-- SECTION: header -->
# Invoice Ninja Tasks

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Manage the tasks of [Invoice Ninja](https://www.invoiceninja.com), a tool for quotes, invoices and payments.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A task describes a work to do or done for a client. With an hourly rate, Invoice Ninja can bill it later.

### Key Features

- **Create:** Save a task with a client, a project and a rate
- **Update:** Change the text, the rate or the project
- **Find:** List the tasks of a client or of a project

### Use Cases

- Create a task for each support request
- Follow the work of a project
- Prepare the hours to bill

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Invoice Ninja - Tasks** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Invoice Ninja - Tasks** node. Type the address of your Invoice Ninja in **Host** and your token in **API Token**.
3. Choose an **Operation** and fill in its fields.
4. Save, start the workflow, then click the **Manual Trigger**.

### Get Your API Token

1. Sign in to Invoice Ninja.
2. Open **Settings**, then **Account Management**, then **API Tokens** (in some versions, it is under **Integrations**).
3. Create a token, give it a name and copy it.

The token gives full access to your account. Keep it secret.

### Find an ID

Invoice Ninja gives each record a short ID, such as `VolejRejNm`. It is not the number printed on a document. You can find it:

- in `data.id`, in the result of the operation that created the record
- in the result of the list operation of the matching node
- in the address of the browser, when the record is open in Invoice Ninja

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listTasks` or `getAllTasks` | Read the tasks, page by page. The two do the same | **Client ID**, **Project ID**, **Limit**, **Page** |
| `getTask` | Read one task | **Task ID** |
| `createTask` | Create a task | **Task Description**, and the other fields if you want |
| `updateTask` | Change a task. The empty fields are not changed | **Task ID**, and the fields to change |
| `deleteTask` | Delete a task | **Task ID** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `listTasks` | What to do: see the table above |
| Host | `host` | `string` | ✅ Yes | — | The address of your Invoice Ninja: `https://invoicing.co` for the hosted version, or the address of your own server. It must use `https` |
| API Token | `apiToken` | `string` | ✅ Yes | — | Your token |
| API Secret | `apiSecret` | `string` | ❌ No | — | Only for your own server, when a secret (`API_SECRET`) is set in its settings |
| Task ID | `taskId` | `string` | For get, update and delete | — | The ID of the task |
| Client ID | `clientId` | `string` | ❌ No | — | The client of this task. In the lists, keep only the tasks of this client |
| Project ID | `projectId` | `string` | ❌ No | — | The project of this task. In the lists, keep only the tasks of this project. The ID is in the address of the browser, when the project is open in Invoice Ninja |
| Task Description | `taskDescription` | `string` | For create | — | What there is to do |
| Rate | `rate` | `string` | ❌ No | — | The price of one hour, such as `50` or `49.99` |
| Limit | `limit` | `number` | ❌ No | `25` | For the lists. The number of tasks in one page |
| Page | `page` | `number` | ❌ No | `1` | For the lists. The page to read |

### Time of a Task

The node creates the task without any time. Start and stop the timer in Invoice Ninja: the seconds are then in `duration`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Invoice Ninja |
| `error` | `Error` | A field is not correct, or Invoice Ninja refused the request |

### Output Structure

**One task** (create, get or update):

```json
{
  "data": {
    "id": "4w9aAOdvMR",
    "number": "0018",
    "description": "Draw the logo",
    "rate": 49.99,
    "duration": 0,
    "client_id": "VolejRejNm",
    "project_id": "",
    "is_running": false,
    "invoice_id": ""
  }
}
```

The real answer has more fields. The most useful ones:

| Field | Description |
|-------|-------------|
| `data.id` | The ID to give to the other operations |
| `data.number` | The number of the task |
| `data.duration` | The time spent, in seconds |
| `data.is_running` | `true` when the timer is on |
| `data.invoice_id` | The invoice that contains the task, if there is one |

**A list:** `data` is a list of tasks, and `meta.pagination` tells how many exist.

```json
{
  "data": [{ "id": "VolejRejNm" }],
  "meta": {
    "pagination": { "total": 42, "count": 25, "per_page": 25, "current_page": 1, "total_pages": 2 }
  }
}
```

**Delete:** the deleted task is in `data`.

```json
{
  "success": true,
  "message": "Resource successfully deleted",
  "data": { "id": "VolejRejNm" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Task

| Field | Value |
|-------|-------|
| Operation | `createTask` |
| Task Description | `Draw the logo` |
| Client ID | `VolejRejNm` |
| Rate | `49.99` |

---

### Example: Price of the Work of a Project

1. In **Invoice Ninja - Tasks**, choose `listTasks`, type the **Project ID** and `100` in **Limit**.
2. Add a **Function** node with this code. `duration` is in seconds:

```javascript
const price = input.data.reduce((sum, task) => sum + (task.duration / 3600) * task.rate, 0);
return { price: price.toFixed(2) };
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a task in Invoice Ninja
```

Start the workflow, then click the **Manual Trigger**. The task appears in the **Log** node. Type your own **Host** and **API Token** first.

### Common Patterns

- **Support request:** Webhook Trigger → Invoice Ninja - Tasks (create)
- **Weekly report:** Schedule → Invoice Ninja - Tasks (list) → send an email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Only a part of the list is returned

**Cause:** The result has one page of 25 records.

**Solution:** Raise **Limit**, or read the next pages with **Page** until `current_page` is equal to `total_pages`.

#### The connection fails

**Cause:** **Host** is wrong, or the server cannot be reached from Fusion.

**Solution:** Open the address in a browser. A server on your own computer or private network must be reachable by Fusion, with `https`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `host is required` | **Host** is empty | Type the address of your Invoice Ninja |
| `apiToken is required` | **API Token** is empty | Paste your token |
| `Credentials require HTTPS to avoid sending API tokens over plaintext connections.` | **Host** starts with `http://` | Use an address with `https://` |
| `Invoice Ninja API Error: 403 …` | The token is wrong or was deleted | Create a new token |
| `Invalid secret` | Your server needs a secret | Fill in **API Secret** |
| `Validation Error: 'taskId' is required.` | **Task ID** is empty | Give the ID of the task |
| `Invoice Ninja API Error: 404 …` | No task has this ID | Check the ID. The number of a document is not its ID |
| `taskDescription is required for createTask` | **Task Description** is empty | Type the text of the task |
| `Validation Error: 'rate' must contain digits only, with an optional decimal part (e.g. 75 or 75.50).` | **Rate** has letters, spaces or a currency | Type only the number |
| `rate: Invalid string` | The value chosen with **Expression** is a number | Change it to a text with `String(…)` in a **Function** node |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Invoice Ninja Clients](/docs/invoice-ninja-clients) - Create and find the customers
- [Invoice Ninja Invoices](/docs/invoice-ninja-invoices) - Create and send the invoices
- [Invoice Ninja Quotes](/docs/invoice-ninja-quotes) - Send a price before the invoice
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
