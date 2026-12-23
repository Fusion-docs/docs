---
node_id: "microsoft-excel"
title: "Microsoft Excel"
description: "Append, read and look up rows in Excel tables, list and add worksheets, read worksheet content and list workbooks in the user's OneDrive through Microsoft Graph."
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
  - onedrive
  - spreadsheet
  - tables
  - worksheets
related_nodes:
  - excel-add-rows
  - excel-list-rows
  - excel-find-row
  - excel-get-worksheet-content
  - excel-list-workbooks
  - onedrive
---

<!-- SECTION: overview -->
# Microsoft Excel

> **Category:** Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Excel workbooks** stored in the OneDrive of the token owner, through the **Microsoft Graph API v1.0** (`/me/drive`). One node, **8 operations**:

| Operation | Description |
|-----------|-------------|
| `Append to table` | Add rows at the end of a table, from `rows` or from the input data. |
| `Get Columns` | List the columns of a table. |
| `Get Rows` | List the rows of a table. |
| `Lookup value and return matching row` | Return the first row of a table that has a cell equal to a value. |
| `Add worksheet to workbook` | Add a new worksheet (tab). |
| `Get data of all workbooks` | List all the Excel files of the drive. |
| `Get all worksheets` | List the worksheets of a workbook. |
| `Get worksheet content` | Read the used range of a worksheet. |

> The same features also exist as **8 single-purpose nodes** (`excel-add-rows`, `excel-list-rows`, ...), which also accept Azure app credentials, SharePoint drives and a cell range. Use this node when an access token on your own OneDrive is enough.

### Use Cases

- **Logging:** Append a row to a table for each order, form answer or alert.
- **Lookup:** Find a customer or a product in a shared table and use its other columns.
- **Reporting:** Read a worksheet and send its content by email or chat.
- **Organisation:** Create a tab per month and list the workbooks of the drive.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiToken` | `string` | Yes | Microsoft Graph **access token** with `Files.ReadWrite` (`Files.Read` is enough for the read operations). Sent as `Authorization: Bearer <token>`. |

- The node always works on the drive of the **token owner** (`/me/drive`), for personal and work/school accounts. App-only tokens (client credentials) do not work, because they have no `/me`.
- For tests, copy a token from **Graph Explorer → Access token** after consenting to `Files.ReadWrite`. It expires after about **1 hour**. Paste it without the `Bearer` prefix.

### Parameters

| Parameter | Type | Used by | Description |
|-----------|------|---------|-------------|
| `operation` | `enum` | All | One of the 8 operations. Default: `Append to table`. |
| `itemId` | `string` | All except `Get data of all workbooks` | ID of the workbook file in your OneDrive (from `Get data of all workbooks` → `value[].id`). |
| `tableId` | `string` | `Append to table`, `Get Columns`, `Get Rows`, `Lookup value...` | Table name (e.g. `Table1`) or ID. If empty, the error lists the tables of the workbook. |
| `worksheetId` | `string` | `Get worksheet content` | Worksheet name (e.g. `Sheet1`) or ID. |
| `lookupValue` | `string` | `Lookup value...` | Value to find. |
| `newWorksheetName` | `string` | `Add worksheet to workbook` | Name of the new tab. Empty = `Worksheet_<timestamp>`. |
| `rows` | `string` (JSON) | `Append to table` | Rows as JSON, e.g. `[["Ali", 30]]`. Empty = the input data is used. |

> All fields are shown for every operation; fill only the ones the operation uses.

### Operations

| Operation | Request | Notes |
|-----------|---------|-------|
| `Append to table` | `POST /me/drive/items/{itemId}/workbook/tables/{tableId}/rows` with `{ "values": <rows> }` | Rows come from `rows` (JSON) or, when it is empty, from the input data. One row `["Ali", 30]` is accepted. One value per table column. |
| `Get Columns` | `GET .../tables/{tableId}/columns` | Returns the `value` array: `id`, `name`, `index`, `values`. |
| `Get Rows` | `GET .../tables/{tableId}/rows` | Returns the `value` array: `index`, `values` (cells in `values[0]`). |
| `Lookup value and return matching row` | `GET .../tables/{tableId}/rows` | Returns the **first** row that has a cell equal to `lookupValue` in **any** column (compared as text, exact match), or `null`. |
| `Add worksheet to workbook` | `POST /me/drive/items/{itemId}/workbook/worksheets/add` | Name must be unique, max 31 characters. |
| `Get data of all workbooks` | `GET /me/drive/root/children`, then each sub-folder | Walks up to 5 folder levels and 300 folders, keeps only `.xlsx`, `.xlsm`, `.xlsb`, `.xls` files. Returns `{ "value": [...] }`. |
| `Get all worksheets` | `GET /me/drive/items/{itemId}/workbook/worksheets` | Returns the Graph response (`value` array). |
| `Get worksheet content` | `GET .../worksheets/{worksheetId}/usedRange` | All filled cells: `address`, `values`, `text`, `formulas`. No custom range here (use **Excel Worksheet - Get Content**). |

> A table is a range formatted with **Insert → Table** in Excel. Plain cell ranges are not tables: use `Get worksheet content` for them.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. For `Append to table` with an empty `rows`, the input data must be the rows (an array of arrays, or one array). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` / `array` / `null` | The Graph response for the operation (see below). |
| `error` | `Error` | Missing fields (`Item ID is required`, `Table ID is required. Available tables: ...`, ...), `rows` errors, or `Microsoft Excel API error: <message>` from Graph. |

