---
node_id: "supabase-get-all"
title: "Supabase Get All"
description: "Get many rows from a Supabase table with filters, sorting and pagination"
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
  - select
  - action
related_nodes:
  - supabase
  - supabase-read
  - supabase-create
---

<!-- SECTION: header -->
# Supabase Get All

> **Category:** Data | **Type:** Action Node

Get many rows from a [Supabase](https://supabase.com) table.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Get All** node reads the rows of a table, with optional filters, sorting and pagination. It returns the rows as an array.

### Key Features

- **Filters:** match any or all conditions, with comparison, text, list, array and full-text conditions
- **Sorting:** by any column, ascending or descending
- **Pagination:** `limit` and `offset`, or every row with `returnAll`
- **Column choice:** return all columns or a list
- **Custom schemas:** read tables outside `public`

### Use Cases

- Build a daily report from the latest records
- Get the open tickets to process
- Export a table to a sheet or a file
- Page through a large table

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

### Filters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `filterType` | `enum` | ❌ No | `none` | `none`: every row. `manual`: use `filters.conditions` |
| `matchType` | `enum` | ❌ No | `anyFilter` | `anyFilter`: a row matches if one condition is true. `allFilters`: every condition must be true |
| `filters.conditions` | `array` | ❌ No | `[]` | List of `{ "keyName", "condition", "keyValue", "searchFunction" }` |

**Conditions** (`condition`, default `eq`):

| `condition` | Meaning | Example `keyValue` |
|-------------|---------|--------------------|
| `eq` / `neq` | Equal / not equal | `active` |
| `gt` / `gte` | Greater than / or equal | `100` |
| `lt` / `lte` | Less than / or equal | `2026-01-01` |
| `like` | Text contains the value, case-sensitive | `@example.com` |
| `ilike` | Text contains the value, case-insensitive | `smith` |
| `is` | Is `null`, `true` or `false` | `null` |
| `in` | Is one of a list, separated by commas | `new,active` |
| `contains` / `containedBy` / `overlaps` | Array or range operators | `{red,blue}` |
| `rangeGt` / `rangeGte` / `rangeLt` / `rangeLte` / `rangeAdjacent` | Range operators | `[1,10)` |
| `textSearch` / `fullText` | Full-text search on a text or `tsvector` column | `fusion & docs` |

For `fullText`, `searchFunction` sets how the text is read: `plain`, `phrase` or `websearch`. Without it, the value uses the `to_tsquery` syntax (`&`, `|`, `!`).

With `matchType: anyFilter`, each condition becomes a PostgREST filter `column.condition.value`, so use the basic conditions: `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `like`, `ilike` (with `*` as the wildcard, e.g. `*smith*`) and `is`.

### Columns, Sorting and Pagination

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `selectColumns` | `string` | ❌ No | `""` | Columns to return, separated by commas, e.g. `id,name,email`. Empty returns every column |
| `orderBy` | `string` | ❌ No | `""` | Column to sort by, e.g. `created_at` |
| `orderDirection` | `enum` | ❌ No | `asc` | `asc` or `desc`, used when `orderBy` is set |
| `returnAll` | `boolean` | ❌ No | `false` | Return every matching row |
| `limit` | `number` | ❌ No | `50` | Number of rows to return when `returnAll` is `false` |
| `offset` | `number` | ❌ No | `0` | Number of rows to skip, when `returnAll` is `false` |

With `returnAll`, the number of rows is capped by the **Max rows** setting of the project's API (1,000 by default, in **Project Settings → API**).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the read. Its values can be used in fields through expressions |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The matching rows. An empty array when no row matches |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
[
  { "id": 1, "name": "Ada Lovelace", "status": "active" },
  { "id": 2, "name": "Alan Turing", "status": "active" }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Latest 10 Orders

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "orders",
  "orderBy": "created_at",
  "orderDirection": "desc",
  "limit": 10
}
```

### Example: Active Contacts Created This Year

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "contacts",
  "filterType": "manual",
  "matchType": "allFilters",
  "filters": {
    "conditions": [
      { "keyName": "status", "condition": "eq", "keyValue": "active" },
      { "keyName": "created_at", "condition": "gte", "keyValue": "2026-01-01" }
    ]
  },
  "returnAll": true
}
```

### Example: Tickets That Are New or Urgent

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "tickets",
  "filterType": "manual",
  "matchType": "anyFilter",
  "filters": {
    "conditions": [
      { "keyName": "status", "condition": "eq", "keyValue": "new" },
      { "keyName": "priority", "condition": "eq", "keyValue": "urgent" }
    ]
  }
}
```

### Example: Second Page of 50 Rows

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "products",
  "orderBy": "id",
  "limit": 50,
  "offset": 50
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read rows with Supabase Get All
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Get All** reads the first 5 rows of `countries`, sorted by `name`.
3. **Log** shows the rows.

Set `host`, a key, and a table of your project before running it.

### Common Patterns

- **Report:** Schedule → Supabase Get All (filters) → Function (summarise) → Slack
- **Batch processing:** Supabase Get All → Loop → action per row
- **Export:** Supabase Get All (`returnAll`) → Google Sheets

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The output is an empty array

**Cause:** No row matches the filters, or, with the anon key, the table's policies hide the rows.

**Solution:** Check the conditions and `matchType`. With the anon key, add a select policy or use the service role key.

#### `Supabase error: failed to parse logic tree`

**Cause:** With `anyFilter`, a condition or value cannot be written as a PostgREST filter.

**Solution:** Use the basic conditions with `anyFilter`, or switch to `allFilters`.

#### `Supabase error: relation "public.xyz" does not exist`

**Cause:** The table name or schema is wrong.

**Solution:** Check `tableId`. For a table outside `public`, set `useCustomSchema: true` and `schema`, and expose the schema in the API settings.

#### `Supabase error: column ... does not exist`

**Cause:** A column name in the configuration or the input is not a column of the table.

**Solution:** Fix the column name.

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
- [Supabase Create](/docs/supabase-create) - Insert a row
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
