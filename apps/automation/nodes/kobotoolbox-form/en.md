---
node_id: "kobotoolbox-form"
title: "KoboToolbox Form"
description: "List and read KoboToolbox forms (assets) and redeploy a form after changes."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kobotoolbox
  - forms
  - surveys
  - data-collection
related_nodes:
  - kobotoolbox
  - kobotoolbox-submission
  - kobotoolbox-file
  - kobotoolbox-hook
---

<!-- SECTION: overview -->
# KoboToolbox Form

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **forms** (called *assets*) in **KoboToolbox**: list the forms of the account, read one form with its questions and deployment details, or **redeploy** a form so that its latest version goes live.

### Use Cases

- **Inventory:** List all forms and their number of submissions.
- **Monitoring:** Check if a form is deployed and when it was last changed.
- **Publishing:** Redeploy a form automatically after it was edited.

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
| `operation` | `enum` | all | Yes | `getMany` (default), `get` or `redeploy`. |
| `formId` | `string` | `get`, `redeploy` | Yes | Form UID. |
| `q` | `string` | `getMany` | No | Search filter, e.g. `asset_type:survey` or `name__icontains:health`. |
| `ordering` | `string` | `getMany` | No | Sort field, e.g. `name` or `-date_modified` (newest first). |
| `start` | `number` | `getMany` | No | Offset for pagination. Default `0`. |
| `limit` | `number` | `getMany` | No | Forms per page, 1 to 1000. |

`redeploy` deploys the **latest saved version** of the form.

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
  "count": 2,
  "next": null,
  "previous": null,
  "results": [
    {
      "url": "https://kf.kobotoolbox.org/api/v2/assets/aBcD3fGh1JkLmN0pQr/",
      "uid": "aBcD3fGh1JkLmN0pQr",
      "name": "Household survey 2026",
      "asset_type": "survey",
      "date_created": "2026-09-01T08:12:44.120Z",
      "date_modified": "2026-12-20T10:05:13.501Z",
      "deployment__active": true,
      "deployment__submission_count": 184,
      "owner__username": "aba_fusion"
    },
    {
      "uid": "zYxW9vUt8SrQp7OnMl",
      "name": "Clinic visit",
      "asset_type": "survey",
      "deployment__active": false,
      "deployment__submission_count": 0
    }
  ]
}
```

#### get

The full form: `uid`, `name`, `content` (questions and choices), `deployment__active`, `deployment__submission_count`, `version_id`, `deployed_version_id`, `permissions`, `downloads` (export links), and more.

#### redeploy

The deployment info, e.g.:

```json
{
  "backend": "openrosa",
  "active": true,
  "version_id": "vX8kP2mQ4rT6",
  "asset": {
    "uid": "aBcD3fGh1JkLmN0pQr",
    "deployment__active": true
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List KoboToolbox forms
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **KoboToolbox Form Node:** Lists the forms.
3. **Log Node:** Displays the result.

### Example Configurations

#### Last modified forms first

```json
{
  "operation": "getMany",
  "apiToken": "{{ secrets.KOBO_API_TOKEN }}",
  "ordering": "-date_modified",
  "limit": 20
}
```

#### Redeploy a form

```json
{
  "operation": "redeploy",
  "apiToken": "{{ secrets.KOBO_API_TOKEN }}",
  "formId": "aBcD3fGh1JkLmN0pQr"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token has all the rights of its account: use a dedicated account with only the permissions the workflow needs.
- `redeploy` changes the live form used by data collectors: test it on a copy of the form first.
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

#### `could not resolve the latest version_id to redeploy`
- **Cause:** The form has no saved version.
- **Solution:** Save the form in the KoboToolbox form builder, then run again.

#### Redeploy fails with `403`
- **Cause:** The account can view but not manage the form.
- **Solution:** Give the account the *Manage project* permission.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-24 | Rewritten: parameter tables, output examples, example workflow |
| 1.0.0 | 2026-10-12 | Initial documentation |

<!-- /SECTION: changelog -->
