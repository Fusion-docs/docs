---
node_id: "azure-maria-db"
title: "Azure MariaDB"
description: "Manage Azure Database for MariaDB servers and read their databases."
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - mariadb
  - database
  - management
related_nodes:
  - azure-sql-database-admin
  - azure-active-directory
---

<!-- SECTION: header -->
# Azure MariaDB

> **Category:** Integrations | **Type:** Action Node

Manage [Azure Database for MariaDB](https://learn.microsoft.com/azure/mariadb/) servers through the Azure Resource Manager API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Azure MariaDB** node calls the Azure Resource Manager API (`Microsoft.DBforMariaDB/servers`). It manages the servers and reads their databases. It does not run SQL queries.

> **Note:** Microsoft has retired Azure Database for MariaDB (retirement date: 19 September 2025). New servers cannot be created. Microsoft recommends moving to Azure Database for MySQL - Flexible Server.

### Key Features

- **listServers:** all MariaDB servers of the subscription
- **getServer:** details of one server
- **createOrUpdateServer:** create a server or change its settings
- **deleteServer:** delete a server
- **listDatabases / getDatabase:** databases of a server

### Use Cases

- Inventory the MariaDB servers before a migration
- List the databases to move to MySQL
- Delete old servers

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessToken` | `string` | ✅ Yes | — | Azure Resource Manager access token |
| `subscriptionId` | `string` | ✅ Yes | — | Azure subscription ID |
| `apiVersion` | `string` | ❌ No | `2018-06-01` | API version of `Microsoft.DBforMariaDB` |
| `operation` | `enum` | ✅ Yes | `listServers` | `listServers`, `getServer`, `createOrUpdateServer`, `deleteServer`, `listDatabases` or `getDatabase` |
| `resourceGroupName` | `string` | ✅ Yes* | — | Resource group of the server |
| `serverName` | `string` | ✅ Yes* | — | Name of the server |
| `serverData` | `object` | ✅ Yes* | — | `createOrUpdateServer`: body of the server, as in the Azure REST API |
| `databaseName` | `string` | ✅ Yes* | — | `getDatabase`: name of the database |

\* Only for the operations that use it.

### Get an Access Token

The node takes an Azure Resource Manager token (`https://management.azure.com`). With the Azure CLI:

```bash
az login
az account get-access-token --resource https://management.azure.com --query accessToken -o tsv
```

The token is valid for about one hour. The account needs a role on the subscription, such as **Reader** to read and **Contributor** to create or delete.

To find the subscription ID: Azure portal → **Subscriptions**.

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
| `success` | `object` | Response of the Azure API |
| `error` | `object` | `Azure MariaDB API error (<status>): <text>` |

### Output Example (`listDatabases`)

```json
{
  "value": [
    {
      "id": "/subscriptions/…/servers/shop-mariadb/databases/shop",
      "name": "shop",
      "type": "Microsoft.DBforMariaDB/servers/databases",
      "properties": { "charset": "utf8", "collation": "utf8_general_ci" }
    }
  ]
}
```

`deleteServer` returns `{ "success": true }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List the Databases of a Server

```json
{
  "accessToken": "",
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "operation": "listDatabases",
  "resourceGroupName": "shop-rg",
  "serverName": "shop-mariadb"
}
```

### Example: Read One Server

```json
{
  "accessToken": "",
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "operation": "getServer",
  "resourceGroupName": "shop-rg",
  "serverName": "shop-mariadb"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Azure MariaDB servers
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Azure MariaDB** lists the MariaDB servers of the subscription.
3. **Log** shows the servers.

Set the access token and the subscription ID, then run the workflow.

### Common Patterns

- **listServers → listDatabases**: full inventory before a migration

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `(401): Unauthorized`

**Cause:** The token is missing, wrong or expired (after about one hour).

**Solution:** Get a new token with `az account get-access-token`.

#### `(403): Forbidden`

**Cause:** The account has no role that allows this action on the subscription or resource group.

**Solution:** Give it **Reader** (read) or **Contributor** (create, delete) in **Access control (IAM)**.

#### `(404): Not Found`

**Cause:** Wrong subscription ID, resource group or name.

**Solution:** Check the names in the Azure portal. They are case-insensitive but must exist.

#### `value` is empty

**Cause:** The subscription has no MariaDB server. The service is retired, so most subscriptions have none left.

**Solution:** Check the subscription ID.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Azure SQL Database Admin](/docs/azure-sql-database-admin) - Manage Azure SQL databases
- [Azure Active Directory](/docs/azure-active-directory) - Manage users and groups in Microsoft Entra ID

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
