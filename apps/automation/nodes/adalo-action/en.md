---
node_id: "adalo-action"
title: "Adalo"
description: "Read, add, change and delete the records of an Adalo app."
category: "Business & Commerce"
subcategory: "Business Apps"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - adalo
  - no-code
  - app
  - database
  - records
related_nodes:
  - function
  - manual-trigger
  - log
  - if-else
---

<!-- SECTION: header -->
# Adalo

> **Category:** Business & Commerce | **Subcategory:** Business Apps | **Type:** Action Node

Read, add, change and delete the records of an app made with [Adalo](https://www.adalo.com), a tool to build apps without code.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

An Adalo app keeps its data in collections. A collection is like a table: `Users` or `Orders`, for example. Each line of the table is a record.

You choose one **Operation**, and the node runs it on one collection.

### Key Features

- **Five operations:** List, read, create, update and delete records
- **Your own columns:** The names of the columns are those of your collection
- **Dynamic values:** Every field can use the result of an earlier step

### Use Cases

- Add a user to your app when a form is filled in
- Send the new orders of the app to a team channel
- Change the status of an order when it is delivered

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **Adalo** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Adalo** node and fill in **ApiKey**, **AppId** and **CollectionId**, as explained below. Keep the operation `listRecords`.
3. Save, start the workflow, then click the **Manual Trigger**. The records appear in the **Log** node.

### What You Need from Adalo

The API of Adalo needs a Team or Business plan.

| Value | Where to find it |
|-------|------------------|
| **ApiKey** | In the Adalo editor, open **Settings** (the gear), then **App Access**, and click **Generate API Key** |
| **AppId** | In the address of the editor: `https://app.adalo.com/apps/<AppId>/screens` |
| **CollectionId** | Open **Database**, click the three dots next to the collection, then **API Documentation**. The ID is in the address of the requests and starts with `t_` |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listRecords` | Return the records of the collection | **Limit**, if you want |
| `getRecord` | Return one record | **RecordId** |
| `createRecord` | Add a record | **Fields** |
| `updateRecord` | Change a record | **RecordId**, **Fields** |
| `deleteRecord` | Delete a record | **RecordId** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `listRecords` | What to do: see the table above |
| ApiKey | `apiKey` | `string` | ✅ Yes | — | The API key of your app |
| AppId | `appId` | `string` | ✅ Yes | — | The ID of your app |
| CollectionId | `collectionId` | `string` | ✅ Yes | — | The ID of the collection, not its name |
| RecordId | `recordId` | `string` | See the table above | — | The ID of the record, such as `6` |
| Fields | `fields` | `string` | See the table above | — | The values of the record, in JSON: see below |
| Limit | `limit` | `string` | ❌ No | `20` | The maximum number of records for `listRecords` |

### Fields

Type a JSON object. The names are the columns of your collection, with the same capital letters and spaces:

```json
{ "Email": "sara@example.com", "Username": "sara", "Full Name": "Sara Alami" }
```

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
| `success` | `object` | The answer of Adalo |
| `error` | `Error` | A field is not correct, or Adalo refused the request |

### Output Structure

**`listRecords`:** the list is in `records`.

```json
{
  "records": [
    {
      "id": 1,
      "Email": "sara@example.com",
      "Username": "sara",
      "Full Name": "Sara Alami",
      "created_at": "2026-10-08T12:49:00.563Z",
      "updated_at": "2026-10-08T12:49:00.563Z"
    }
  ]
}
```

**`getRecord`, `createRecord` and `updateRecord`:** the record itself.

```json
{
  "id": 6,
  "Email": "omar@example.com",
  "Username": "omar",
  "Full Name": "Omar Idrissi",
  "created_at": "2026-10-08T15:13:48.247Z",
  "updated_at": "2026-10-08T15:13:48.247Z"
}
```

**`deleteRecord`:**

```json
{ "success": true }
```

| Field | Description |
|-------|-------------|
| `id` | The ID of the record, to use in **RecordId** |
| `created_at`, `updated_at` | The dates of creation and of the last change, in UTC |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a User

| Field | Value |
|-------|-------|
| Operation | `createRecord` |
| Fields | `{ "Email": "sara@example.com", "Username": "sara" }` |

---

### Example: Create a Record from the Previous Step

The previous step returns this customer:

```json
{ "email": "sara@example.com", "name": "Sara Alami" }
```

1. Add a **Function** node before **Adalo**. It writes the values as a JSON text:

```javascript
return { fields: JSON.stringify({ Email: input.email, "Full Name": input.name }) };
```

2. In **Adalo**, next to **Fields**, click **Expression**, open **Function**, then `success`, and choose `fields`.

---

### Example: Change the First Record of a List

**RecordId** needs a text, and the `id` of a record is a number. Convert it first:

1. Add an **Adalo** node with `listRecords`.
2. Add a **Function** node after it:

```javascript
return { id: String(input.records[0].id) };
```

3. Add a second **Adalo** node with `updateRecord`. In **RecordId**, choose `id` of the **Function** node with **Expression**. In **Fields**, type the new values: `{ "Full Name": "Sara Idrissi" }`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the records of an Adalo collection
```

Fill in your own **ApiKey**, **AppId** and **CollectionId**, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the number of records and the first one, and the **Log** node shows them.

### Common Patterns

- **New user:** Webhook Trigger → Function → Adalo (`createRecord`)
- **Daily report:** Schedule → Adalo (`listRecords`) → Function → message to the team

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Adalo does not find the collection

**Cause:** The name of the collection is typed in **CollectionId**.

**Solution:** Use the ID that starts with `t_`, from **API Documentation**.

#### Some records are missing in the list

**Cause:** `listRecords` returns 20 records by default.

**Solution:** Type a larger number in **Limit**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Adalo API error 401: {"error":"Invalid access token"}` | **ApiKey** is not correct, or belongs to another app | Copy the key again from **App Access** |
| `Adalo API error 404` | The app, the collection or the record does not exist | Check **AppId**, **CollectionId** and **RecordId** |
| `Adalo API error 429` | More than 5 requests in one second | Add a **Delay** node between the requests |
| `collectionId is required` | **CollectionId** is empty | Type the ID of the collection |
| `recordId is required for getRecord` | **RecordId** is empty. The same message exists for `updateRecord` and `deleteRecord` | Type the ID of the record |
| `fields is required for createRecord` | **Fields** is empty. The same message exists for `updateRecord` | Type the values in JSON |
| `fields must be a valid JSON string` | A quote, a comma or a brace is missing in **Fields** | Compare with the model in **Configuration** |
| `recordId: Invalid string` | The value chosen with **Expression** is a number | Convert it with `String(…)` in a **Function** node |
| `fields: Invalid string` | The value chosen with **Expression** is an object | Convert it with `JSON.stringify(…)` in a **Function** node |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Prepare the values for Adalo
- [If-Else](/docs/if-else) - Continue only when a condition is true
- [Manual Trigger](/docs/manual-trigger) - Start the workflow with a click
- [Log](/docs/log) - Show the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-10-08 | Initial release |

<!-- /SECTION: changelog -->
