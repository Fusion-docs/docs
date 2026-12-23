---
node_id: "excel-get-worksheet-content"
title: "Excel Worksheet - Get Content"
description: "Read the used range or a given range of cells of an Excel worksheet in OneDrive or SharePoint through Microsoft Graph."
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
  - range
  - read
related_nodes:
  - excel-list-workbooks
  - excel-get-all-worksheets
  - excel-add-worksheet
  - excel-list-rows
  - microsoft-excel
  - onedrive
---

<!-- SECTION: overview -->
# Excel Worksheet - Get Content

> **Category:** Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Read the cells of an Excel **worksheet**: the whole **used range** (all filled cells), or a **range** you choose, e.g. `A1:D20`. The result holds the raw values, the displayed text, the formulas and the number formats of the cells.

### Use Cases

- **Import:** Read a sheet filled by a team and send the rows to a database or a CRM.
- **Reporting:** Read a summary range (e.g. `A1:C10`) and put it in an email or a chat message.
- **Checks:** Read a cell and branch the workflow on its value.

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

- **Access token (delegated):** works on the token owner's files. For tests, copy a token from **Graph Explorer → Access token** after consenting to `Files.Read`. It expires after about **1 hour**. Paste it without the `Bearer` prefix.
- **App credentials (client credentials flow):** the node gets a token from `login.microsoftonline.com/<tenantId>` itself and reuses it until it expires. The app needs the **application** permission `Files.Read.All` with admin consent. There is no signed-in user, so `/me/drive` does not exist: always give a **Drive ID**.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `driveId` | `string` | With `itemId` | ID of the drive that holds the workbook. |
| `itemId` | `string` | With `driveId` | ID of the workbook file. |
| `path` | `string` | If `driveId` + `itemId` are empty | Path of the workbook in the token owner's OneDrive, e.g. `/Reports/sales.xlsx`. Starts with `/`. |
| `worksheetId` | `string` | Yes | Worksheet **name** (e.g. `Sheet1`) or ID. |
| `range` | `string` | No | Cells to read in A1 notation, e.g. `A1:D20`. Empty = the used range of the sheet. |

> The workbook is found with `driveId` + `itemId` when both are set, otherwise with `path` (in `/me/drive`). `path` needs an **access token**: with app credentials there is no `/me`, so use `driveId` + `itemId`.

### What is returned

| Field | Description |
|-------|-------------|
| `address` | The range read, e.g. `Sheet1!A1:C3`. |
| `values` | Array of rows, each an array of cell values (numbers stay numbers, empty cells are `""`). |
| `text` | Same shape, the text as displayed in Excel (with number formats applied). |
| `formulas` | Same shape, the formulas (or the value when the cell has no formula). |
| `rowCount` / `columnCount` | Size of the range. |

The first row of `values` is usually the header row.

### Finding the Drive ID and Item ID

- **Drive ID:** `GET https://graph.microsoft.com/v1.0/me/drive` returns your OneDrive's `id`. For a SharePoint site: `GET /sites/{site-id}/drives`.
- **Item ID:** the `id` of the workbook file, returned by **Excel - List Workbooks**, the **OneDrive** node (`get`, `search`), or `GET /me/drive/root:/Reports/sales.xlsx` in Graph Explorer.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. The input data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Microsoft Graph `workbookRange` (see the table above). |
| `error` | `Error` | `Provide worksheetId (or name)`, `Either driveId+itemId or path must be provided`, token errors, or `Graph error: <status> <body>`. |

### Output Example

IDs, dates and values change on each run.

```json
{
  "address": "Sheet1!A1:C3",
  "addressLocal": "Sheet1!A1:C3",
  "columnCount": 3,
  "rowCount": 3,
  "cellCount": 9,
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
  ],
  "text": [
    [
      "Name",
      "Age",
      "City"
    ],
    [
      "Ali",
      "30",
      "Rabat"
    ],
    [
      "Sara",
      "25",
      "Casablanca"
    ]
  ],
  "formulas": [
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
  ],
  "numberFormat": [
    [
      "General",
      "General",
      "General"
    ],
    [
      "General",
      "General",
      "General"
    ],
    [
      "General",
      "General",
      "General"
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
title: Read a worksheet
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Excel Worksheet - Get Content:** Calls Microsoft Graph.
3. **Log Node:** Displays the response.

### Example Configurations

#### Whole sheet, by path

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "path": "/Fusion_test.xlsx",
  "worksheetId": "Sheet1"
}
```

#### One range, by IDs

```json
{
  "tenantId": "{{ secrets.AZURE_TENANT_ID }}",
  "clientId": "{{ secrets.AZURE_CLIENT_ID }}",
  "clientSecret": "{{ secrets.AZURE_CLIENT_SECRET }}",
  "driveId": "b!x8Rk3F...Q2mE",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "worksheetId": "Sales",
  "range": "A1:D20"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the access token or the client secret in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Give the app or the token only the permission it needs (Files.Read for this node).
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
- **Solution:** Add the permission (Files.Read) and grant admin consent for app permissions.

#### `Provide worksheetId (or name)`
- **Cause:** `worksheetId` is empty.
- **Solution:** Set the sheet name, e.g. `Sheet1`. Get the names with **Excel Workbook - Get Worksheets**.

#### `Graph error: 404 ...` (`ItemNotFound`) on the worksheet
- **Cause:** No worksheet with this name or ID (names are case-sensitive in Graph URLs).
- **Solution:** Copy the exact name from **Excel Workbook - Get Worksheets**.

#### `Graph error: 400 ...` (`InvalidArgument`) with `range`
- **Cause:** The range is not valid A1 notation (e.g. `A1-D20`, or a sheet name inside it).
- **Solution:** Use `A1:D20`, without the sheet name.

#### `values` is `[[""]]`
- **Cause:** The sheet is empty: the used range of an empty sheet is the single cell `A1`.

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
