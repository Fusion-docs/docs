---
node_id: "azure-sql-backup-restore"
title: "Azure SQL Backup / Restore"
description: "Create restore points and restore Azure SQL databases or long-term backups."
category: "integrations"
subcategory: "azure"
version: "1.1.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - sql
  - backup
  - restore
  - database
related_nodes:
  - azure-sql-database-admin
  - azure-sql-query
---

<!-- SECTION: header -->
# Azure SQL Backup / Restore

> **Category:** Integrations | **Type:** Action Node

Create restore points and restore [Azure SQL](https://azure.microsoft.com/products/azure-sql/database) databases.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Azure SQL Backup / Restore** node uses the Azure SQL management API with a service principal. It waits until Azure finishes the job, then returns the result.

Choose an `action`:

- `createRestorePoint`: create a named restore point. User restore points exist for dedicated SQL pools (formerly SQL Data Warehouse).
- `restoreDatabase`: create a new database from a backup of `databaseName`, for example its state at a given time.
- `restoreLongTermBackup`: use a long-term retention (LTR) backup.

### Key Features

- **Waits for the end** of the Azure job
- **Point-in-time restore** to a new database
- **Edition and size** of the restored database
- **Long-term backups**

### Use Cases

- Create a restore point before a big data load
- Restore yesterday's state of a database to check data
- Create a test copy from a backup

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `subscriptionId` | `string` | ✅ Yes | — | Azure subscription ID |
| `credentials.tenantId` | `string` | ✅ Yes | — | Directory (tenant) ID of the Entra app |
| `credentials.clientId` | `string` | ✅ Yes | — | Application (client) ID |
| `credentials.clientSecret` | `string` | ✅ Yes | — | Client secret |
| `resourceGroupName` | `string` | ✅ Yes | — | Resource group of the source server |
| `serverName` | `string` | ✅ Yes | — | Source server, without `.database.windows.net` |
| `databaseName` | `string` | ✅ Yes | — | Source database |
| `action` | `enum` | ✅ Yes | — | `createRestorePoint`, `restoreDatabase` or `restoreLongTermBackup` |
| `restorePointLabel` | `string` | ❌ No | `restore-<timestamp>` | `createRestorePoint`: name of the restore point |
| `restoreOptions` | `object` | ✅ Yes* | — | `restoreDatabase`: see below |
| `longTermRetention` | `object` | ✅ Yes* | — | `restoreLongTermBackup`: see below |

\* Only for the action that uses it.

#### `restoreOptions`

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `targetServerName` | `string` | ✅ Yes | — | Server of the new database |
| `targetDatabaseName` | `string` | ✅ Yes | — | Name of the new database |
| `createMode` | `enum` | ❌ No | `PointInTimeRestore` | `PointInTimeRestore`, `Recovery`, `Restore` or `RestoreLongTermRetentionBackup` |
| `restorePointInTime` | `datetime` | ❌ No | — | Moment to restore to, e.g. `2026-12-24T08:00:00Z` |
| `edition` | `string` | ❌ No | — | e.g. `Standard`, `Premium` |
| `serviceObjectiveName` | `string` | ❌ No | — | Size, e.g. `S1`, `P2` |
| `elasticPoolId` | `string` | ❌ No | — | Resource ID of an elastic pool |

#### `longTermRetention`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `locationName` | `string` | ✅ Yes | Region of the backup, e.g. `westeurope` |
| `longTermRetentionServerName` | `string` | ✅ Yes | Server the backup was taken on |
| `longTermRetentionDatabaseName` | `string` | ✅ Yes | Database the backup was taken of |
| `longTermRetentionBackupName` | `string` | ✅ Yes | Name of the backup |
| `targetResourceGroupName` | `string` | ✅ Yes | Resource group to restore into |
| `targetServerName` | `string` | ✅ Yes | Target server |
| `targetDatabaseName` | `string` | ✅ Yes | Name of the new database |

### Credentials

The node signs in with a Microsoft Entra app (service principal):

1. Azure portal → **Microsoft Entra ID** → **App registrations** → **New registration**.
2. Copy the **Application (client) ID** and the **Directory (tenant) ID**.
3. **Certificates & secrets** → **New client secret**, copy the value.
4. On the SQL server (or its resource group): **Access control (IAM)** → **Add role assignment** → **SQL DB Contributor** (or **Contributor**) for the app.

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
| `success` | `object` | Result of the action |
| `error` | `object` | Emitted when Azure refuses the request or the job fails |

### Output Example (`createRestorePoint`)

```json
{
  "restorePointLabel": "before-import",
  "restorePointId": "/subscriptions/…/databases/sales-dw/restorePoints/133795728000000000"
}
```

`restoreDatabase` returns the new database (`id`, `name`, `location`, `sku`, `status`…).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Restore Point Before an Import

```json
{
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "credentials": { "tenantId": "", "clientId": "", "clientSecret": "" },
  "resourceGroupName": "data-rg",
  "serverName": "sales-sql",
  "databaseName": "sales-dw",
  "action": "createRestorePoint",
  "restorePointLabel": "before-import"
}
```

### Example: Restore Yesterday's State to a New Database

```json
{
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "credentials": { "tenantId": "", "clientId": "", "clientSecret": "" },
  "resourceGroupName": "data-rg",
  "serverName": "sales-sql",
  "databaseName": "sales",
  "action": "restoreDatabase",
  "restoreOptions": {
    "targetServerName": "sales-sql",
    "targetDatabaseName": "sales-restored",
    "createMode": "PointInTimeRestore",
    "restorePointInTime": "2026-12-24T08:00:00Z"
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
title: Azure SQL restore point
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Azure SQL Backup / Restore** creates the restore point `before-import` and waits for Azure.
3. **Log** shows the label and the ID of the restore point.

Set the subscription, the app credentials and the database, then run the workflow.

### Common Patterns

- **Backup / Restore (createRestorePoint) → Bulk Insert**: safe point before a load
- **Backup / Restore (restoreDatabase) → SQL Query**: check the restored data

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `AADSTS7000215: Invalid client secret`

**Cause:** Wrong or expired client secret.

**Solution:** Create a new secret in **Certificates & secrets**.

#### `AuthorizationFailed`

**Cause:** The app has no role on the server.

**Solution:** Give it **SQL DB Contributor** on the server or resource group.

#### `restorePointInTime` refused

**Cause:** The time is outside the retention period (7 days by default), or in the future.

**Solution:** Pick a time inside the retention period, in UTC.

#### The run takes a long time

**Cause:** A restore can take several minutes to hours, depending on the size of the database.

**Solution:** This is normal: the node waits for the end of the job.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Azure SQL Database Admin](/docs/azure-sql-database-admin) - Create, list and delete databases
- [Azure SQL Query](/docs/azure-sql-query) - Run SQL queries
- [Azure SQL Bulk Insert](/docs/azure-sql-bulk-insert) - Insert many rows

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-11 | Initial release |
| 1.1.0 | 2026-12-25 | Full documentation and example workflow |

<!-- /SECTION: changelog -->
