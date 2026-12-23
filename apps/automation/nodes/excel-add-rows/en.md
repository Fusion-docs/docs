---
node_id: "excel-add-rows"
title: "Excel Table - Add Rows"
description: "Append one or more rows at the end of an Excel table in OneDrive or SharePoint through Microsoft Graph."
category: "integrations"
subcategory: "Microsoft Excel"
version: "1.0.0"
language: "en"
last_updated: "2026-12-22"
author: "Fusion Team"
tags:
  - excel
  - microsoft
  - microsoft-graph
  - spreadsheet
  - table
  - rows
  - append
related_nodes:
  - excel-list-workbooks
  - excel-get-all-worksheets
  - excel-get-worksheet-content
  - excel-add-worksheet
  - microsoft-excel
  - onedrive
---

<!-- SECTION: overview -->
# Excel Table - Add Rows

> **Category:** Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Append **rows** at the end of an **Excel table**. The table grows automatically, and formulas and formats of the table columns are applied to the new rows.

### Use Cases

- **Logging:** Add a row for each form submission, order, ticket or sensor reading.
- **Reporting:** Write the results of a workflow into a shared sheet.
- **Data collection:** Gather the outputs of several nodes in one table.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

The node calls the **Microsoft Graph API v1.0**. Give it **either** an access token **or** Azure app credentials.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `accessToken` | `string` | One of the two methods | Microsoft Graph access token, sent as `Authorization: Bearer <token>`. When set, it is used and the 3 app fields are ignored. |
| `tenantId` | `string` | One of the two methods | Azure AD tenant (directory) ID. |
| `clientId` | `string` | One of the two methods | Application (client) ID of the Azure app. |
| `clientSecret` | `string` | One of the two methods | Client secret of the Azure app. |

- **Access token (delegated):** works on the token owner's files. For tests, copy a token from **Graph Explorer → Access token** after consenting to `Files.ReadWrite`. It expires after about **1 hour**. Paste it without the `Bearer` prefix.
- **App credentials (client credentials flow):** the node gets a token from `login.microsoftonline.com/<tenantId>` itself and reuses it until it expires. The app needs the **application** permission `Files.ReadWrite.All` with admin consent. There is no signed-in user, so `/me/drive` does not exist: always give a **Drive ID**.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `driveId` | `string` | Yes | ID of the drive that holds the workbook. |
| `itemId` | `string` | Yes | ID of the workbook file. |
| `tableId` | `string` | Yes | Table name (e.g. `Table1`) or ID. |
| `rows` | `string` (JSON) | Yes | Rows to add as JSON: an array of rows, each row an array of cell values. One row can be given alone, e.g. `["ali", 30]`. Supports expressions. |

### `rows` format

```json
[["Ali", 30, "Rabat"], ["Sara", 25, "Casablanca"]]
```

- Give **one value per table column**, in the column order. A row with too many or too few values is rejected by Graph.
- Numbers stay numbers; text needs double quotes. Use `""` (or `null`) for an empty cell.
- A single row (`["Ali", 30, "Rabat"]`) is turned into `[["Ali", 30, "Rabat"]]`.
- An expression that returns an array (e.g. from a Code node) is accepted as is.

Request: `POST /drives/{driveId}/items/{itemId}/workbook/tables/{tableId}/rows/add` with `{ "values": <rows> }`.

### Finding the Drive ID and Item ID

- **Drive ID:** `GET https://graph.microsoft.com/v1.0/me/drive` returns your OneDrive's `id`. For a SharePoint site: `GET /sites/{site-id}/drives`.
- **Item ID:** the `id` of the workbook file, returned by **Excel - List Workbooks**, the **OneDrive** node (`get`, `search`), or `GET /me/drive/root:/Reports/sales.xlsx` in Graph Explorer.
- **Table ID:** the table name shown in Excel (**Table Design → Table Name**, e.g. `Table1`) or its ID (e.g. `{6D182180-...}`). The data must be formatted as a table (**Insert → Table**): plain cell ranges are not tables.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values in `rows` through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The added rows as one `workbookTableRow` (`index` of the first new row, `values`). |
| `error` | `Error` | `rows must be valid JSON...`, `rows must be a non-empty JSON array...`, `rows must be an array of rows...`, token errors, or `Graph error: <status> <body>`. |

