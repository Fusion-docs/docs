---
node_id: "microsoft-excel-webhook"
title: "Microsoft Excel Webhook"
description: "Trigger a workflow when an Excel workbook is changed or deleted in OneDrive or SharePoint, using Microsoft Graph change notifications."
category: "triggers"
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
  - trigger
  - webhook
  - change-notifications
related_nodes:
  - microsoft-excel
  - excel-get-worksheet-content
  - excel-list-rows
  - onedrive
  - webhook
---

<!-- SECTION: overview -->
# Microsoft Excel Webhook

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **when an Excel workbook changes** in a OneDrive or SharePoint drive. The node creates a **Microsoft Graph subscription** on the drive: Graph calls a Fusion webhook URL each time something changes, then the node reads which files changed and emits **one event per changed Excel file**.

- Watch **one workbook** (set `itemId`) or **every Excel file** of the drive (leave it empty).
- Events: `updated` (file edited, created, renamed or moved) and `deleted`.
- Only changes made **after** the workflow starts are reported.
- The subscription is renewed by the node and deleted when the workflow stops.

### Use Cases

- **Sync:** When a shared sheet is edited, read it with **Excel Worksheet - Get Content** and push the data to a database.
- **Alerts:** Notify a team on Slack or by email when a budget or planning workbook changes.
- **Approvals:** Start a review workflow when a file is updated by a given person (`lastModifiedBy`).
- **Audit:** Log every change or deletion of the Excel files of a team drive.

### How it works

1. When the workflow starts, the node registers the route `/microsoft-excel-webhook/<node id>` on the platform webhook server, and saves a change cursor (Graph **delta**) so older changes are ignored.
2. It creates the subscription `POST /subscriptions` on `<drive>/root` (`changeType: updated`, expiry 3 days), with the public URL `https://api.fusion-ai.com/orch/webhook/microsoft-excel-webhook/<node id>`. Graph first calls this URL with a `validationToken`, and the node answers it.
3. On each notification, the node answers Graph at once (`202`), reads the delta since last time and emits an event for each changed Excel file (or for the watched `itemId`).
4. Every 2 days it renews the subscription (or creates a new one if Graph removed it). When the workflow stops, it deletes the subscription and the route.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

Give **either** an access token **or** Azure app credentials.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `accessToken` | `string` | One of the two methods | Microsoft Graph access token with `Files.Read`. When set, the 3 app fields are ignored. |
| `tenantId` | `string` | One of the two methods | Azure AD tenant (directory) ID. |
| `clientId` | `string` | One of the two methods | Application (client) ID of the Azure app. |
| `clientSecret` | `string` | One of the two methods | Client secret of the Azure app. |

- **App credentials (recommended):** the node gets and renews its own tokens, so the trigger keeps working for days. The app needs the **application** permission `Files.Read.All` (or `Sites.Read.All` for SharePoint) with admin consent, and `driveId` is required.
- **Access token:** fine for tests (copy it from **Graph Explorer** after consenting to `Files.Read`). A token expires after about **1 hour**: after that, the node can no longer read the changes or renew the subscription, and errors go to the `error` output.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `driveId` | `string` | With app credentials | Drive to watch. Empty = the OneDrive of the token owner (`/me/drive`). |
| `itemId` | `string` | No | ID of one workbook to watch. Empty = every Excel file (`.xlsx`, `.xlsm`, `.xlsb`, `.xls`) of the drive. Case-insensitive. |

- **Drive ID:** `GET https://graph.microsoft.com/v1.0/me/drive` (your OneDrive) or `GET /sites/{site-id}/drives` (SharePoint).
- **Item ID:** the `id` of the workbook from **Excel - List Workbooks** or the **OneDrive** node.

### Requirements

- The platform must be reachable from the internet at `https://api.fusion-ai.com/orch/webhook` (Graph calls it). Another environment can set `FUSION_WEBHOOK_BASE_URL` on the engine.
- The subscription is created in the background right after the workflow starts, with up to 3 attempts. If it still fails, the reason is sent to the `error` output.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

None: this is a trigger node.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per changed Excel file (see below). |
| `error` | `string` | Background errors, e.g. `Could not create the Microsoft Graph subscription: <reason>`, `Could not renew the Microsoft Graph subscription: <reason>`, `Could not read the changed files: <reason>`. |

