---
node_id: "kobotoolbox-file"
title: "KoboToolbox File"
description: "List, read, upload and delete the media files of a KoboToolbox form (images, audio, CSV choice lists, map layers)."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kobotoolbox
  - files
  - form-media
  - data-collection
related_nodes:
  - kobotoolbox
  - kobotoolbox-form
  - kobotoolbox-submission
  - kobotoolbox-hook
---

<!-- SECTION: overview -->
# KoboToolbox File

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage the **media files** attached to a **KoboToolbox** form: images, audio or video used in questions, **CSV files** for `select_one_from_file` / `pulldata()`, and map layers. The node can list, read, upload (from base64 or a link) and delete these files.

### Use Cases

- **Dynamic choice lists:** Upload a new `choices.csv` every night from a database, then redeploy the form with **KoboToolbox Form**.
- **Branding:** Replace the logo used in a form.
- **Clean-up:** Remove media that is no longer used.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiToken` | `string` | Yes | KoboToolbox API token, sent as `Authorization: Token <token>`. |
| `baseUrl` | `string` | No | Server URL. Default `https://kf.kobotoolbox.org` (global server); use `https://eu.kobotoolbox.org` for the EU server, or your own server. Must be HTTPS. |

Get the token in KoboToolbox: **Account settings → Security → API Key** (or open `<server>/token/?format=json` while logged in). The token has the same rights as your account.

The **form ID** (`formId`) is the asset UID, e.g. `aBcD3fGh1JkLmN0pQr`. It is in the form URL: `.../#/forms/<formId>/summary`.

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `getMany` (default), `get`, `create` or `delete`. |
| `formId` | `string` | all | Yes | Form UID. |
| `fileId` | `string` | `get`, `delete` | Yes | File UID (from `getMany`). |
| `fileType` | `enum` | `getMany`, `create` | No | `form_media` (default for `create`) or `map_layer`. For `getMany`, filters the list. |
| `filename` | `string` | `create` | Yes | File name as used in the form, e.g. `choices.csv` or `logo.png`; unique per form. |
| `contentBase64` | `string` | `create` | One of the two | File content in base64 (a `data:...;base64,` prefix is accepted; otherwise the type is guessed from the file extension). |
| `redirectUrl` | `string` | `create` | One of the two | Link to a remote file instead of uploading it. |
| `description` | `string` | `create` | No | Description; default is the file name. |
| `start` / `limit` | `number` | `getMany` | No | Pagination (limit 1 to 1000). |

After adding or replacing media, **redeploy** the form so collectors get the new files.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.formId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The KoboToolbox answer (see below). |
| `error` | `Error` | `KoboToolbox API error (<status>): <message>`, a `Validation Error: ...` for a missing value, or `Node network error: ...`. The token is never shown in error messages. |

#### getMany (shortened)

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "uid": "afQoJxA4kmKEXVpkH6SYbhb",
      "url": "https://kf.kobotoolbox.org/api/v2/assets/aBcD3fGh1JkLmN0pQr/files/afQoJxA4kmKEXVpkH6SYbhb/",
      "asset": "https://kf.kobotoolbox.org/api/v2/assets/aBcD3fGh1JkLmN0pQr/",
      "user__username": "aba_fusion",
      "file_type": "form_media",
      "description": "choices.csv",
      "date_created": "2026-12-20T10:15:02.233Z",
      "content": "https://kf.kobotoolbox.org/api/v2/assets/aBcD3fGh1JkLmN0pQr/files/afQoJxA4kmKEXVpkH6SYbhb/content/",
      "metadata": {
        "filename": "choices.csv",
        "mimetype": "text/csv",
        "hash": "md5:2e3a1b..."
      }
    }
  ]
}
```

`get` and `create` return one file in the same format. `delete` returns:

```json
{
  "success": true,
  "message": "File afQoJxA4kmKEXVpkH6SYbhb successfully deleted."
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List form media files
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **KoboToolbox File Node:** Lists the media files.
3. **Log Node:** Displays the result.

### Example Configurations

#### Upload a CSV choice list

```json
{
  "operation": "create",
  "apiToken": "{{ secrets.KOBO_API_TOKEN }}",
  "formId": "aBcD3fGh1JkLmN0pQr",
  "filename": "choices.csv",
  "contentBase64": "{{ input.csvBase64 }}"
}
```

#### Link a remote image

```json
{
  "operation": "create",
  "apiToken": "{{ secrets.KOBO_API_TOKEN }}",
  "formId": "aBcD3fGh1JkLmN0pQr",
  "filename": "logo.png",
  "redirectUrl": "https://example.com/logo.png"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token has all the rights of its account: use a dedicated account with only the permissions the workflow needs.
- Media files are visible to everyone who can open the form: do not upload private data.
- `delete` cannot be undone.
<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `KoboToolbox API error (401)` / `(403)`
- **Cause:** Wrong token, or the account has no rights on this form.
- **Solution:** Copy the token again, and check the form is shared with the account (with the needed permission).

#### `KoboToolbox API error (404)`
- **Cause:** Wrong `formId` (or another ID), or the form is on another server.
- **Solution:** Copy the UID from the form URL, and set `baseUrl` (e.g. `https://eu.kobotoolbox.org`).

#### `Validation Error: baseUrl must use HTTPS protocol`
- **Cause:** `baseUrl` starts with `http://`.
- **Solution:** Use `https://`.

#### `Either contentBase64 or redirectUrl is required to create a file`
- **Cause:** No content given for `create`.
- **Solution:** Set `contentBase64` or `redirectUrl`.

#### `KoboToolbox API error (400)` on `create`
- **Cause:** A file with the same `filename` already exists in the form, or the base64 is invalid.
- **Solution:** Delete the old file first (`getMany` then `delete`), and check the base64 content.

#### Collectors still see the old file
- **Cause:** The form was not redeployed.
- **Solution:** Redeploy with **KoboToolbox Form** (`redeploy`).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-24 | Rewritten: parameter tables, output examples, example workflow |
| 1.0.0 | 2026-10-12 | Initial documentation |

<!-- /SECTION: changelog -->
