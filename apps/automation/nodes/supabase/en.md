---
node_id: "supabase"
title: "Supabase"
description: "Add, get, delete and update rows in a Supabase table through its REST API"
category: "data"
subcategory: "databases"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - supabase
  - database
  - postgres
  - rows
  - action
related_nodes:
  - supabase-auth
  - supabase-call-function
  - postgres-action
---

<!-- SECTION: header -->
# Supabase

> **Category:** Data | **Type:** Action Node

Create, read, update and delete rows in a [Supabase](https://supabase.com) table.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase** node works on the rows of one table through the Supabase REST API (PostgREST). It authenticates with your project URL and service role key, so it can read and write every table of the project.

| `operation` | What it does | HTTP request |
|-------------|--------------|--------------|
| `create` | Insert one row | `POST /rest/v1/<tableId>` |
| `get` | Get the rows that match all conditions (`eq`) | `GET /rest/v1/<tableId>` |
| `getAll` | Get many rows, with optional filters and a limit | `GET /rest/v1/<tableId>` (paginated) |
| `update` | Update the rows that match the filters | `PATCH /rest/v1/<tableId>` |
| `delete` | Delete the rows that match the filters | `DELETE /rest/v1/<tableId>` |

### Key Features

- **Five row operations:** create, get, get all, update, delete
- **Two ways to set values:** list the columns in the configuration, or map the incoming data's keys to columns
- **Filters:** match any or all conditions, with `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `like`, `ilike`, `is` and full-text search, or write a PostgREST filter string
- **Pagination:** `getAll` reads up to `limit` rows, or every row with `returnAll`
- **Custom schemas:** work on tables outside the `public` schema

### Use Cases

- Save form submissions or webhook payloads as new rows
- Look up a customer by email before sending a message
- Read the latest records to build a report
- Mark orders as shipped, or remove expired rows

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Project URL, e.g. `https://abcdefghijkl.supabase.co` |
| `serviceRole` | `string` | ✅ Yes | — | Service role key of the project |
| `useCustomSchema` | `boolean` | ❌ No | `false` | Work on a schema other than `public` |
| `schema` | `string` | ❌ No | `public` | Name of the schema, used when `useCustomSchema` is `true` |

Find the project URL and the `service_role` key in the Supabase dashboard under **Project Settings → API**. The service role key bypasses Row Level Security: keep it in a secret, never in client code.

To use a custom schema, add it to **Exposed schemas** in **Project Settings → API** first.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `resource` | `enum` | ❌ No | `row` | Resource to work on. Only `row` |
| `operation` | `enum` | ❌ No | `create` | `create`, `get`, `getAll`, `update` or `delete` |
| `tableId` | `string` | ✅ Yes | — | Name of the table, e.g. `customers` |

### Values to Write (`create`, `update`)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `dataToSend` | `enum` | `defineBelow` | `defineBelow`: use `fieldsUi`. `autoMapInputData`: use the keys of the incoming data as columns |
| `fieldsUi.fieldValues` | `array` | `[]` | List of `{ "fieldId": "<column>", "fieldValue": "<value>" }` |
| `inputsToIgnore` | `string` | `""` | With `autoMapInputData`: input keys to skip, separated by commas, e.g. `id,createdAt` |

With `autoMapInputData`, the input `{ "name": "Ada", "email": "ada@example.com" }` writes the columns `name` and `email`.

### Filters (`get`, `getAll`, `update`, `delete`)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `filterType` | `enum` | `manual` | `manual`: use `filters.conditions`. `string`: use `filterString`. `none`: no filter |
| `matchType` | `enum` | `anyFilter` | `anyFilter`: a row matches if one condition is true. `allFilters`: every condition must be true |
| `filters.conditions` | `array` | `[]` | List of `{ "keyName", "condition", "keyValue", "searchFunction" }` |
| `filterString` | `string` | `""` | PostgREST filter, e.g. `status=eq.active&age=gte.18` |

`get` always uses `filters.conditions`, and every condition must match a column value exactly (`eq`). It needs at least one condition. With `filterType: manual`, `update` and `delete` also need at least one condition.

**Conditions:**

| `condition` | Meaning | Example `keyValue` |
|-------------|---------|--------------------|
| `eq` | Equals | `active` |
| `neq` | Not equal | `archived` |
| `gt` / `gte` | Greater than / or equal | `100` |
| `lt` / `lte` | Less than / or equal | `2026-01-01` |
| `like` | Matches a pattern, case-sensitive. Use `*` as the wildcard | `*@example.com` |
| `ilike` | Matches a pattern, case-insensitive. Use `*` as the wildcard | `*smith*` |
| `is` | Is `null`, `true` or `false` | `null` |
| `fullText` | Full-text search on a `tsvector` column. Set `searchFunction` | `fusion & docs` |

`searchFunction` for `fullText`: `fts` (to_tsquery), `plfts` (plainto_tsquery), `phfts` (phraseto_tsquery) or `wfts` (websearch_to_tsquery).

### Pagination (`getAll`)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `returnAll` | `boolean` | `false` | Read every matching row, 1,000 rows per request |
| `limit` | `number` | `50` | Number of rows to return when `returnAll` is `false` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the operation. With `dataToSend: autoMapInputData`, its keys are the columns to write |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The rows created, read, updated or deleted |
| `error` | `object` | Emitted when the request fails |

`create`, `update` and `delete` return the affected rows (the node asks for `return=representation`).

### Output Example (`getAll`)

```json
[
  { "id": 1, "name": "Ada Lovelace", "email": "ada@example.com", "status": "active" },
  { "id": 2, "name": "Alan Turing", "email": "alan@example.com", "status": "active" }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Insert a Row

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "operation": "create",
  "tableId": "customers",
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
  "operation": "create",
  "tableId": "submissions",
  "dataToSend": "autoMapInputData",
  "inputsToIgnore": "token"
}
```

### Example: Get a Customer by Email

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "operation": "get",
  "tableId": "customers",
  "filters": {
    "conditions": [
      { "keyName": "email", "condition": "eq", "keyValue": "ada@example.com" }
    ]
  }
}
```

### Example: Get Active Customers Created This Year

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "operation": "getAll",
  "tableId": "customers",
  "filterType": "manual",
  "matchType": "allFilters",
  "filters": {
    "conditions": [
      { "keyName": "status", "condition": "eq", "keyValue": "active" },
      { "keyName": "created_at", "condition": "gte", "keyValue": "2026-01-01" }
    ]
  },
  "limit": 100
}
```

