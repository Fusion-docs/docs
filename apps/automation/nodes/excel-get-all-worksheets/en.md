---
node_id: "excel-get-all-worksheets"
title: "Excel Workbook - Get Worksheets"
description: "List all the worksheets (tabs) of an Excel workbook in OneDrive or SharePoint through Microsoft Graph."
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
  - worksheets
related_nodes:
  - excel-list-workbooks
  - excel-get-worksheet-content
  - excel-add-worksheet
  - excel-list-rows
  - microsoft-excel
  - onedrive
---

<!-- SECTION: overview -->
# Excel Workbook - Get Worksheets

> **Category:** Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

List the **worksheets** (tabs) of an Excel workbook, with their ID, name, position and visibility. Find the workbook by Drive ID + Item ID, or by its path in your OneDrive.

### Use Cases

- **Discovery:** Get the worksheet names before reading one with **Excel Worksheet - Get Content**.
- **Checks:** Make sure a tab exists before writing to it, or add it with **Excel Workbook - Add Worksheet**.
- **Loops:** Read every tab of a workbook one after the other.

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

> The workbook is found with `driveId` + `itemId` when both are set, otherwise with `path` (in `/me/drive`). `path` needs an **access token**: with app credentials there is no `/me`, so use `driveId` + `itemId`.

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
| `success` | `array` | The worksheets (`id`, `name`, `position`, `visibility`). |
| `error` | `Error` | `Either driveId+itemId or path must be provided`, token errors, or `Graph error: <status> <body>`. |

### Output Example

IDs, dates and values change on each run.

```json
[
  {
    "@odata.id": "/drives('...')/items('...')/workbook/worksheets(%27%7B00000000-0001-0000-0000-000000000000%7D%27)",
    "id": "{00000000-0001-0000-0000-000000000000}",
    "name": "Sheet1",
    "position": 0,
    "visibility": "Visible"
  },
  {
    "id": "{4B8B6C42-...}",
    "name": "Sales",
    "position": 1,
    "visibility": "Visible"
  }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the worksheets of a workbook
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Excel Workbook - Get Worksheets:** Calls Microsoft Graph.
3. **Log Node:** Displays the response.

### Example Configurations

#### By path (access token)

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "path": "/Fusion_test.xlsx"
}
```

#### By IDs (app credentials)

```json
{
  "tenantId": "{{ secrets.AZURE_TENANT_ID }}",
  "clientId": "{{ secrets.AZURE_CLIENT_ID }}",
  "clientSecret": "{{ secrets.AZURE_CLIENT_SECRET }}",
  "driveId": "b!x8Rk3F...Q2mE",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234"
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

#### `Either driveId+itemId or path must be provided`
- **Cause:** Only one of `driveId` / `itemId` is set, and `path` is empty.
- **Solution:** Set both IDs, or set `path`.

#### `Graph error: 404 ...` with `path`
- **Cause:** The path is wrong (it is case-sensitive about folders on SharePoint, and must start with `/`), or the token belongs to another account.
- **Solution:** Use the full path from the root, e.g. `/Reports/2026/sales.xlsx`.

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
