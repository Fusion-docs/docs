---
node_id: "supabase-create"
title: "Supabase Create"
description: "Insert a new row in a Supabase table and return it"
category: "data"
subcategory: "databases"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - supabase
  - database
  - postgres
  - insert
  - action
related_nodes:
  - supabase
  - supabase-read
  - supabase-get-all
---

<!-- SECTION: header -->
# Supabase Create

> **Category:** Data | **Type:** Action Node

Insert a row in a [Supabase](https://supabase.com) table.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Create** node inserts one row in a table each time it receives input. The values come from the configuration, or from the keys of the incoming data. By default it returns the created row, with the values set by the database such as `id` and `created_at`.

### Key Features

- **Two ways to set values:** list the columns in the configuration, or map the incoming data's keys to columns
- **Skip input keys:** leave out keys that are not columns
- **Returns the new row:** all columns or a chosen list
- **Custom schemas:** insert in tables outside `public`

### Use Cases

- Save form submissions or webhook payloads
- Log workflow events in a table
- Create a profile row after a sign-up
- Store results returned by an API or an LLM

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection and Table

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Project URL, e.g. `https://abcdefghijkl.supabase.co` |
| `serviceRole` | `string` | One of the two keys | `""` | Service role key of the project |
| `anonKey` | `string` | One of the two keys | `""` | Anon (public) key of the project. Used first when both keys are set |
| `useCustomSchema` | `boolean` | ❌ No | `false` | Use a schema other than `public` |
| `schema` | `string` | ❌ No | `public` | Name of the schema, used when `useCustomSchema` is `true` |
| `tableId` | `string` | ✅ Yes | — | Name of the table, e.g. `contacts` |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, Row Level Security policies apply. The service role key bypasses them: keep it in a secret.

To use a custom schema, add it to **Exposed schemas** in **Project Settings → API** first.

### Values to Insert

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `dataToSend` | `enum` | ❌ No | `defineBelow` | `defineBelow`: use `fieldsUi`. `autoMapInputData`: use the keys of the incoming data as columns |
| `fieldsUi.fieldValues` | `array` | ❌ No | `[]` | With `defineBelow`: list of `{ "fieldId": "<column>", "fieldValue": "<value>" }` |
| `inputsToIgnore` | `string` | ❌ No | `""` | With `autoMapInputData`: input keys to skip, separated by commas, e.g. `id,createdAt` |

With `autoMapInputData`, the input `{ "name": "Ada", "email": "ada@example.com" }` inserts a row with `name` and `email`. Columns left out get their default value.

### Returned Data

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `returnData` | `boolean` | ❌ No | `true` | Return the created row |
| `selectColumns` | `string` | ❌ No | `""` | Columns to return, separated by commas, e.g. `id,name,email`. Empty returns every column |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the insert. With `dataToSend: autoMapInputData`, its keys are the columns to write |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The created row in an array, or `null` when `returnData` is `false` |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
[
  {
    "id": 12,
    "name": "Ada Lovelace",
    "email": "ada@example.com",
    "created_at": "2026-12-24T09:30:00.000Z"
  }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Insert Fixed Values

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "contacts",
  "dataToSend": "defineBelow",
  "fieldsUi": {
    "fieldValues": [
      { "fieldId": "name", "fieldValue": "Ada Lovelace" },
      { "fieldId": "email", "fieldValue": "ada@example.com" }
    ]
  }
}
```

### Example: Insert the Incoming Data

Every input key except `token` becomes a column.

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "submissions",
  "dataToSend": "autoMapInputData",
  "inputsToIgnore": "token"
}
```

### Example: Return Only the New ID

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "contacts",
  "fieldsUi": { "fieldValues": [{ "fieldId": "name", "fieldValue": "Alan Turing" }] },
  "returnData": true,
  "selectColumns": "id"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Insert a row with Supabase Create
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Create** inserts a contact with `name` and `email` in the `contacts` table.
3. **Log** shows the created row.

Set `host`, a key, and a table of your project with `name` and `email` columns before running it.

### Common Patterns

- **Save submissions:** Webhook → Supabase Create (`autoMapInputData`)
- **Enrich then save:** HTTP Request → Function (pick fields) → Supabase Create
- **Event log:** any node's `error` output → Supabase Create (error row)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: relation "public.xyz" does not exist`

**Cause:** The table name or schema is wrong.

**Solution:** Check `tableId`. For a table outside `public`, set `useCustomSchema: true` and `schema`, and expose the schema in the API settings.

#### `Supabase error: column ... does not exist`

**Cause:** A column name in the configuration or the input is not a column of the table.

**Solution:** Fix the column name.

#### `Supabase error: new row violates row-level security policy`

**Cause:** With the anon key, the table's policies do not allow this insert.

**Solution:** Add an insert policy, or use the service role key.

#### `Supabase error: duplicate key value violates unique constraint`

**Cause:** A row with the same unique value already exists.

**Solution:** Change the value, or read the row first with [Supabase Read](/docs/supabase-read).

#### `Supabase serviceRole or anonKey is required`

**Cause:** Both keys are empty.

**Solution:** Set `anonKey` or `serviceRole`, copied from **Project Settings → API**.

#### `Supabase error: Invalid API key`

**Cause:** The key is wrong or belongs to another project than `host`.

**Solution:** Copy the key from the same project as `host`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Supabase Read](/docs/supabase-read) - Get one row
- [Supabase Get All](/docs/supabase-get-all) - Get many rows
- [Supabase Delete](/docs/supabase-delete) - Delete rows
- [Supabase](/docs/supabase) - Create, get, update and delete rows in one node
- [Supabase JavaScript reference](https://supabase.com/docs/reference/javascript/select) - Query and filter syntax

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
