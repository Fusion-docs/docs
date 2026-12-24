---
node_id: "supabase-delete"
title: "Supabase Delete"
description: "Delete the rows of a Supabase table that match filter conditions"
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
  - delete
  - action
related_nodes:
  - supabase
  - supabase-get-all
  - supabase-read
---

<!-- SECTION: header -->
# Supabase Delete

> **Category:** Data | **Type:** Action Node

Delete rows from a [Supabase](https://supabase.com) table.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Delete** node deletes the rows that match filter conditions. It can return the deleted rows.

### Key Features

- **Filter conditions:** match any or all conditions
- **Safe by default:** at least one condition is required
- **Deleted rows in the output:** optional, all columns or a list
- **Custom schemas:** delete in tables outside `public`

### Use Cases

- Remove expired sessions or tokens
- Delete a contact on request
- Clean up test data
- Delete rows after archiving them elsewhere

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
| `filterType` | `enum` | ❌ No | `manual` | Keep `manual`: rows are chosen with `filters.conditions` |
| `matchType` | `enum` | ❌ No | `anyFilter` | `anyFilter`: delete a row if one condition is true. `allFilters`: every condition must be true |
| `filters.conditions` | `array` | ✅ Yes | `[]` | At least one `{ "keyName", "condition", "keyValue", "searchFunction" }` |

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

### Returned Data

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `returnData` | `boolean` | ❌ No | `false` | Return the deleted rows |
| `selectColumns` | `string` | ❌ No | `""` | Columns to return, separated by commas, e.g. `id,name,email`. Empty returns every column |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the delete. Its values can be used in fields through expressions, e.g. `{{input.id}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The deleted rows when `returnData` is `true`, otherwise `null` |
| `error` | `object` | Emitted when the request fails |

### Output Example (`returnData: true`)

```json
[
  { "id": 12, "name": "Ada Lovelace", "email": "ada@example.com" }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Delete a Row by ID

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "contacts",
  "filters": {
    "conditions": [{ "keyName": "id", "condition": "eq", "keyValue": "{{input.id}}" }]
  }
}
```

### Example: Delete Expired Sessions and Return Them

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "sessions",
  "matchType": "allFilters",
  "filters": {
    "conditions": [{ "keyName": "expires_at", "condition": "lt", "keyValue": "2026-12-01" }]
  },
  "returnData": true,
  "selectColumns": "id,user_id"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete a row with Supabase Delete
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Delete** deletes the rows of `contacts` whose `email` is `ada@example.com`, and returns them.
3. **Log** shows the deleted rows.

Set `host`, a key, and a table and value of your project before running it. The rows are deleted for good.

### Common Patterns

- **Cleanup:** Schedule → Supabase Delete (`expires_at` `lt` a date)
- **Archive then delete:** [Supabase Get All](/docs/supabase-get-all) → save elsewhere → Supabase Delete
- **On request:** Webhook → Supabase Delete (by `id` from the input)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `At least one filter condition must be defined`

**Cause:** `filters.conditions` is empty.

**Solution:** Add a condition that selects the rows to delete.

#### The output is `null` or an empty array

**Cause:** `returnData` is `false`, or no row matched. With the anon key, the table's policies may hide the rows.

**Solution:** Set `returnData: true` to see the deleted rows. Check the conditions, or use the service role key.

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
- [Supabase Read](/docs/supabase-read) - Get one row
- [Supabase Create](/docs/supabase-create) - Insert a row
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
