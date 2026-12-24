---
node_id: "supabase-update"
title: "Supabase Update"
description: "Update the rows of a Supabase table that match filter conditions"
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
  - update
  - action
related_nodes:
  - supabase
  - supabase-upsert
  - supabase-read
---

<!-- SECTION: header -->
# Supabase Update

> **Category:** Data | **Type:** Action Node

Update rows in a [Supabase](https://supabase.com) table.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Update** node changes the columns you choose in every row that matches the filter conditions. The new values come from the configuration, or from the keys of the incoming data. By default it returns the updated rows.

### Key Features

- **Filter conditions:** match any or all conditions
- **Safe by default:** at least one condition is required
- **Two ways to set values:** list the columns in the configuration, or map the incoming data's keys to columns
- **Updated rows in the output:** all columns or a list
- **Custom schemas:** update tables outside `public`

### Use Cases

- Mark an order as shipped
- Update a contact with data from a form or a CRM
- Set a status after a workflow step
- Change many rows at once, e.g. close old tickets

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

### Rows to Update

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `filterType` | `enum` | ❌ No | `manual` | Keep `manual`: rows are chosen with `filters.conditions` |
| `matchType` | `enum` | ❌ No | `anyFilter` | `anyFilter`: update a row if one condition is true. `allFilters`: every condition must be true |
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

### New Values

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `dataToSend` | `enum` | ❌ No | `defineBelow` | `defineBelow`: use `fieldsUi`. `autoMapInputData`: use the keys of the incoming data as columns |
| `fieldsUi.fieldValues` | `array` | ❌ No | `[]` | With `defineBelow`: list of `{ "fieldId": "<column>", "fieldValue": "<value>" }` |
| `inputsToIgnore` | `string` | ❌ No | `""` | With `autoMapInputData`: input keys to skip, separated by commas, e.g. `id,createdAt` |

Only the columns you list change. With `autoMapInputData`, the input `{ "status": "shipped" }` sets `status` on every matching row.

### Returned Data

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `returnData` | `boolean` | ❌ No | `true` | Return the updated rows |
| `selectColumns` | `string` | ❌ No | `""` | Columns to return, separated by commas, e.g. `id,name,email`. Empty returns every column |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the update. With `dataToSend: autoMapInputData`, its keys are the columns to change |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The updated rows, or `null` when `returnData` is `false`. An empty array when no row matched |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
[
  { "id": 1042, "status": "shipped", "shipped_at": "2026-12-24T09:30:00.000Z" }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Mark an Order as Shipped

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "orders",
  "filters": {
    "conditions": [{ "keyName": "id", "condition": "eq", "keyValue": "{{input.orderId}}" }]
  },
  "fieldsUi": {
    "fieldValues": [{ "fieldId": "status", "fieldValue": "shipped" }]
  }
}
```

### Example: Update a Contact from the Input

The input `{ "email": "ada@example.com", "phone": "+33 6 12 34 56 78", "company": "Fusion" }` updates `phone` and `company` of the contact with that email.

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "contacts",
  "matchType": "allFilters",
  "filters": {
    "conditions": [{ "keyName": "email", "condition": "eq", "keyValue": "{{input.email}}" }]
  },
  "dataToSend": "autoMapInputData",
  "inputsToIgnore": "email"
}
```

### Example: Close Old Tickets

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "tickets",
  "matchType": "allFilters",
  "filters": {
    "conditions": [
      { "keyName": "status", "condition": "eq", "keyValue": "pending" },
      { "keyName": "updated_at", "condition": "lt", "keyValue": "2026-11-01" }
    ]
  },
  "fieldsUi": { "fieldValues": [{ "fieldId": "status", "fieldValue": "closed" }] },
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
title: Update a row with Supabase Update
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Update** sets `status` to `active` for the contact with email `ada@example.com`.
3. **Log** shows the updated row.

Set `host`, a key, and a table of your project with `email` and `status` columns before running it.

### Common Patterns

- **Status change:** Webhook (payment received) → Supabase Update (`status` = `paid`)
- **Sync from a CRM:** CRM trigger → Supabase Update (`autoMapInputData`, filter on the email)
- **Insert or update:** use [Supabase Upsert](/docs/supabase-upsert) when the row may not exist yet

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `At least one filter condition must be defined`

**Cause:** `filters.conditions` is empty.

**Solution:** Add a condition that selects the rows to update.

#### The output is an empty array

**Cause:** No row matched the conditions, or, with the anon key, the table's policies hide the rows.

**Solution:** Check the conditions and `matchType`. With the anon key, add an update policy, or use the service role key.

#### `Supabase error: relation "public.xyz" does not exist`

**Cause:** The table name or schema is wrong.

**Solution:** Check `tableId`. For a table outside `public`, set `useCustomSchema: true` and `schema`, and expose the schema in the API settings.

#### `Supabase error: column ... does not exist`

**Cause:** A column name in the configuration or the input is not a column of the table.

**Solution:** Fix the column name, or add the input key to `inputsToIgnore`.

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

- [Supabase Upsert](/docs/supabase-upsert) - Insert or update a row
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
