---
node_id: "powerbi"
title: "Power BI"
description: "Query datasets with DAX, push rows, refresh data, and read or export reports and dashboards in Microsoft Power BI."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - power-bi
  - microsoft
  - analytics
  - dax
  - reports
related_nodes:
  - microsoft-excel
  - metabase
  - google-big-query
---

<!-- SECTION: overview -->
# Power BI

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Connect your workflows to **Microsoft Power BI**: query a dataset with **DAX**, push rows to a table in real time, refresh data, and read or export reports and dashboards. Pick a **Resource** and an **Operation**; only their fields are shown.

### Use Cases

- **Live dashboards:** Push each new sale or sensor value to a Power BI table.
- **Automatic reports:** Query a dataset every morning and send the result by email.
- **Data refresh:** Refresh a dataset as soon as the source file is ready, then check the history.
- **AI agents:** Let an agent answer questions from your Power BI data.

### Resources and Operations

| Resource | Operations |
|----------|------------|
| `dataset` | `getAll` (default), `get`, `create`, `delete`, `executeQuery`, `refresh`, `getRefreshHistory` |
| `table` | `getAll`, `addRows`, `deleteRows` |
| `report` | `getAll`, `get`, `getPages`, `export` |
| `dashboard` | `getAll`, `get`, `getTiles`, `create` |
| `workspace` | `getAll`, `get` |
| `dataflow` | `getAll`, `get`, `getDatasources`, `getTransactions`, `refresh` |
| `gateway` | `getAll`, `get`, `getDatasources`, `getDatasource`, `getDatasourceStatus`, `getDatasourceUsers` |
| `admin` | `startScan`, `getScanStatus`, `getScanResult` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authentication` | `enum` | Yes | `accessToken` (default) or `servicePrincipal`. |
| `accessToken` | `string` | With `accessToken` | Microsoft Entra token for Power BI. It expires after about one hour. |
| `tenantId`, `clientId`, `clientSecret` | `string` | With `servicePrincipal` | Values of a Microsoft Entra application. The node gets and renews its tokens itself. |

**Access token, for a quick test.** In PowerShell, with a work or school account:

```powershell
Install-Module MicrosoftPowerBIMgmt.Profile -Scope CurrentUser
Connect-PowerBIServiceAccount
Get-PowerBIAccessToken -AsString | Set-Clipboard
```

**Service principal, for scheduled workflows:**

1. In the Azure portal, create an application in **Microsoft Entra ID → App registrations**, then a secret in **Certificates & secrets**.
2. Ask a Fabric administrator to allow service principals to use the Power BI APIs, in the tenant settings.
3. In Power BI, open the workspace, then **Manage access**, and add the application as Member or Contributor.

> A service principal cannot use **My workspace**: `workspaceId` is then required.

### Operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | One of the resources above (default `dataset`). |
| `<resource>Operation` | `enum` | Yes | Operation of the resource, e.g. `datasetOperation`, `tableOperation`. |
| `workspaceId` | `string` | See description | Shared workspace. Empty: **My workspace**. Required for workspace `get`, for `dataflow` and with a service principal. |

### Dataset

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `datasetId` | all but getAll, create | Yes | Dataset, from `getAll`. |
| `name` | create | Yes | Name of the new push dataset. |
| `tablesJson` | create | Yes | List of tables with their columns. Types: `Int64`, `Double`, `Decimal`, `Boolean`, `DateTime`, `String`. |
| `retentionPolicy` | create | No | `none` (default) keeps the rows. `basicFIFO` removes the oldest rows above 200,000. |
| `daxQuery` | executeQuery | Yes | One DAX query, e.g. `EVALUATE TOPN(10, 'Sales')`. |
| `includeNulls` | executeQuery | No | On (default): also return the columns without a value. |
| `impersonatedUserName` | executeQuery | No | Email of a user, for a dataset with row-level security. |
| `notifyOption` | refresh | No | `NoNotification` (default), `MailOnFailure` or `MailOnCompletion`. |
| `limit` | getRefreshHistory | No | Number of refreshes to return. |

### Table

These operations only work on **push datasets**, created by dataset → `create`.

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `datasetId` | all | Yes | Push dataset. |
| `tableName` | addRows, deleteRows | Yes | Name of the table. `deleteRows` removes **all** its rows. |
| `rowsJson` | addRows | Yes | One object, or a list of objects, with the column names. The node sends them in groups of 10,000. |

### Report and Dashboard

| Parameter | Operation | Required | Description |
|-----------|-----------|----------|-------------|
| `reportId` | report get, getPages, export | Yes | Report, from `getAll`. |
| `exportFormat` | report export | No | `PDF` (default), `PPTX`, `PNG`. `XLSX`, `DOCX`, `CSV`, `XML` and `MHTML` are for paginated reports. |
| `pageNames` | report export | No | Internal names from `getPages`, separated by commas. Empty: the whole report. |
| `exportConfigJson` | report export | No | Other options of the Power BI export, in JSON. |
| `waitForResult` | report export | No | On (default): wait for the file, 10 minutes at most, and return it in base64. |
| `dashboardId` | dashboard get, getTiles | Yes | Dashboard, from `getAll`. |
| `name` | dashboard create | Yes | Name of the new dashboard. |

> `export` needs a workspace with a Premium, Embedded or Fabric capacity.

### Workspace, Dataflow, Gateway, Admin

| Parameter | Used by | Required | Description |
|-----------|---------|----------|-------------|
| `filter`, `limit` | workspace getAll | No | OData filter, e.g. `contains(name,'sales')`, and number of results. |
| `dataflowId` | dataflow, all but getAll | Yes | Dataflow. `refresh` also takes `notifyOption`. |
| `gatewayId` | gateway, all but getAll | Yes | Gateway of which you are an administrator. |
| `datasourceId` | gateway getDatasource, getDatasourceStatus, getDatasourceUsers | Yes | Data source of the gateway. |
| `workspaceIds` | admin startScan | Yes | 1 to 100 workspaces, separated by commas. |
| `scanDetails` | admin startScan | No | On (default): also read the lineage, the data sources, the tables and the expressions. |
| `scanId` | admin getScanStatus, getScanResult | Yes | ID given by `startScan`. |

> `admin` is for Fabric administrators.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, resource, operation, count?, data }`. `count` is the number of results of a list or a query. |
| `error` | `Error` | Missing field, or the Power BI error, e.g. `Power BI error (404): ...`. |