### Event fields

| Field | Description |
|-------|-------------|
| `event` | `updated` (edited, created, renamed, moved) or `deleted`. |
| `file.id` | Item ID of the workbook. |
| `file.name` | File name. |
| `file.webUrl` | Link to open the file. |
| `file.size` | Size in bytes. |
| `file.lastModifiedDateTime` | Time of the change. |
| `file.lastModifiedBy` | Display name of the person who changed it (when Graph gives it). |
| `file.parentPath` | Folder of the file, e.g. `/drive/root:/Reports`. |
| `subscriptionId` | ID of the Graph subscription. |
| `receivedAt` | When the node received the notification. |

### Output Example

```json
{
  "event": "updated",
  "file": {
    "id": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234",
    "name": "Fusion_test.xlsx",
    "webUrl": "https://onedrive.live.com/edit.aspx?resid=...",
    "size": 9784,
    "lastModifiedDateTime": "2026-12-15T10:03:11Z",
    "lastModifiedBy": "Yassine KARAM",
    "parentPath": "/drive/root:"
  },
  "subscriptionId": "5e1d2c3b-4a59-4b6c-8d7e-9f0a1b2c3d4e",
  "receivedAt": "2026-12-15T10:03:42.118Z"
}
```

> The event says **which file** changed, not which cells. To get the new content, connect **Excel Worksheet - Get Content** or **Excel Table - List Rows** with `itemId` = `{{ input.file.id }}`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when an Excel file changes
```

### How it flows

1. **Microsoft Excel Webhook:** Fires when an Excel file of the drive changes.
2. **Log Node:** Displays the event.

### Example Configurations

#### Watch one workbook in my OneDrive (test with a token)

```json
{
  "accessToken": "{{ secrets.MS_GRAPH_TOKEN }}",
  "itemId": "01ABCDEF2GHIJKLMNOPQRSTUVWXYZ234"
}
```

#### Watch all Excel files of a SharePoint drive (app credentials)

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

- Each subscription uses a random `clientState`; notifications that do not carry it are answered but ignored, so other callers cannot fire the workflow.
- The node only needs read access (`Files.Read` / `Files.Read.All`). Prefer `Sites.Selected` for SharePoint in production.
- The event contains file names and the name of the person who changed the file: treat the workflow output as internal data.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `driveId is required when using app credentials (tenantId/clientId/clientSecret)`
- **Cause:** App credentials without `driveId` (an app has no `/me/drive`).
- **Solution:** Set `driveId`.

#### `Webhook capability not available`
- **Cause:** The engine running the workflow has no webhook server.
- **Solution:** Run the workflow on the Fusion cloud (or an engine with webhooks enabled).

#### `Could not create the Microsoft Graph subscription: Graph error: 400 ... Subscription validation request failed`
- **Cause:** Graph could not reach the webhook URL, or did not get the validation answer within 10 seconds.
- **Solution:** Check that the platform webhook URL is public, then restart the workflow. On another environment, set `FUSION_WEBHOOK_BASE_URL`.

#### `... Graph error: 401 ...` (`InvalidAuthenticationToken`)
- **Cause:** The access token expired (about 1 hour) or is wrong.
- **Solution:** For long runs, use app credentials. For a test, paste a new token and restart the workflow.

#### `... Graph error: 403 ...`
- **Cause:** Missing permission (`Files.Read` / `Files.Read.All`) or no admin consent.
- **Solution:** Add the permission and grant consent in **Azure portal → App registrations → API permissions**.

#### No event after editing the file
- **Cause:** Excel Online saves changes a few seconds later, and Graph can batch drive notifications, so events can take from a few seconds to a few minutes. The file may also not be an Excel file, or not be the watched `itemId`.
- **Solution:** Wait a little, check the `error` output, and check `itemId`.

#### Several events for one edit
- **Cause:** Excel autosave writes the file several times while you type.
- **Solution:** Filter or deduplicate on `file.id` and `file.lastModifiedDateTime` in the workflow.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-22 | Initial documentation: real Microsoft Graph change-notification trigger (subscription on the drive, delta read, renewal every 2 days, cleanup on stop). |

<!-- /SECTION: changelog -->
