---
node_id: "action-node"
title: "Airtable Action"
description: "Create, read, update, delete, and list records in Airtable tables using the official Airtable API"
category: "Databases & Memory"
subcategory: "Data Platforms"
version: "1.0.3"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - airtable
  - database
  - no-code
  - spreadsheet
  - crm
  - action
related_nodes:
  - trigger-node
  - baserow
  - function
---

<!-- SECTION: header -->
# Airtable Action

> **Category:** Databases & Memory | **Subcategory:** Data Platforms | **Type:** Action Node

Connect to an Airtable base and perform CRUD operations on a table — create, read, update, delete, and list records. Uses the official Airtable API with `typecast` enabled for flexible field value handling.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Airtable Action** node connects to the Airtable API using a personal access token and performs one of five operations on a named table within a specified base. It uses Airtable's `typecast` option, which automatically converts string values to the correct field type (numbers, dates, select options, etc.) without requiring manual type casting.

### Key Features

- **Five Operations:** Append, Update, Delete, Read, List
- **Typecast Support:** String values are automatically cast to the correct Airtable field type
- **Record ID Targeting:** Update, Delete, and Read operations target records by their Airtable `recordId`
- **Field-Pair Input:** Append and Update fields are defined as `[{ fieldName, fieldValue }]` pairs
- **Full Record Output:** All outputs include the `recordId` alongside all field values

### Use Cases

- Log workflow events or form submissions to an Airtable base
- Sync external API data into an Airtable CRM or project tracker
- Update records in Airtable based on incoming webhook events
- Read a specific record to drive conditional logic in a workflow
- List all records for batch processing or reporting

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | ✅ Yes | Airtable personal access token — generate from **airtable.com/create/tokens** |
| `baseId` | `string` | ✅ Yes | Airtable Base ID — found in the base URL: `airtable.com/{baseId}/{tableId}`. Copy only the part that starts with `app`, not the whole address |
| `tableName` | `string` | ✅ Yes | Name of the table to operate on (must match exactly as shown in the UI) |

### Operation Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operation` | `enum` | ✅ Yes | Operation to perform (see below) |
| `recordId` | `string` | Conditional | Airtable record ID (`recXXXXXXXXXXXXXX`) — required for Update, Delete, and Read |
| `recordData` | `array` | Conditional | Field values as `[{ fieldName, fieldValue }]` — required for Append and Update |

### Available Operations

| Operation | Description |
|-----------|-------------|
| `Append data to table` | Create a new record in the table |
| `Update data in table` | Update an existing record by `recordId` |
| `Delete data from table` | Delete a record by `recordId` |
| `Read data from table` | Read a specific record by `recordId`, or all records if `recordId` is omitted |
| `List data from table` | Retrieve all records with a total count |

