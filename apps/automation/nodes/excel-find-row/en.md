---
node_id: "excel-find-row"
title: "Excel Table - Find Row"
description: "Find the rows of an Excel table where a column equals a value, in OneDrive or SharePoint through Microsoft Graph."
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
  - lookup
  - search
related_nodes:
  - excel-list-workbooks
  - excel-get-all-worksheets
  - excel-get-worksheet-content
  - excel-add-worksheet
  - microsoft-excel
  - onedrive
---

<!-- SECTION: overview -->
# Excel Table - Find Row

> **Category:** Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Find the **rows** of an Excel table where a given **column** equals a **value**. The node reads the rows and the columns of the table, then filters the rows in the workflow (Graph has no filter for table rows). All matching rows are returned.

### Use Cases

- **Lookup:** Find a customer by email or an order by number in a shared sheet.
- **Deduplication:** Check whether a record is already in the table before adding it with **Excel Table - Add Rows**.
- **Enrichment:** Read the other columns of the matching row and use them later in the workflow.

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
| `driveId` | `string` | Yes | ID of the drive that holds the workbook. |
| `itemId` | `string` | Yes | ID of the workbook file. |
| `tableId` | `string` | Yes | Table name (e.g. `Table1`) or ID. |
| `columnName` | `string` | Yes | Header of the column to search in, exactly as in the table (case-sensitive). |
| `value` | `any` | No | Value to find. Rows whose cell in `columnName` equals it are returned. |

### How matching works

- The comparison is an **exact, loose equality** (`==`): `30` matches the text `"30"`, but `ali` does not match `Ali`, and `Ali ` (with a space) does not match `Ali`.
- There is no partial match: to search inside text, use **Excel Table - List Rows** and filter in the workflow.
- If no column has the name `columnName`, the node returns `{ "found": [] }` (no error).
- Each call reads the whole table (2 Graph requests): fine for tables up to a few thousand rows.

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
| `input` | `object` | Triggers the node. Use upstream values in `value` through expressions, e.g. `{{ input.email }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ "found": [ ... ] }`: the matching rows (`index`, `values`). An empty array when nothing matches. |
| `error` | `Error` | Token errors, or `Graph error: <status> <body>`. |

### Output Example

IDs, dates and values change on each run.

```json
{
  "found": [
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
}
```

> `index` is the position of the row in the table (0 = first data row). The cells are in `values[0]`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find a row in an Excel table
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Excel Table - Find Row:** Calls Microsoft Graph.
3. **Log Node:** Displays the response.

### Example Configurations

#### Find a person by name

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "driveId": "b!x8Rk3F...Q2mE",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "tableId": "Table1",
  "columnName": "Name",
  "value": "Sara"
}
```

#### Find a customer by email from the input

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "driveId": "b!x8Rk3F...Q2mE",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "tableId": "Customers",
  "columnName": "Email",
  "value": "{{ input.email }}"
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

#### `found` is always empty
- **Cause:** `columnName` does not match a header exactly (case, spaces), or the value differs in case or has extra spaces.
- **Solution:** Copy the header from **Excel Table - List Columns**, and trim or normalise the value upstream.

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
