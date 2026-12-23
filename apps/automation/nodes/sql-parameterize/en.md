---
node_id: "sql-parameterize"
title: "SQL Parameterize"
description: "Turn an SQL query with named placeholders into a safe query and its list of values."
category: "Databases & Memory"
subcategory: "SQL Databases"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - sql
  - query
  - parameters
  - security
  - injection
related_nodes:
  - mysql-action
  - function
---

<!-- SECTION: header -->
# SQL Parameterize

> **Category:** Databases & Memory | **Subcategory:** SQL Databases | **Type:** Action Node

Prepare a safe SQL query: the values stay separate from the text of the query. The node works without any account or API key, and does not connect to a database.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Putting values directly inside an SQL text is dangerous: a value typed by a user can change the query. This is called SQL injection. This node avoids it. You write the query with names, such as `:city`, and give the values apart. The node returns the query with `?` marks and the values in the right order, ready for a database node.

| You write | The node returns |
|-----------|------------------|
| `WHERE city = :city AND age > :age` | `WHERE city = ? AND age > ?` with `["Rabat", 18]` |

### Key Features

- **Named placeholders:** `:city` is easier to read than `?`
- **Right order:** The values always follow the order of the query
- **A name used twice:** Its value is given twice
- **Values from the data:** Write `data.email` to read a field of the previous step

### Use Cases

- Search a database with a value from a form
- Insert the result of an API in a table
- Reuse the same query with other values

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **SQL Parameterize** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **SQL Parameterize** node and type `SELECT * FROM users WHERE city = :city` in **Query**.
3. In **Params**, type `city` and click **Add entry**, then type `"Rabat"` as its value and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows the query `SELECT * FROM users WHERE city = ?` and the parameters `["Rabat"]`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | An object written as JSON, for the values that start with `data.`. Leave it empty to use the result of the previous step |
| Query | `query` | `string` | ✅ Yes | — | The SQL text, with a placeholder for each value |
| Params | `params` | `object` | ✅ Yes | — | The value of each placeholder |

### Placeholders

| Style | Query | Names in Params |
|-------|-------|-----------------|
| Names | `city = :city AND age > :age` | `city`, `age` |
| Question marks | `city = ? AND age > ?` | `0` for the first mark, `1` for the second |

- A name has letters, digits and `_`, and does not start with a digit.
- Every name in the query must have a value in **Params**. A value that is not in the query is not used.
- A `:` inside quotes, in a comment, or in a cast such as `id::text` is not a placeholder.
- Placeholders are for values only. The name of a table or a column cannot be a placeholder.

### Values

Values are written as JSON:

| Value | Type it like this |
|-------|-------------------|
| A text | `"Rabat"` |
| A number | `18` |
| True or false | `true` |
| Nothing | `null` |
| A field of the data | `"data.user.email"` |

For a value that starts with `data.`, the node reads the field in **Data** first, then in the result of the previous step. When the field does not exist, the value is `null`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Its fields can be used in **Params** with `data.` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The query with `?` marks, and its values |
| `error` | `Error` | The query is empty, or a placeholder has no value |

### Output Structure

```json
{
  "query": "SELECT * FROM users WHERE city = ? AND age > ?",
  "parameters": ["Rabat", 18],
  "originalQuery": "SELECT * FROM users WHERE city = :city AND age > :age"
}
```

| Field | Description |
|-------|-------------|
| `query` | The query to send to the database |
| `parameters` | The values, in the order of the `?` marks |
| `originalQuery` | The query you typed |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search with Two Values

| Field | Value |
|-------|-------|
| Query | `SELECT * FROM users WHERE city = :city AND age > :age` |
| Params | `city`: `"Rabat"`, `age`: `18` |

Result: the query `SELECT * FROM users WHERE city = ? AND age > ?` and the parameters `["Rabat", 18]`.

---

### Example: Use a Value from the Previous Step

The previous step returns `{"user": {"id": 7}}`.

| Field | Value |
|-------|-------|
| Data | Empty |
| Query | `SELECT * FROM orders WHERE user_id = :id` |
| Params | `id`: `"data.user.id"` |

Result: the query `SELECT * FROM orders WHERE user_id = ?` and the parameters `[7]`.

---

### Example: Use the Same Value Twice

| Field | Value |
|-------|-------|
| Query | `SELECT * FROM users WHERE name = :q OR email = :q` |
| Params | `q`: `"jane"` |

Result: the query `SELECT * FROM users WHERE name = ? OR email = ?` and the parameters `["jane", "jane"]`.

---

### Example: Run the Query on MySQL

1. Connect **SQL Parameterize** to a **MySQL Action** node.
2. In **MySQL Action**, choose `Execute SQL query` in **Operation**.
3. Click **Expression** next to the query field. Under `outputs`, open **SQL Parameterize**, then `success`, and choose `query`.
4. Do the same for the values field, and choose `parameters`.
5. Tick **I understand this executes trusted SQL** and save.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Prepare a safe search query
```

Start the workflow, then click the **Manual Trigger**. The query and its values appear in the **Log** node.

### Common Patterns

- **Safe search:** a form or webhook → SQL Parameterize → MySQL Action
- **Save the result of an API:** HTTP Request → SQL Parameterize → MySQL Action

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### PostgreSQL refuses the `?` marks

**Cause:** PostgreSQL uses `$1`, `$2` instead of `?`.

**Solution:** Use the query with a database that accepts `?`, such as MySQL or SQLite, or write `$1`, `$2` directly in the PostgreSQL node.

#### A value is `null`

**Cause:** The path after `data.` does not exist in the data.

**Solution:** Check the path. For `{"user": {"id": 7}}`, the path is `data.user.id`.

#### The table name is refused by the database

**Cause:** A table or column name was given as a placeholder.

**Solution:** Write the name directly in the query.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `No value for :name in Params` | A placeholder of the query has no value | Add it in **Params**, with the same spelling and without the `:` |
| `query: String is required` | **Query** is empty | Type the SQL query |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [MySQL Action](/docs/mysql-action) - Run the query on a MySQL database
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
