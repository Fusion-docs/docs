---
node_id: "kobotoolbox-hook"
title: "KoboToolbox Hook"
description: "List KoboToolbox REST Services (webhooks) of a form, read their delivery logs and retry failed deliveries."
category: "peer-only"
subcategory: "integrations"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kobotoolbox
  - webhooks
  - rest-services
  - monitoring
related_nodes:
  - kobotoolbox
  - kobotoolbox-form
  - kobotoolbox-submission
  - kobotoolbox-file
---

<!-- SECTION: overview -->
# KoboToolbox Hook

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage the **REST Services** (webhooks) of a **KoboToolbox** form, which send each new submission to another system. The node lists the hooks, reads one, shows the **delivery logs** (succeeded, pending, failed) and **retries** failed deliveries.

### Use Cases

- **Monitoring:** Check every day for failed deliveries and alert the team.
- **Recovery:** Retry all failed deliveries after the receiving system is back.
- **Audit:** Keep a record of what was sent and when.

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
| `operation` | `enum` | all | Yes | `getMany` (default), `get`, `logs`, `retryAll` or `retryOne`. |
| `formId` | `string` | all | Yes | Form UID. |
| `hookId` | `string` | all but `getMany` | Yes | Hook UID (from `getMany`). |
| `logId` | `string` | `retryOne` | Yes | Log UID (from `logs`). |
| `status` | `enum` | `logs` | No | `0` failed, `1` pending, `2` succeeded. |
| `startDate` / `endDate` | `string` | `logs` | No | ISO dates: logs from `startDate` (included) to `endDate` (excluded). |
| `start` / `limit` | `number` | `getMany`, `logs` | No | Pagination (limit 1 to 1000). |

`retryAll` resends **all failed** deliveries of the hook; `retryOne` resends one.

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
      "uid": "hPq7Lm2Xx9Rt",
      "name": "Send to Fusion",
      "endpoint": "https://fusion.example.com/webhook/kobo",
      "active": true,
      "export_type": "json",
      "success_count": 180,
      "failed_count": 4,
      "pending_count": 0,
      "date_modified": "2026-12-19T15:02:10.000Z"
    }
  ]
}
```

#### logs, `status: 0` (shortened)

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "uid": "lG4kP8sW1nQz",
      "submission_id": 1040,
      "tries": 3,
      "status": 0,
      "status_str": "Failed",
      "status_code": 502,
      "message": "Bad Gateway",
      "date_created": "2026-12-19T21:10:00Z",
      "date_modified": "2026-12-19T21:40:00Z"
    }
  ]
}
```

#### retryAll

```json
{
  "detail": "Task successfully scheduled",
  "pending_uids": [
    "lG4kP8sW1nQz"
  ]
}
```

When there is nothing to retry, the node returns:

```json
{
  "success": true,
  "retried": false,
  "message": "No failed logs to retry."
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List REST Services
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **KoboToolbox Hook Node:** Lists the hooks.
3. **Log Node:** Displays the result.

### Example Configurations

#### Failed deliveries of a hook

```json
{
  "operation": "logs",
  "apiToken": "{{ secrets.KOBO_API_TOKEN }}",
  "formId": "aBcD3fGh1JkLmN0pQr",
  "hookId": "hPq7Lm2Xx9Rt",
  "status": "0"
}
```

#### Retry all failed deliveries

```json
{
  "operation": "retryAll",
  "apiToken": "{{ secrets.KOBO_API_TOKEN }}",
  "formId": "aBcD3fGh1JkLmN0pQr",
  "hookId": "hPq7Lm2Xx9Rt"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token has all the rights of its account: use a dedicated account with only the permissions the workflow needs.
- Hook endpoints receive submission data: make sure they use HTTPS and belong to systems allowed to store it.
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

#### Retries fail again
- **Cause:** The receiving system is still down or refuses the data.
- **Solution:** Read `status_code` and `message` in the logs, fix the receiver, then retry.

#### `retryOne` returns an error for a log
- **Cause:** The log is not in the failed state.
- **Solution:** Only retry logs with `status: 0`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-24 | Rewritten: parameter tables, output examples, example workflow |
| 1.0.0 | 2026-10-12 | Initial documentation |

<!-- /SECTION: changelog -->
