---
node_id: "google-big-query-table"
title: "Google BigQuery - Table"
description: "List, create, change and delete the tables of a BigQuery dataset, add rows to a table and read its rows."
category: "Databases & Memory"
subcategory: "Data Platforms"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google
  - bigquery
  - table
  - data-warehouse
related_nodes:
  - google-big-query-query
  - google-big-query-dataset
  - google-big-query-job
  - google-big-query-project
  - function
---

<!-- SECTION: header -->
# Google BigQuery - Table

> **Category:** Databases & Memory | **Subcategory:** Data Platforms | **Type:** Action Node

Work with the tables of [Google BigQuery](https://cloud.google.com/bigquery), the data warehouse of Google Cloud: create a table, add rows to it, read them, and more.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

In BigQuery, a **project** holds **datasets**, and a dataset holds **tables**. This node works on the tables of one dataset. To run SQL, use [Google BigQuery - Query](/docs/google-big-query-query), and to create a dataset, use [Google BigQuery - Dataset](/docs/google-big-query-dataset).

Each run does one operation, chosen in **Operation**.

### Key Features

- **Tables:** List, read, create, change and delete them
- **Rows:** Add rows to a table, and read its rows page by page
- **Safe creation:** Creating a table that exists already returns this table, without an error

### Use Cases

- Save each new order of a shop in a BigQuery table
- Create the tables of a new project from a workflow
- Read a small table to send its content in a report

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Google BigQuery - Table** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **BigQuery - Table** node. Fill in **ClientId**, **ClientSecret** and **RefreshToken**, then **ProjectId** and **DatasetId**. Keep the operation `listTables`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the tables of the dataset.

### Connect Your Google Account

The node signs in to Google with an OAuth client and a refresh token.

1. In the [Google Cloud Console](https://console.cloud.google.com), open your project. In **APIs & Services** → **Library**, check that the **BigQuery API** is enabled.
2. In **APIs & Services** → **OAuth consent screen**, set up the screen. While the app is in **Testing**, add your Google account in **Test users**.
3. In **APIs & Services** → **Credentials**, click **Create credentials** → **OAuth client ID**, and choose **Web application**. In **Authorized redirect URIs**, add `https://developers.google.com/oauthplayground`. Copy the **Client ID** and the **Client secret**.
4. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground). Click the gear at the top right, check **Use your own OAuth credentials**, and paste the client ID and the secret.
5. In **Step 1**, type the scope `https://www.googleapis.com/auth/bigquery`, click **Authorize APIs**, and sign in.
6. In **Step 2**, click **Exchange authorization code for tokens**, and copy the **Refresh token**.

Save the three values in the Fusion **Secrets**. While the consent screen is in **Testing**, Google stops the refresh token after 7 days: publish the app to keep it working.

The account must have access to the project, for example with the **BigQuery Data Editor** and **BigQuery Job User** roles.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| ClientId | `clientId` | `string` | ✅ Yes | — | The client ID of your OAuth client |
| ClientSecret | `clientSecret` | `string` | ✅ Yes | — | The client secret of your OAuth client |
| RedirectUri | `redirectUri` | `string` | ❌ No | `http://localhost` | The redirect URI of the client. Keep the default |
| RefreshToken | `refreshToken` | `string` | ✅ Yes | — | The refresh token of your Google account |
| AccessToken | `accessToken` | `string` | ❌ No | — | A short-lived access token. Not needed with a refresh token |
| Operation | `operation` | `string` | ✅ Yes | `listTables` | What to do: see the table below |
| ProjectId | `projectId` | `string` | ✅ Yes | — | The ID of the Google Cloud project: `my-project` |
| DatasetId | `datasetId` | `string` | ✅ Yes | — | The ID of the dataset: `sales` |
| TableId | `tableId` | `string` | Except `listTables` | — | The ID of the table: `orders` |
| TableListParams | `tableListParams` | `object` | ❌ No | — | With `listTables`: `maxResults` and `pageToken` |
| TableData | `tableData` | `object` | ❌ No | — | With `createTable`: see below |
| TableUpdateData | `tableUpdateData` | `object` | ❌ No | — | With `updateTable`: see below |
| InsertRows | `insertRows` | `array` | For `insertTableData` | — | The rows to add: a list of objects, one per row |
| TableDataParams | `tableDataParams` | `object` | ❌ No | — | With `getTableData`: `maxResults`, `startIndex` and `pageToken` |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listTables` | List the tables of the dataset | — |
| `getTable` | Read a table: its columns, its number of rows, its size | **TableId** |
| `createTable` | Create a table | **TableId**, and the columns in **TableData** |
| `updateTable` | Change the name, the description, the columns or the labels of a table | **TableId**, **TableUpdateData** |
| `deleteTable` | Delete a table and all its rows | **TableId** |
| `insertTableData` | Add rows to a table | **TableId**, **InsertRows** |
| `getTableData` | Read the rows of a table | **TableId** |

### TableData and TableUpdateData

| Field in the form | Name | Type | Description |
|-------------------|------|------|-------------|
| FriendlyName | `friendlyName` | `string` | A name for people |
| Description | `description` | `string` | A description |
| Schema | `schema` | `object` | The columns: `{ "fields": [ { "name": "id", "type": "STRING", "mode": "REQUIRED" } ] }` |
| TimePartitioning | `timePartitioning` | `object` | Only to create: split the table by day: `{ "type": "DAY", "field": "created_at" }` |
| RangePartitioning | `rangePartitioning` | `object` | Only to create: split the table by ranges of a number column |
| Clustering | `clustering` | `object` | Only to create: sort the data by columns: `{ "fields": ["country"] }` |
| Labels | `labels` | `object` | Labels: `{ "team": "sales" }` |

The column types are `STRING`, `INT64`, `FLOAT64`, `NUMERIC`, `BOOL`, `DATE`, `DATETIME`, `TIMESTAMP`, `JSON` and more. The modes are `NULLABLE` (the default), `REQUIRED` and `REPEATED`.

`updateTable` changes only the fields that you fill in. In **Schema**, give all the columns: you can add a column, but not remove or rename one.

### TableDataParams

| Name | Description |
|------|-------------|
| `maxResults` | The number of rows to return |
| `startIndex` | The number of the first row, from `0` |
| `pageToken` | The `pageToken` of the last result, to get the next page |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. A field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of BigQuery |
| `error` | `Error` | A field is missing, the sign-in failed, or BigQuery refused the request |

### Output Structure

**`listTables`:**

```json
{
  "kind": "bigquery#tableList",
  "tables": [
    {
      "kind": "bigquery#table",
      "id": "my-project:sales.orders",
      "tableReference": { "projectId": "my-project", "datasetId": "sales", "tableId": "orders" },
      "type": "TABLE",
      "creationTime": "1766620800000"
    }
  ],
  "totalItems": 1
}
```

When there are more tables, use `nextPageToken` in the `pageToken` of **TableListParams**.

**`getTable` and `createTable`:** the table, with `schema.fields`, `numRows`, `numBytes` and `creationTime`. When the table exists already, `createTable` returns it with `"alreadyExists": true`.

**`insertTableData`:**

```json
{ "kind": "bigquery#tableDataInsertAllResponse" }
```

When BigQuery refuses some rows, they are listed in `insertErrors`, with their number in `index`. The other rows are added.

**`getTableData`:** the values are text, in the order of the columns.

```json
{
  "kind": "bigquery#tableDataList",
  "totalRows": "2",
  "rows": [
    { "f": [{ "v": "A-1001" }, { "v": "49.9" }] },
    { "f": [{ "v": "A-1002" }, { "v": "12.5" }] }
  ]
}
```

**`deleteTable`:** `{ "success": true }`

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Table of Orders

| Field | Value |
|-------|-------|
| Operation | `createTable` |
| ProjectId | `my-project` |
| DatasetId | `sales` |
| TableId | `orders` |
| TableData → Schema | see below |
| TableData → TimePartitioning | `{ "type": "DAY", "field": "created_at" }` |

```json
{
  "fields": [
    { "name": "order_id", "type": "STRING", "mode": "REQUIRED" },
    { "name": "customer", "type": "STRING" },
    { "name": "total", "type": "NUMERIC" },
    { "name": "created_at", "type": "TIMESTAMP" }
  ]
}
```

---

### Example: Add Rows

| Field | Value |
|-------|-------|
| Operation | `insertTableData` |
| TableId | `orders` |
| InsertRows | see below |

```json
[
  { "order_id": "A-1001", "customer": "Sara Alami", "total": 49.9, "created_at": "2026-12-25T10:00:00Z" },
  { "order_id": "A-1002", "customer": "Omar Idrissi", "total": 12.5, "created_at": "2026-12-25T11:30:00Z" }
]
```

The names must be the names of the columns. To add the order of the previous step, set **InsertRows** with **Expression** to a list, such as `[input]`.

---

### Example: Turn the Rows into Objects

`getTableData` returns the values without the column names, in the order of the columns. A **Function** node after it adds the names:

```javascript
const columns = ["order_id", "customer", "total", "created_at"];
return (input.rows || []).map((row) =>
  Object.fromEntries(row.f.map((cell, i) => [columns[i], cell.v])),
);
```

The order of the columns is in `schema.fields` of `getTable`.

---

### Example: Add a Column

| Field | Value |
|-------|-------|
| Operation | `updateTable` |
| TableId | `orders` |
| TableUpdateData → Schema | All the columns of the table, and the new one `{ "name": "country", "type": "STRING" }` at the end |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the tables of a BigQuery dataset
```

Type your client ID, client secret and refresh token, and the IDs of your project and dataset. Then start the workflow and click the **Manual Trigger**. The **Function** node keeps the name, the type and the creation date of each table, and the **Log** node shows them.

### Common Patterns

- **Save the orders:** Webhook → Function → BigQuery - Table (`insertTableData`)
- **Report:** Schedule Trigger → BigQuery - Query → Function → Gmail

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `insertTableData` fails in a new project

**Cause:** Adding rows one by one (streaming) is not available in the free BigQuery sandbox.

**Solution:** Turn on billing for the project, or add the rows with a SQL `INSERT` in [Google BigQuery - Query](/docs/google-big-query-query).

#### The sign-in stops working after a week

**Cause:** The OAuth consent screen is in **Testing**, so the refresh token expires after 7 days.

**Solution:** Publish the app on the consent screen, then create a new refresh token.

#### Some rows are missing after `insertTableData`

**Cause:** BigQuery refused these rows, for example because of a wrong column name or type. The result lists them in `insertErrors`.

**Solution:** Read `insertErrors`, fix the rows, and add them again.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `invalid_client` | The client ID or the secret is wrong | Copy them again from the Cloud Console |
| `invalid_grant` | The refresh token is wrong, expired or revoked | Create a new refresh token |
| `Table ID is required` | **TableId** is empty | Fill it in |
| `Insert rows must be an array` | **InsertRows** is not a list | Give a list of objects: `[{ ... }]` |
| `Not found` | The project, the dataset or the table does not exist | Check the IDs, with their capital letters |
| `Access Denied`, `Permission` | The account cannot do this in the project | Give the account a BigQuery role in the project |

All the messages start with `BigQuery table.` and the operation, such as `BigQuery table.getTable failed:`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google BigQuery - Query](/docs/google-big-query-query) - Run SQL
- [Google BigQuery - Dataset](/docs/google-big-query-dataset) - Create and manage datasets
- [Google BigQuery - Job](/docs/google-big-query-job) - Follow the jobs
- [Google BigQuery - Project](/docs/google-big-query-project) - List your projects
- [Function](/docs/function) - Prepare the rows

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