#### dataset → executeQuery

```json
{
  "success": true,
  "resource": "dataset",
  "operation": "executeQuery",
  "count": 2,
  "data": [
    {
      "Sales[Product]": "Shoes",
      "Sales[Amount]": 50
    },
    {
      "Sales[Product]": "Hat",
      "Sales[Amount]": 20.5
    }
  ]
}
```

#### dataset → create (shortened)

```json
{
  "success": true,
  "resource": "dataset",
  "operation": "create",
  "data": {
    "id": "cfafbeb1-0000-4000-8000-000000000001",
    "name": "Shop",
    "defaultRetentionPolicy": "None"
  }
}
```

#### table → addRows

```json
{
  "success": true,
  "resource": "table",
  "operation": "addRows",
  "data": {
    "added": 2,
    "tableName": "Sales"
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Power BI datasets
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Power BI Node:** Lists the datasets of the workspace.
3. **Log Node:** Displays the result.

### Example Configurations

#### Query a dataset

```json
{
  "authentication": "servicePrincipal",
  "tenantId": "{{ secrets.POWERBI_TENANT_ID }}",
  "clientId": "{{ secrets.POWERBI_CLIENT_ID }}",
  "clientSecret": "{{ secrets.POWERBI_CLIENT_SECRET }}",
  "resource": "dataset",
  "datasetOperation": "executeQuery",
  "workspaceId": "11111111-2222-4333-8444-555555555555",
  "datasetId": "cfafbeb1-0000-4000-8000-000000000001",
  "daxQuery": "EVALUATE TOPN(10, 'Sales')"
}
```

#### Create a push dataset

```json
{
  "authentication": "servicePrincipal",
  "tenantId": "{{ secrets.POWERBI_TENANT_ID }}",
  "clientId": "{{ secrets.POWERBI_CLIENT_ID }}",
  "clientSecret": "{{ secrets.POWERBI_CLIENT_SECRET }}",
  "resource": "dataset",
  "datasetOperation": "create",
  "workspaceId": "11111111-2222-4333-8444-555555555555",
  "name": "Shop",
  "tablesJson": "[{\"name\": \"Sales\", \"columns\": [{\"name\": \"Product\", \"dataType\": \"String\"}, {\"name\": \"Amount\", \"dataType\": \"Double\"}]}]"
}
```

#### Add rows

```json
{
  "authentication": "servicePrincipal",
  "tenantId": "{{ secrets.POWERBI_TENANT_ID }}",
  "clientId": "{{ secrets.POWERBI_CLIENT_ID }}",
  "clientSecret": "{{ secrets.POWERBI_CLIENT_SECRET }}",
  "resource": "table",
  "tableOperation": "addRows",
  "workspaceId": "11111111-2222-4333-8444-555555555555",
  "datasetId": "cfafbeb1-0000-4000-8000-000000000001",
  "tableName": "Sales",
  "rowsJson": "[{\"Product\": \"Shoes\", \"Amount\": 50}]"
}
```

#### Refresh a dataset

```json
{
  "authentication": "servicePrincipal",
  "tenantId": "{{ secrets.POWERBI_TENANT_ID }}",
  "clientId": "{{ secrets.POWERBI_CLIENT_ID }}",
  "clientSecret": "{{ secrets.POWERBI_CLIENT_SECRET }}",
  "resource": "dataset",
  "datasetOperation": "refresh",
  "workspaceId": "11111111-2222-4333-8444-555555555555",
  "datasetId": "cfafbeb1-0000-4000-8000-000000000001",
  "notifyOption": "MailOnFailure"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token and the client secret in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Use a dedicated Entra application, and give it access only to the workspaces it needs.
- An access token has the same rights as its user, until it expires.
- dataset `delete` cannot be undone. The reports built on this dataset stop working.
- table `deleteRows` removes all the rows of the table.
- The result of a query can hold personal or confidential data: do not log or forward more than needed.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Power BI error (401)`, or the token is expired
- **Cause:** An access token lasts about one hour.
- **Solution:** Get a new token, or use `servicePrincipal`.

#### `Power BI error (403)`
- **Cause:** The account has no right on this item, its license is not enough, or a tenant setting blocks the API. For `executeQuery`, the setting is **Dataset Execute Queries REST API**.
- **Solution:** Check the rights in the workspace, then ask your Fabric administrator.

#### `Microsoft sign-in error`
- **Cause:** Wrong Tenant ID, Client ID or secret, or the secret has expired.
- **Solution:** Copy the **value** of the secret, not its ID, or create a new one.

#### `Workspace ID is required`
- **Cause:** Dataflows are only in shared workspaces, and a service principal cannot use My workspace.
- **Solution:** Read the ID with workspace → `getAll`.

#### `DAX query error`, or `Cannot find table`
- **Cause:** The query is wrong, or its result is too large.
- **Solution:** Write the table names between single quotes, e.g. `'Sales'`, and limit the rows with `TOPN`.

#### `addRows` or table `getAll` is refused
- **Cause:** The dataset is not a push dataset.
- **Solution:** Create it with dataset → `create`. For the other datasets, load the data in the source, then use `refresh`.

#### `refresh` has no effect on a push dataset
- **Cause:** A push dataset has no source to read: its data comes from `addRows`.
- **Solution:** Use `addRows` and `deleteRows`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
