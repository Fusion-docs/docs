---
node_id: "workiom"
title: "Workiom"
description: "Work with Workiom apps and lists: list your apps and their lists, read a list's fields, list records with filters, create or update records, or run any other Workiom API call."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - workiom
  - no-code
  - database
  - records
  - crm
related_nodes:
  - workiom-trigger
  - baserow
  - seatable
---

<!-- SECTION: overview -->
# Workiom

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Workiom**, the no-code platform for business apps, from a workflow: find your apps and lists, read the fields of a list, list its records with filters, and create or update records. Values can be written by **field name**: the node looks up the field IDs for you. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Forms to Workiom:** Create a record in a Workiom list for each form submission or new lead.
- **Sync from another tool:** Update a Workiom record when a deal, an order or a ticket changes elsewhere.
- **Reporting:** List the records that match a filter, page by page, and send them to a spreadsheet or a report.

### Operations

| Operation | Workiom endpoint | What it does |
|-----------|------------------|--------------|
| `listApps` | `GET /Apps/GetAll` | Your apps, each with its lists and their IDs. |
| `getList` | `GET /Lists/Get` | One list with its fields (and views or filters), plus a name → ID map of the fields. |
| `listRecords` | `POST /Data/All` | Records of a list, with filters, sorting and paging. |
| `createRecord` | `POST /Data/Create` | Creates a record from field values. |
| `updateRecord` | `PUT /Data/UpdatePartial` or `/Data/Update` | Changes some fields of a record, or replaces the whole record. |
| `apiRequest` | any | Any other call under `https://api.workiom.com/api/services/app`. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Workiom API key, sent as the `X-Api-Key` header. |

To get the key: in Workiom, open **Account settings → Developer → Create new API key**. The API is available on the free plan.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `listRecords` | One of the operations above. |
| `listId` | `string` | getList, listRecords, createRecord, updateRecord | | ID of the list: `apps[].lists[].id` in the output of `listApps`, or the ID in the list's address in Workiom. |
| `recordId` | `string` | updateRecord | | ID of the record (`_id`), from `listRecords` or the **Workiom Trigger**. |
| `values` | `object` | createRecord, updateRecord | | Field values, keyed by field ID or by field name, e.g. `{"Name": "Ahmad", "1425": 132}`. Dates as `2026-11-13T00:00:00.000+00:00`; a static list option as `{"id": "<option id>"}`; a linked record as `[{"_id": "<record id>"}]`. |
| `replaceAll` | `boolean` | updateRecord | `false` | Off: only the given fields change. On: the record is replaced, and the fields left out are emptied. |
| `expand` | `enum[]` | getList | `["Fields"]` | Details to include: `Fields`, `Views`, `Filters`. |
| `filters` | `object[]` | listRecords | | Conditions that records must all meet, e.g. `[{"fieldId": 1425, "operator": "contains", "value": "Ahmad"}]`. Operators: `contains`, `doesNotContain`, `is`, `isNot`, `greater`, `less`, `isEmpty`, `isNotEmpty`, `greaterOrEqual`, `lessOrEqual`, `between`, `in`, `notIn` (or Workiom's numbers 1 to 13). |
| `sortFieldId` | `string` | listRecords | | ID of the field to sort by. Empty: Workiom's default order. |
| `sortDirection` | `enum` | listRecords | `ASC` | `ASC` (smallest or oldest first) or `DESC`. |
| `limit` | `number` | listRecords | `50` | Records to return, from 1 to 1000. |
| `skip` | `number` | listRecords | `0` | Records to skip. Use the output's `nextSkip` to read the next page. |
| `method` | `enum` | apiRequest | `GET` | `GET`, `POST`, `PUT` or `DELETE`. |
| `path` | `string` | apiRequest | | Path under `https://api.workiom.com/api/services/app`, e.g. `/WebhookSubscription/GetAllSubscriptions`. |
| `queryParams` | `object` | apiRequest | | Query string values, e.g. `{"listId": "abc"}`. |
| `payload` | `object` | apiRequest | | JSON body for `POST` and `PUT`. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Workiom, from 1000 to 300000 ms. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.email }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Workiom, or the result described below. |
| `error` | `object` | The error, as `{ name, message, status }` (`status` is the HTTP status from Workiom, when there is one). |

### Output Examples

#### listApps

```json
{
  "apps": [
    {
      "id": "64f1c2a9e1b2c3d4e5f60718",
      "name": "Sales",
      "lists": [{ "id": "64f1c2a9e1b2c3d4e5f60720", "name": "Tasks" }]
    }
  ],
  "count": 1
}
```

#### getList

The list as Workiom returns it, plus `fieldIds`, a map from each field's name to its ID:

```json
{
  "id": "64f1c2a9e1b2c3d4e5f60720",
  "name": "Tasks",
  "fields": [{ "id": 1425, "name": "Name", "dataType": 0 }],
  "fieldIds": { "Name": 1425 }
}
```

#### listRecords

```json
{
  "records": [{ "_id": "65a0b1c2d3e4f5a6b7c8d9e0", "1425": "Ahmad" }],
  "count": 1,
  "totalCount": 1,
  "skip": 0,
  "nextSkip": null
}
```

#### createRecord, updateRecord

The record as Workiom returns it. When Workiom only returns an ID, the output is `{ "_id": "...", "listId": "...", "values": { ... } }`, with the values sent keyed by field ID.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Workiom apps and lists
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **Workiom:** Lists your apps, with their lists.
3. **Log Node:** Displays the answer, where you find the list IDs.

### Example Configurations

#### Create a record by field name

```json
{
  "apiKey": "{{ secrets.WORKIOM_API_KEY }}",
  "operation": "createRecord",
  "listId": "64f1c2a9e1b2c3d4e5f60720",
  "values": { "Name": "{{ input.name }}", "Email": "{{ input.email }}" }
}
```

Field names are matched without regard to case. Use `getList` to see the list's fields and how their values are written.

#### Records whose name contains a text, newest first

```json
{
  "apiKey": "{{ secrets.WORKIOM_API_KEY }}",
  "operation": "listRecords",
  "listId": "64f1c2a9e1b2c3d4e5f60720",
  "filters": [{ "fieldId": 1425, "operator": "contains", "value": "Ahmad" }],
  "sortFieldId": "1425",
  "sortDirection": "DESC",
  "limit": 100
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only calls `https://api.workiom.com`, and never follows a redirect, so the key cannot be sent anywhere else.
- List, record and field IDs, and the `apiRequest` path, are checked before the request is built, so a value can never change the host that is called.
- The key is never logged and is replaced by `[REDACTED]` if Workiom sends it back in an error.
- A create is never retried automatically, so a lost answer cannot create the same record twice.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Workiom error [401]: ... Check the API key ...`
- **Cause:** The key is wrong or was deleted.
- **Solution:** Create a new key in **Account settings → Developer** and update the secret.

#### `Workiom error [403]: ... The key's user lacks access to this app or list.`
- **Cause:** The user who made the key cannot see this app or list.
- **Solution:** Give that user access in Workiom, or use a key of a user who has it.

#### `Workiom error [404]: ... Check the IDs ...`
- **Cause:** The list or record ID does not exist, or belongs to another workspace.
- **Solution:** Get the IDs again with `listApps`, `getList` or `listRecords`.

#### `Workiom error: the list has no field named "...". Its fields: ...`
- **Cause:** A key of `values` is not the name of a field of the list.
- **Solution:** Use one of the names listed in the message, or the field's ID.

#### `Workiom error [429]: ...`
- **Cause:** Workiom is limiting requests.
- **Solution:** Wait before running again, and space out runs.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