> **Append vs. List vs. Read:** `Append data to table` creates records. `Read data from table` returns one or all records as a flat array. `List data from table` returns all records wrapped in a `{ count, results }` object.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Incoming workflow data — available via expressions in `recordId` and field values |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object \| array` | Result of the executed operation |
| `error` | `Error` | Emitted if the Airtable API call fails |

### Output Schemas by Operation

The column names of your table become the field names. A column that is empty in a record is left out.

**`Append data to table`**

Returns an array with the created record (Airtable supports batch create, so the result is always an array):
```json
[
  {
    "recordId": "recABC123XYZ",
    "Name": "Alice",
    "Status": "Active",
    "Score": 42
  }
]
```

**`Update data in table`**

Returns the updated record as a flat object:
```json
{
  "recordId": "recABC123XYZ",
  "Name": "Alice",
  "Status": "Inactive",
  "Score": 42
}
```

**`Delete data from table`**
```json
{
  "recordId": "recABC123XYZ",
  "deleted": true
}
```

**`Read data from table` (single record)**
```json
{
  "recordId": "recABC123XYZ",
  "Name": "Alice",
  "Status": "Active",
  "Score": 42
}
```

**`Read data from table` (all records — when `recordId` is omitted)**
```json
[
  { "recordId": "recABC123XYZ", "Name": "Alice", "Status": "Active" },
  { "recordId": "recDEF456UVW", "Name": "Bob", "Status": "Inactive" }
]
```

**`List data from table`**
```json
{
  "count": 2,
  "results": [
    { "recordId": "recABC123XYZ", "Name": "Alice", "Status": "Active" },
    { "recordId": "recDEF456UVW", "Name": "Bob", "Status": "Inactive" }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

> **Values from another node:** a value that starts with `outputs.` is an expression. Click **Expression** next to the field, then type it in the form `outputs.<node label>.success.<field>`. Do not use `{{ }}`: this syntax is deprecated and is kept as plain text.

### Example: Append a New Record

Create a new lead in an Airtable CRM table from a webhook payload.

**Configuration:**
```json
{
  "apiKey": "patXXXXXXXXXXXXXX",
  "baseId": "appXXXXXXXXXXXXXX",
  "tableName": "Leads",
  "operation": "Append data to table",
  "recordData": [
    { "fieldName": "Name", "fieldValue": "outputs.Webhook.success.body.name" },
    { "fieldName": "Email", "fieldValue": "outputs.Webhook.success.body.email" },
    { "fieldName": "Source", "fieldValue": "Webhook" },
    { "fieldName": "Score", "fieldValue": "outputs.Webhook.success.body.score" }
  ]
}
```

**Output:**
```json
[
  {
    "recordId": "recABC123XYZ",
    "Name": "Alice",
    "Email": "alice@example.com",
    "Source": "Webhook",
    "Score": 85
  }
]
```

---

### Example: Update a Record

Mark a lead as converted after a sale.

**Configuration:**
```json
{
  "apiKey": "patXXXXXXXXXXXXXX",
  "baseId": "appXXXXXXXXXXXXXX",
  "tableName": "Leads",
  "operation": "Update data in table",
  "recordId": "outputs.Webhook.success.body.recordId",
  "recordData": [
    { "fieldName": "Status", "fieldValue": "Converted" },
    { "fieldName": "Converted Date", "fieldValue": "2026-03-10" }
  ]
}
```

---

### Example: Read a Record by ID

Retrieve a specific record to use in downstream nodes.

**Configuration:**
```json
{
  "apiKey": "patXXXXXXXXXXXXXX",
  "baseId": "appXXXXXXXXXXXXXX",
  "tableName": "Leads",
  "operation": "Read data from table",
  "recordId": "recABC123XYZ"
}
```

**Output:**
```json
{
  "recordId": "recABC123XYZ",
  "Name": "Alice",
  "Email": "alice@example.com",
  "Status": "Active",
  "Score": 85
}
```

---

### Example: List All Records

Retrieve all records from the table for batch processing.

**Configuration:**
```json
{
  "apiKey": "patXXXXXXXXXXXXXX",
  "baseId": "appXXXXXXXXXXXXXX",
  "tableName": "Leads",
  "operation": "List data from table"
}
```

**Output:**
```json
{
  "count": 3,
  "results": [
    { "recordId": "recABC123XYZ", "Name": "Alice", "Status": "Active" },
    { "recordId": "recDEF456UVW", "Name": "Bob", "Status": "Inactive" },
    { "recordId": "recGHI789RST", "Name": "Carol", "Status": "Active" }
  ]
}
```

---

### Example: Delete a Record

Remove a record from the table.

**Configuration:**
```json
{
  "apiKey": "patXXXXXXXXXXXXXX",
  "baseId": "appXXXXXXXXXXXXXX",
  "tableName": "Leads",
  "operation": "Delete data from table",
  "recordId": "recABC123XYZ"
}
```

**Output:**
```json
{
  "recordId": "recABC123XYZ",
  "deleted": true
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add a record to Airtable
```

1. Open the **Airtable Action** node and fill in `apiKey`, `baseId` and `tableName`.
2. Change `recordData` to match the fields of your table, and save.
3. Start the workflow and fire the **Manual Trigger**.

The new record should appear in your table. The **Log** node shows it too.

### Sample Workflow: Sync External API Data to Airtable

Fetch a product from an API every hour and add it to Airtable. The values that start with `outputs.` are expressions.

```json
{
  "nodes": [
    {
      "id": "hourly-trigger",
      "type": "cron",
      "position": { "x": 100, "y": 100 },
      "config": { "cronExpression": "0 * * * *" }
    },
    {
      "id": "fetch-products",
      "type": "http-request",
      "position": { "x": 300, "y": 100 },
      "config": {
        "url": "https://api.example.com/products/new",
        "method": "GET"
      }
    },
    {
      "id": "save-to-airtable",
      "type": "action-node",
      "position": { "x": 500, "y": 100 },
      "config": {
        "apiKey": "patXXXXXXXXXXXXXX",
        "baseId": "appXXXXXXXXXXXXXX",
        "tableName": "Products",
        "operation": "Append data to table",
        "recordData": [
          { "fieldName": "SKU", "fieldValue": "outputs.HTTP Request.success.body.sku" },
          { "fieldName": "Name", "fieldValue": "outputs.HTTP Request.success.body.name" },
          { "fieldName": "Price", "fieldValue": "outputs.HTTP Request.success.body.price" }
        ]
      }
    }
  ]
}
```

### Common Patterns

- **Form → Airtable:** Webhook trigger → Airtable Append (log submissions)
- **Status Update:** [Airtable Trigger](/docs/trigger-node) detects new record → Airtable Update (set status)
- **Read → Decision:** Airtable Read → Function (check field value) → Branch
- **Batch Processing:** Airtable List → Function (loop items) → External API per record
- **Cleanup:** Cron → Airtable List → Airtable Delete per old record

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Airtable API error: 401`

**Cause:** The `apiKey` is invalid, expired, or missing the required scopes.

**Solution:** Generate a new personal access token at **airtable.com/create/tokens**. Ensure the token includes the `data.records:read` and `data.records:write` scopes for the target base.

#### `403 - You are not authorized to perform this operation`

**Cause:** Airtable sends this error when the table or the record does not exist, and also when the token has no access to the base.

**Solution:** Check that `tableName` is written exactly as in Airtable, with the same capitals. Check that the record in `recordId` still exists. Then check that the token has access to the base and has the right scopes.

#### `recordId is required for update operation`

**Cause:** The `Update data in table` operation was selected but `recordId` was not provided.

**Solution:** Provide the `recordId` field. Use a prior `Read data from table` or `List data from table` operation to obtain it, then switch `recordId` to **Expression** and type the path to it, for example `outputs.Webhook.success.body.recordId`.

#### `At least one field is required` on Append / Update

**Cause:** The `recordData` array is empty.

**Solution:** Provide at least one `{ fieldName, fieldValue }` pair. Field names must match the exact column names in Airtable (case-sensitive).

#### String value stored instead of expected type (number, date, etc.)

**Cause:** Although `typecast` is enabled, some complex field types (linked records, attachments) may not cast correctly from plain strings.

**Solution:** For simple field types (number, date, single select), typecast handles the conversion automatically. For complex types, use the Airtable API's native format for those field values.

### Error Codes

| Code | Message | Solution |
|------|---------|----------|
| `401` | Unauthorized | Check API token and scopes |
| `403` | Not authorized | Check `tableName`, `recordId` and the access of the token |
| `404` | Not found | Check `baseId` |
| `422` | Unprocessable entity | Invalid field name or value format |
| `429` | Rate limited | Reduce request frequency — Airtable limits to 5 req/sec per base |
| `ECONNREFUSED` | Connection refused | Check network access to `api.airtable.com` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Airtable Trigger](/docs/trigger-node) - Trigger workflows on Airtable record changes
- [Baserow Action](/docs/baserow) - Similar operations on self-hosted Baserow instances
- [Function](/docs/function) - Transform data before appending or updating records

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.3 | 2026-12-28 | Tested on Fusion. Corrected the errors and explained the base ID |
| 1.0.2 | 2026-12-28 | Replaced the deprecated `{{ }}` syntax with Expression mode in the examples |
| 1.0.1 | 2026-12-28 | Corrected the category and the output name. Replaced the example with a small one that has its settings |
| 1.0.0 | 2026-03-10 | Initial release |

<!-- /SECTION: changelog -->
