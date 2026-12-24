---
node_id: "supabase-upsert"
title: "Supabase Upsert"
description: "Insert a row in a Supabase table, or update it when it already exists"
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
  - upsert
  - action
related_nodes:
  - supabase
  - supabase-update
  - supabase-create
---

<!-- SECTION: header -->
# Supabase Upsert

> **Category:** Data | **Type:** Action Node

Insert a row in a [Supabase](https://supabase.com) table, or update it if it already exists.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Upsert** node writes one row. If no row has the same key, it inserts it. If a row has the same primary key, or the same value in the column set in `onConflict`, it updates that row instead. By default it returns the written row.

### Key Features

- **Insert or update in one step:** no need to read the row first
- **Conflict column:** match on the primary key or on any unique column, e.g. `email`
- **Ignore duplicates:** keep the existing row instead of updating it
- **Two ways to set values:** configuration or incoming data
- **Custom schemas:** write tables outside `public`

### Use Cases

- Sync contacts from a CRM, keyed by email
- Keep one row per day or per product up to date
- Import records that may already exist
- Save the latest state of an external object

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

### Values

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `dataToSend` | `enum` | ❌ No | `defineBelow` | `defineBelow`: use `fieldsUi`. `autoMapInputData`: use the keys of the incoming data as columns |
| `fieldsUi.fieldValues` | `array` | ❌ No | `[]` | With `defineBelow`: list of `{ "fieldId": "<column>", "fieldValue": "<value>" }` |
| `inputsToIgnore` | `string` | ❌ No | `""` | With `autoMapInputData`: input keys to skip, separated by commas, e.g. `id,createdAt` |

### Conflict Handling

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `onConflict` | `string` | ❌ No | `""` | Column (or columns, separated by commas) that identifies an existing row, e.g. `email`. Empty uses the primary key |
| `ignoreDuplicates` | `boolean` | ❌ No | `false` | `true`: when the row exists, keep it unchanged instead of updating it |

The `onConflict` columns need a unique constraint or index, and the values must include them.

### Returned Data

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `returnData` | `boolean` | ❌ No | `true` | Return the written row |
| `selectColumns` | `string` | ❌ No | `""` | Columns to return, separated by commas, e.g. `id,name,email`. Empty returns every column |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the upsert. With `dataToSend: autoMapInputData`, its keys are the columns to write |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | The inserted or updated row in an array, or `null` when `returnData` is `false` |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
[
  { "id": 12, "email": "ada@example.com", "name": "Ada Lovelace", "plan": "pro" }
]
```

With `ignoreDuplicates: true`, an existing row is not returned.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Upsert a Contact by Email

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "contacts",
  "fieldsUi": {
    "fieldValues": [
      { "fieldId": "email", "fieldValue": "ada@example.com" },
      { "fieldId": "plan", "fieldValue": "pro" }
    ]
  },
  "onConflict": "email"
}
```

### Example: Upsert the Incoming Data by ID

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "products",
  "dataToSend": "autoMapInputData"
}
```

### Example: Insert Only New Rows

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "tableId": "subscribers",
  "fieldsUi": { "fieldValues": [{ "fieldId": "email", "fieldValue": "{{input.email}}" }] },
  "onConflict": "email",
  "ignoreDuplicates": true
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Insert or update a row with Supabase Upsert
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Upsert** writes the contact `ada@example.com` with plan `pro`: it inserts it, or updates the row that has this email.
3. **Log** shows the written row.

Set `host`, a key, and a table of your project with a unique `email` column and a `plan` column before running it.

### Common Patterns

- **CRM sync:** CRM trigger → Supabase Upsert (`onConflict: email`)
- **Daily stats:** Schedule → compute → Supabase Upsert (`onConflict: day`)
- **Import:** read a file → Loop → Supabase Upsert

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase error: there is no unique or exclusion constraint matching the ON CONFLICT specification`

**Cause:** The `onConflict` column has no unique constraint.

**Solution:** Add one, e.g. `alter table contacts add constraint contacts_email_key unique (email);`, or leave `onConflict` empty to use the primary key.

#### `Supabase error: null value in column "id" violates not-null constraint`

**Cause:** The values miss a required column, often the key.

**Solution:** Include the key columns in the values, or give the column a default.

#### `Supabase error: new row violates row-level security policy`

**Cause:** With the anon key, the table's policies do not allow the insert or update.

**Solution:** Add insert and update policies, or use the service role key.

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

- [Supabase Update](/docs/supabase-update) - Update rows
- [Supabase Create](/docs/supabase-create) - Insert a row
- [Supabase Read](/docs/supabase-read) - Get one row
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
