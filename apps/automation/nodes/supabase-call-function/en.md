---
node_id: "supabase-call-function"
title: "Supabase Call Function"
description: "Call a Postgres function (RPC) in a Supabase project and return its result"
category: "data"
subcategory: "databases"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - supabase
  - postgres
  - rpc
  - function
  - action
related_nodes:
  - supabase
  - supabase-auth
---

<!-- SECTION: header -->
# Supabase Call Function

> **Category:** Data | **Type:** Action Node

Call a Postgres function of a [Supabase](https://supabase.com) project and get its result.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Supabase Call Function** node runs a Postgres function through Supabase's RPC endpoint (`/rest/v1/rpc/<functionName>`). The function's arguments come from the `parameters` field, or from the incoming data when `parameters` is empty. The function's return value is sent on `success`.

### Key Features

- **Any Postgres function:** run logic that lives in the database, such as reports, counters or multi-table changes
- **Arguments from JSON or from the input:** set them in `parameters`, or let the incoming data supply them
- **Anon or service role key:** respect Row Level Security with the anon key, or bypass it with the service role key
- **Custom schemas:** call functions outside the `public` schema

### Use Cases

- Run a database function that computes statistics or totals
- Do several inserts and updates in one transaction
- Search with a function that wraps full-text or vector queries
- Reuse business rules already written in SQL

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | ✅ Yes | — | Project URL, e.g. `https://abcdefghijkl.supabase.co` |
| `serviceRole` | `string` | One of the two keys | `""` | Service role key of the project |
| `anonKey` | `string` | One of the two keys | `""` | Anon (public) key of the project. Used first when both keys are set |
| `useCustomSchema` | `boolean` | ❌ No | `false` | Call a function in a schema other than `public` |
| `schema` | `string` | ❌ No | `public` | Name of the schema, used when `useCustomSchema` is `true` |
| `functionName` | `string` | ✅ Yes | — | Name of the Postgres function, e.g. `get_order_total` |
| `parameters` | `string` | ❌ No | `""` | Arguments as a JSON object, e.g. `{"order_id": 1042}` |

Find the project URL and keys in the Supabase dashboard under **Project Settings → API**. With the anon key, the function runs with the `anon` role and its grants; with the service role key, it bypasses Row Level Security.

### Function Arguments

| `parameters` | Arguments sent |
|--------------|----------------|
| JSON object, e.g. `{"order_id": 1042}` | That object |
| Empty | The incoming data, e.g. the input `{ "order_id": 1042 }` |

The keys must match the names of the function's arguments. A function with no arguments needs no `parameters`.

### Creating a Function

Create functions in the **SQL Editor** of the Supabase dashboard, for example:

```sql
create or replace function get_order_total(order_id bigint)
returns numeric
language sql
as $$
  select sum(quantity * unit_price)
  from order_items
  where order_items.order_id = get_order_total.order_id;
$$;
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the call. When `parameters` is empty, it is used as the function's arguments |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | Return value of the function: a value, an object, or an array of rows |
| `error` | `object` | Emitted when the call fails |

### Output Examples

A function that `returns numeric`:

```json
248.5
```

A function that `returns setof orders`:

```json
[
  { "id": 1042, "customer_id": 7, "status": "shipped" },
  { "id": 1043, "customer_id": 7, "status": "pending" }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Call a Function with Fixed Arguments

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "functionName": "get_order_total",
  "parameters": "{\"order_id\": 1042}"
}
```

### Example: Use the Input as Arguments

With `parameters` empty, the input `{ "customer_id": 7 }` is sent to the function.

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "anonKey": "your-anon-key",
  "functionName": "orders_of_customer"
}
```

### Example: Function in a Custom Schema

```json
{
  "host": "https://abcdefghijkl.supabase.co",
  "serviceRole": "your-service-role-key",
  "useCustomSchema": true,
  "schema": "reporting",
  "functionName": "monthly_revenue",
  "parameters": "{\"month\": \"2026-12\"}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Call a Supabase Postgres function
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Supabase Call Function** calls `hello_world` with `{"name": "Fusion"}`.
3. **Log** shows the function's return value.

Set `host` and a key, and create the function in your project first:

```sql
create or replace function hello_world(name text)
returns text
language sql
as $$ select 'Hello, ' || name || '!'; $$;
```

### Common Patterns

- **Report:** Schedule → Supabase Call Function (`monthly_revenue`) → Slack
- **Transaction:** Webhook → Supabase Call Function (function that writes several tables)
- **Search:** Webhook → Supabase Call Function (`search_documents` with the query) → response

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Supabase serviceRole or anonKey is required`

**Cause:** Both keys are empty.

**Solution:** Set `anonKey` or `serviceRole`.

#### `Failed to call function: Supabase error: Could not find the function public.xyz(...) in the schema cache`

**Cause:** The function name, its argument names or its schema do not match.

**Solution:** Check `functionName` and that the keys of `parameters` match the argument names. For another schema, set `useCustomSchema` and `schema`, and expose the schema in **Project Settings → API**. After creating a function, wait a few seconds for the API to reload.

#### `Failed to call function: Supabase error: permission denied for function xyz`

**Cause:** The role of the key cannot execute the function.

**Solution:** Use the service role key, or run `grant execute on function xyz to anon, authenticated;`.

#### `Failed to call function: Supabase error: Invalid API key`

**Cause:** The key is wrong or belongs to another project.

**Solution:** Copy the key from the same project as `host`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Supabase](/docs/supabase) - Create, read, update and delete table rows
- [Supabase Auth](/docs/supabase-auth) - Sign users in and up with Supabase
- [PostgreSQL Action](/docs/postgres-action) - Query a Postgres database directly
- [Supabase database functions](https://supabase.com/docs/guides/database/functions) - Writing Postgres functions

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
