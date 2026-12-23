---
node_id: "excel-add-worksheet"
title: "Excel Workbook - Add Worksheet"
description: "Add a new worksheet (tab) to an Excel workbook in OneDrive or SharePoint through Microsoft Graph."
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
  - create
related_nodes:
  - excel-list-workbooks
  - excel-get-all-worksheets
  - excel-get-worksheet-content
  - excel-list-rows
  - microsoft-excel
  - onedrive
---

<!-- SECTION: overview -->
# Excel Workbook - Add Worksheet

> **Category:** Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Add a new **worksheet** (tab) to an Excel workbook and get back its ID, name and position. The new sheet is added after the existing ones.

### Use Cases

- **Monthly tabs:** Create a tab per month or per week (e.g. `2026-12`) before writing the data of the period.
- **Per-client sheets:** Create a sheet for each new client or project.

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
| `name` | `string` | Yes | Name of the new worksheet. Must be unique in the workbook, at most 31 characters, without `\ / ? * [ ] :`. |

Request: `POST /drives/{driveId}/items/{itemId}/workbook/worksheets/add` with `{ "name": "<name>" }`.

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
| `input` | `object` | Triggers the node. Use upstream values in `name` through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The new worksheet (`id`, `name`, `position`, `visibility`). |
| `error` | `Error` | Token errors, or `Graph error: <status> <body>` (e.g. name already used). |

### Output Example

IDs, dates and values change on each run.

```json
{
  "id": "{9F2B1C5E-8A41-4C0B-9E12-3D4F5A6B7C8D}",
  "name": "2026-12",
  "position": 2,
  "visibility": "Visible"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add a worksheet
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Excel Workbook - Add Worksheet:** Calls Microsoft Graph.
3. **Log Node:** Displays the response.

### Example Configurations

#### Add a tab named after the month

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "driveId": "b!x8Rk3F...Q2mE",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
  "name": "2026-12"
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

#### `Graph error: 400 ...` (`ItemAlreadyExists` / `InvalidArgument`)
- **Cause:** A worksheet with this name already exists, or the name has a forbidden character or is longer than 31 characters.
- **Solution:** Use a new, valid name. Check the existing names with **Excel Workbook - Get Worksheets**.

#### `Graph error: 423 ...` / `409 ...`
- **Cause:** The workbook is locked or being edited in a way that blocks changes.
- **Solution:** Retry a bit later.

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
