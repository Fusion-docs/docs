---
node_id: "supabase-read"
title: "Supabase Read"
description: "Get a single row from a Supabase table that matches filter conditions"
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
  - supabase-get-all
  - supabase-create
---

<!-- SECTION: header -->
# Supabase Read

> **Category:** Data | **Type:** Action Node

Get one row from a [Supabase](https://supabase.com) table.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Read** node reads the single row that matches every filter condition, such as a contact by email or an order by ID. It returns the row as an object.

### Key Features

- **One row as an object:** ready for the next nodes without unpacking an array
- **Filter conditions:** every condition must match (AND), with comparison, text, list, array and full-text conditions
- **Column choice:** return all columns or a list
- **Custom schemas:** read tables outside `public`

### Use Cases

- Look up a contact by email before sending a message
- Load an order by ID
- Read a setting row used by the rest of the workflow
- Check a user's plan before running a paid step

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
| `filters.conditions` | `array` | ✅ Yes | `[]` | At least one `{ "keyName", "condition", "keyValue", "searchFunction" }`. Every condition must match |
| `selectColumns` | `string` | ❌ No | `""` | Columns to return, separated by commas, e.g. `id,name,email`. Empty returns every column |

The conditions must match exactly one row. To read several rows, use [Supabase Get All](/docs/supabase-get-all).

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

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the read. Its values can be used in fields through expressions, e.g. `{{input.email}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The matching row |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "id": 12,
  "name": "Ada Lovelace",
  "email": "ada@example.com",
  "status": "active"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Get a Contact by Email

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "contacts",
  "filters": {
    "conditions": [
      { "keyName": "email", "condition": "eq", "keyValue": "{{input.email}}" }
    ]
  }
}
```

### Example: Two Conditions and Chosen Columns

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "orders",
  "filters": {
    "conditions": [
      { "keyName": "id", "condition": "eq", "keyValue": "1042" },
      { "keyName": "status", "condition": "neq", "keyValue": "cancelled" }
    ]
  },
  "selectColumns": "id,status,total"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read one row with Supabase Read
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Read** reads the row of `countries` with `id` = `1`.
3. **Log** shows the row.

Set `host`, a key, and a table and ID of your project before running it.

### Common Patterns

- **Lookup then act:** Webhook → Supabase Read (by email) → Slack or email
- **Load settings:** Schedule → Supabase Read (settings row) → rest of the workflow
- **Check then write:** Supabase Read → Function → [Supabase Create](/docs/supabase-create)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `At least one filter condition must be defined`

**Cause:** `filters.conditions` is empty.

**Solution:** Add a condition, e.g. `{ "keyName": "id", "condition": "eq", "keyValue": "1" }`.

#### `Supabase error: JSON object requested, multiple (or no) rows returned`

**Cause:** No row, or more than one row, matches the conditions.

**Solution:** Check the values, or add conditions so that one row matches. With the anon key, check that the table's policies let you read the row. Use [Supabase Get All](/docs/supabase-get-all) for several rows.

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

- [Supabase Get All](/docs/supabase-get-all) - Get many rows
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