### Output Examples

IDs, dates and values change on each run.

#### `Get Rows`

```json
[
  {
    "index": 0,
    "values": [
      [
        "Ali",
        30,
        "Rabat"
      ]
    ]
  },
  {
    "index": 1,
    "values": [
      [
        "Sara",
        25,
        "Casablanca"
      ]
    ]
  }
]
```

#### `Lookup value and return matching row` (`lookupValue`: `Sara`)

```json
{
  "index": 1,
  "values": [
    [
      "Sara",
      25,
      "Casablanca"
    ]
  ]
}
```

#### `Append to table`

```json
{
  "@odata.context": "https://graph.microsoft.com/v1.0/$metadata#workbookTableRow",
  "index": 2,
  "values": [
    [
      "Ali",
      30,
      "Rabat"
    ]
  ]
}
```

#### `Get data of all workbooks`

```json
{
  "value": [
    {
      "id": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
      "name": "Fusion_test.xlsx",
      "size": 9784,
      "webUrl": "https://onedrive.live.com/edit.aspx?resid=...",
      "file": {
        "mimeType": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
      },
      "lastModifiedDateTime": "2026-12-15T10:03:11Z"
    }
  ]
}
```

#### `Get worksheet content`

```json
{
  "address": "Sheet1!A1:C3",
  "rowCount": 3,
  "columnCount": 3,
  "values": [
    [
      "Name",
      "Age",
      "City"
    ],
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
title: Use Microsoft Excel in a workflow
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Microsoft Excel Node:** Runs the selected operation.
3. **Log Node:** Displays the response.

### Example Configurations

#### Find the workbook IDs

```json
{
  "apiToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "operation": "Get data of all workbooks"
}
```

#### Append a row

```json
{
  "apiToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "operation": "Append to table",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "tableId": "Table1",
  "rows": "[[\"Ali\", 30, \"Rabat\"]]"
}
```

#### Look up a customer

```json
{
  "apiToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "operation": "Lookup value and return matching row",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "tableId": "Customers",
  "lookupValue": "{{ input.email }}"
}
```

#### Read a worksheet

```json
{
  "apiToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "operation": "Get worksheet content",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "worksheetId": "Sheet1"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the access token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Use `Files.Read` when the workflow only reads, `Files.ReadWrite` when it appends rows or adds worksheets.
- Graph Explorer tokens are for tests only; they expire after about 1 hour.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Microsoft Excel API error: Access token has expired or is not yet valid.` / `... is empty.`
- **Cause:** The token is wrong, empty or expired (about 1 hour for Graph Explorer tokens).
- **Solution:** Paste a new token without the `Bearer` prefix.

#### `Item ID is required`
- **Cause:** `itemId` is empty for an operation that works on one workbook.
- **Solution:** Run `Get data of all workbooks` and copy the `id` of the file.

#### `Table ID is required. Available tables: [{"id":"1","name":"Table1"}]`
- **Cause:** `tableId` is empty. The error lists the tables of the workbook to help you pick one.
- **Solution:** Copy a `name` or `id` from the list into `tableId`.

#### `No tables found in the worksheet`
- **Cause:** `tableId` is empty and the workbook has no table.
- **Solution:** In Excel, select the data → **Insert → Table**, or use `Get worksheet content` for plain ranges.

#### `Rows are required: set "rows" ... or pass a non-empty array as input data` / `rows must be valid JSON...`
- **Cause:** `Append to table` got no rows, or `rows` is not valid JSON.
- **Solution:** Set `rows`, e.g. `[["Ali", 30]]`, or send an array as input data.

#### `Lookup value is required` / `Worksheet ID is required`
- **Cause:** The field used by the operation is empty.
- **Solution:** Fill in `lookupValue` or `worksheetId`.

#### `Microsoft Excel API error: The requested resource doesn't exist.` / `Item not found`
- **Cause:** Wrong `itemId`, `tableId` or `worksheetId`, or the file is in another account's drive.
- **Solution:** Get the IDs again with `Get data of all workbooks`, `Get all worksheets` or the table list in the error above.

#### `Microsoft Excel API error: ... InvalidArgument` on `Append to table`
- **Cause:** A row does not have one value per table column.
- **Solution:** Check the columns with `Get Columns` and send one value per column.

#### Lookup returns `null`
- **Cause:** No cell is exactly equal to `lookupValue` (case and spaces count).
- **Solution:** Check the value, or use `Get Rows` and filter in the workflow.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-22 | Initial documentation: 8 operations. `Get data of all workbooks` lists only Excel files, walking up to 5 folder levels. |

<!-- /SECTION: changelog -->