### Output Example

IDs, dates and values change on each run.

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#workbookTableRow",
  "index": 2,
  "values": [
    [
      "Ali",
      30,
      "Rabat"
    ],
    [
      "Sara",
      25,
      "Casablanca"
    ]
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add rows to an Excel table
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Excel Table - Add Rows:** Calls Microsoft Graph.
3. **Log Node:** Displays the response.

### Example Configurations

#### Add two rows

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "driveId": "b!x8Rk3F...Q2mE",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "tableId": "Table1",
  "rows": "[[\"Ali\", 30, \"Rabat\"], [\"Sara\", 25, \"Casablanca\"]]"
}
```

#### Add one row from the input

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "driveId": "b!x8Rk3F...Q2mE",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "tableId": "Orders",
  "rows": "[\"{{ input.orderId }}\", \"{{ input.customer }}\", {{ input.total }}]"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the access token or the client secret in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Give the app or the token only the permission it needs (Files.ReadWrite for this node).
- With app credentials, the app can reach **every** drive its permission allows: prefer `Sites.Selected` or a dedicated app for production.
- Access tokens from Graph Explorer are for tests only; they expire after about 1 hour.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Graph error: 401 ...` (`InvalidAuthenticationToken`)
- **Cause:** The access token is missing, wrong or expired (Graph Explorer tokens last about 1 hour).
- **Solution:** Paste a new token without the `Bearer` prefix, or use app credentials so the node gets a fresh token itself.

#### `Failed to get token: 400 ...` / `Failed to get token: 401 ...`
- **Cause:** Wrong `tenantId`, `clientId` or `clientSecret`, or the secret has expired.
- **Solution:** Check the 3 values in **Azure portal → App registrations**, and create a new secret if needed.

#### `Missing client credentials or accessToken`
- **Cause:** No token and at least one of the 3 app fields is empty.
- **Solution:** Fill in `accessToken`, or all of `tenantId`, `clientId` and `clientSecret`.

#### `Graph error: 403 ...` (`accessDenied`)
- **Cause:** The token or the app does not have the needed permission, or no access to this drive.
- **Solution:** Add the permission (Files.ReadWrite) and grant admin consent for app permissions.

#### `rows must be valid JSON, e.g. [["ali", 30]]`
- **Cause:** Single quotes, a missing bracket, or text without double quotes.
- **Solution:** Write the rows as JSON, e.g. `[["Ali", 30]]`. Check the value after expressions are resolved.

#### `rows must be a non-empty JSON array...` / `rows must be an array of rows...`
- **Cause:** `rows` is `[]`, an object, or mixes rows and single values (e.g. `[["Ali"], "Sara"]`).
- **Solution:** Send an array of arrays, or one array for a single row.

#### `Graph error: 400 ...` (`InvalidArgument`)
- **Cause:** A row does not have the same number of values as the table has columns.
- **Solution:** Count the columns with **Excel Table - List Columns** and send one value per column.

#### `Graph error: 404 ...` (`ItemNotFound`) on the table
- **Cause:** The table name or ID does not exist in the workbook, or the data is not formatted as a table.
- **Solution:** In Excel, select the data → **Insert → Table**, and use the name shown in **Table Design → Table Name**.

#### `Graph error: 404 ...` (`itemNotFound`)
- **Cause:** Wrong Drive ID or Item ID, or the item belongs to another drive than the one in `driveId`.
- **Solution:** Get both IDs again from **Excel - List Workbooks** (`id` and `parentReference.driveId`).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-22 | Initial documentation. |

<!-- /SECTION: changelog -->
