---
node_id: "excel-list-workbooks"
title: "Excel - List Workbooks"
description: "List the Excel workbook files (.xlsx, .xlsm, .xlsb, .xls) of a OneDrive or SharePoint drive through Microsoft Graph."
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
  - workbooks
related_nodes:
  - excel-get-all-worksheets
  - excel-get-worksheet-content
  - excel-add-worksheet
  - excel-list-rows
  - microsoft-excel
  - onedrive
---

<!-- SECTION: overview -->
# Excel - List Workbooks

> **Category:** Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

List the **Excel workbooks** stored in a OneDrive or SharePoint drive. The node walks the folders of the drive and returns only Excel files (`.xlsx`, `.xlsm`, `.xlsb`, `.xls`): folders, Word documents, PDFs and other files are left out.

Use it to find the **Item ID** that the other Excel nodes need.

### Use Cases

- **Discovery:** Find the ID of a workbook before reading or writing it with the other Excel nodes.
- **Inventory:** List all spreadsheets of a team drive for a report or an audit.
- **Batch processing:** Loop over every workbook of a drive and read its worksheets.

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
| `driveId` | `string` | No (Yes with app credentials) | Drive to list. Empty = the OneDrive of the token owner (`/me/drive`). |

### How the search works

OneDrive search does not match file extensions, so the node lists the folders itself:

- It starts at the root of the drive and goes down into sub-folders, up to **5 levels** deep and **300 folders** in total.
- It follows Graph paging (`@odata.nextLink`), 200 items per page.
- Workbooks deeper than 5 levels, or after the first 300 folders, are not returned.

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
| `success` | `array` | The workbook files as Microsoft Graph `driveItem` objects (`id`, `name`, `size`, `webUrl`, `file`, `createdDateTime`, `lastModifiedDateTime`, `parentReference`). An empty array if the drive has no Excel file. |
| `error` | `Error` | Missing credentials, token errors, or `Graph error: <status> <body>` when Graph returns an error. |

### Output Example

IDs, dates and values change on each run.

```json
[
  {
    "id": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
    "name": "Fusion_test.xlsx",
    "size": 9784,
    "webUrl": "https://onedrive.live.com/edit.aspx?resid=...",
    "createdDateTime": "2026-11-24T09:12:40Z",
    "lastModifiedDateTime": "2026-12-15T10:03:11Z",
    "file": {
      "mimeType": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
    },
    "parentReference": {
      "driveId": "671065e290326728",
      "driveType": "personal",
      "id": "671065E290326728!101",
      "path": "/drive/root:"
    }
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
title: List Excel workbooks
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Excel - List Workbooks:** Calls Microsoft Graph.
3. **Log Node:** Displays the response.

### Example Configurations

#### My OneDrive (access token)

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}"
}
```

#### A SharePoint drive (app credentials)

```json
{
  "tenantId": "{{ secrets.AZURE_TENANT_ID }}",
  "clientId": "{{ secrets.AZURE_CLIENT_ID }}",
  "clientSecret": "{{ secrets.AZURE_CLIENT_SECRET }}",
  "driveId": "b!x8Rk3F...Q2mE"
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

#### The workbook I just created is not listed
- **Cause:** It is more than 5 folders deep, after the first 300 folders, or has another extension (e.g. `.csv`).
- **Solution:** Move it closer to the root, or get its ID with the **OneDrive** node (`get` by path).

#### `Graph error: 400 ...` / `404 ...` with app credentials
- **Cause:** `driveId` is empty, so the node calls `/me/drive`, which does not exist without a signed-in user.
- **Solution:** Set `driveId`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-22 | Initial documentation. Lists only Excel files, walking up to 5 folder levels. |

<!-- /SECTION: changelog -->