### Example: Update with a Filter String

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "operation": "update",
  "tableId": "orders",
  "filterType": "string",
  "filterString": "id=eq.1042",
  "fieldsUi": {
    "fieldValues": [{ "fieldId": "status", "fieldValue": "shipped" }]
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read rows from a Supabase table
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase** reads up to 5 rows of the `countries` table (`getAll`, no filter).
3. **Log** shows the rows.

Set `host`, `serviceRole` and `tableId` to a table of your project before running it.

### Common Patterns

- **Save submissions:** Webhook → Supabase (`create`, `autoMapInputData`)
- **Lookup then act:** Supabase (`get` by email) → Function → email or Slack
- **Report:** Schedule → Supabase (`getAll` with filters) → Function (summarise) → Slack

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Invalid host URL format: ...`

**Cause:** `host` is not a full URL.

**Solution:** Use the project URL with `https://`, e.g. `https://abcdefghijkl.supabase.co`.

#### `Supabase API error: Invalid API key`

**Cause:** `serviceRole` is wrong or belongs to another project.

**Solution:** Copy the `service_role` key from **Project Settings → API** of the same project as `host`.

#### `Supabase API error: relation "public.xyz" does not exist (code: 42P01)`

**Cause:** The table name or schema is wrong.

**Solution:** Check `tableId`. For a table outside `public`, set `useCustomSchema: true` and `schema`, and expose the schema in the API settings.

#### `At least one select condition must be defined`

**Cause:** `get`, or `update`/`delete` with `filterType: manual`, has no condition.

**Solution:** Add a condition in `filters.conditions`, or use `filterType: string`.

#### `Supabase API error: column ... does not exist`

**Cause:** A `fieldId`, an input key (with `autoMapInputData`) or a `keyName` is not a column of the table.

**Solution:** Fix the column name, or add the input key to `inputsToIgnore`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Supabase Auth](/docs/supabase-auth) - Sign users in and up with Supabase
- [Supabase Call Function](/docs/supabase-call-function) - Call a Postgres function
- [PostgreSQL Action](/docs/postgres-action) - Query a Postgres database directly
- [PostgREST filters](https://postgrest.org/en/stable/references/api/tables_views.html#horizontal-filtering) - Syntax of `filterString`

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
