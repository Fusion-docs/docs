---
node_id: "azure-sql-bulk-insert"
title: "Azure SQL Bulk Insert"
description: "Insert many rows into an Azure SQL table in one bulk operation."
category: "integrations"
subcategory: "azure"
version: "1.2.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - sql
  - bulk-insert
  - database
related_nodes:
  - azure-sql-query
  - azure-sql-schema-manage
---

<!-- SECTION: header -->
# Azure SQL Bulk Insert

> **Category:** Integrations | **Type:** Action Node

Insert rows into an [Azure SQL](https://azure.microsoft.com/products/azure-sql/database) table with one bulk operation.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Azure SQL Bulk Insert** node connects with a connection string and sends the rows in one bulk load (`BULK INSERT` through the TDS protocol). This is much faster than one `INSERT` per row. The table must already exist.

### Key Features

- **Bulk load:** all rows in one operation
- **Typed columns:** `VarChar`, `NVarChar`, `Int`, `BigInt`, `Bit`, `Float`, `DateTime`, `Date`, `UniqueIdentifier`, `SmallInt`, `TinyInt`, `Real`, `Money`, `VarBinary`
- **Safe names:** table and column names are checked before use
- **keepNulls:** keep empty values instead of column defaults

### Use Cases

- Load a list of tags or codes into a lookup table
- Store values collected by a workflow
- Fill a staging table before a SQL process

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `connectionString` | `string` | ✅ Yes | — | Connection string of the database |
| `tableName` | `string` | ✅ Yes | — | Existing table, e.g. `dbo.Tags` |
| `tableColumns` | `array` | ✅ Yes | — | Columns of the table, in order (see below) |
| `rows` | `array` | ✅ Yes | — | Rows to insert: list of `{ "key": "<column>", "value": "<value>" }` |
| `keepNulls` | `boolean` | ❌ No | `false` | Keep empty values instead of the column defaults |

#### `tableColumns`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | ✅ Yes | Column name |
| `type` | `enum` | ✅ Yes | SQL type (see the list above) |
| `length` | `number` | ❌ No | Length for `VarChar`, `NVarChar`, `VarBinary` |
| `precision` / `scale` | `number` | ❌ No | For `Float`, `Real`, `Money` |
| `nullable` | `boolean` | ❌ No | The column accepts empty values (default `false`) |

#### How `rows` Is Read

Each entry of `rows` adds one row. Its `value` is written in the columns listed in `tableColumns`. The node is made for one-column loads, such as a list of codes.

### Connection String

Azure portal → your SQL database → **Connection strings** → **ADO.NET**, then put your password in it:

```
Server=tcp:my-server.database.windows.net,1433;Initial Catalog=mydb;User ID=myuser;Password=…;Encrypt=True;
```

Allow the Fusion server's IP address in the server's **Networking** settings.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Number of rows inserted |
| `error` | `object` | Emitted when the connection or the insert fails |

### Output Example

```json
{
  "rowsAffected": 3
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Load Three Tags

Table: `CREATE TABLE dbo.Tags (Name NVARCHAR(50) NOT NULL)`

```json
{
  "connectionString": "",
  "tableName": "dbo.Tags",
  "tableColumns": [
    { "name": "Name", "type": "NVarChar", "length": 50, "nullable": false }
  ],
  "rows": [
    { "key": "Name", "value": "urgent" },
    { "key": "Name", "value": "billing" },
    { "key": "Name", "value": "support" }
  ]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Bulk insert into Azure SQL
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Azure SQL Bulk Insert** inserts three tags into `dbo.Tags`.
3. **Log** shows `rowsAffected`.

Create the table, set the connection string, then run the workflow.

### Common Patterns

- **Schema Manage → Bulk Insert**: create the table, then fill it
- **Bulk Insert → SQL Query**: check the loaded rows

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Login failed for user`

**Cause:** Wrong user or password in the connection string.

**Solution:** Copy the connection string again from the portal and check the password.

#### `Cannot open server … requested by the login. Client with IP address … is not allowed`

**Cause:** The firewall of the server blocks the Fusion server.

**Solution:** Add its IP in **Networking** → **Firewall rules**.

#### `Invalid object name`

**Cause:** The table does not exist.

**Solution:** Create it first, for example with [Azure SQL Schema Manage](/docs/azure-sql-schema-manage).

#### Error about a column type or length

**Cause:** `tableColumns` does not match the table.

**Solution:** Use the same names, types and lengths as the table.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Azure SQL Query](/docs/azure-sql-query) - Run SQL queries
- [Azure SQL Schema Manage](/docs/azure-sql-schema-manage) - Create and change tables
- [Azure SQL Stored Procedure](/docs/azure-sql-stored-procedure) - Run stored procedures

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-11 | Initial release |
| 1.1.0 | 2026-08-05 | Updated parameters |
| 1.2.0 | 2026-12-25 | Full documentation and example workflow |

<!-- /SECTION: changelog -->
