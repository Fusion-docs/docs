---
node_id: "tally-form"
title: "Tally Form"
description: "List, read and delete Tally forms, and read the questions of a form."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - tally
  - forms
  - surveys
related_nodes:
  - tally-submission
  - tally-trigger
  - jotform
  - kobotoolbox-form
---

<!-- SECTION: overview -->
# Tally Form

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with your **Tally** forms from a workflow: list the forms you can access, read one form with its settings and blocks, read its questions, or move a form to the Tally trash. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Inventory:** List every form of a workspace with its status and number of submissions.
- **Form setup:** Read the questions of a form to map its answers to a CRM or a spreadsheet.
- **Cleanup:** Move old or test forms to the trash at the end of a campaign.

### Operations

| Operation | Tally endpoint | What it does |
|-----------|----------------|--------------|
| `list` | `GET /forms` | Forms you can access, page by page. |
| `get` | `GET /forms/{formId}` | One form, with its settings and blocks. |
| `listQuestions` | `GET /forms/{formId}/questions` | The questions of a form. |
| `delete` | `DELETE /forms/{formId}` | Moves the form to the Tally trash. It can be restored in Tally. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Tally API key, sent as `Authorization: Bearer <key>`. |

To get a key: in Tally, open **Settings → API keys** (`tally.so/settings/api-keys`) and create a key. It starts with `tly-`.

A Tally API key has **the same rights as the user who created it**: there are no scopes. Create it with an account that only has access to the workspaces the workflow needs.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `list` | `list`, `get`, `listQuestions` or `delete`. |
| `formId` | `string` | get, listQuestions, delete | | ID of the form, as shown in its URL: `tally.so/forms/<formId>`, e.g. `wMXKmo`. Letters, digits, `-` and `_` only. |
| `workspaceIds` | `string[]` | list | | Only the forms of these workspaces. Empty: all workspaces. |
| `page` | `number` | list | `1` | Page number, from 1. The output field `hasMore` says whether another page exists. |
| `limit` | `number` | list | `50` | Forms per page, from 1 to 500. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Tally, from 1000 to 300000 ms. |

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
| `success` | `object` | The Tally answer, as Tally returns it. `delete` returns `{ deleted, movedToTrash, formId }`. |
| `error` | `Error` | Missing or invalid field, or the Tally error (e.g. `Tally error [404]: ...` followed by the Tally answer). |

#### list (shortened)

```json
{
  "items": [
    {
      "id": "wMXKmo",
      "name": "Contact form",
      "workspaceId": "3jW8Lb",
      "status": "PUBLISHED",
      "numberOfSubmissions": 42,
      "isClosed": false,
      "createdAt": "2026-11-02T09:12:44.000Z",
      "updatedAt": "2026-12-20T15:03:10.000Z"
    }
  ],
  "page": 1,
  "limit": 50,
  "total": 1,
  "hasMore": false
}
```

#### listQuestions (shortened)

```json
{
  "questions": [
    {
      "id": "question_1",
      "type": "INPUT_EMAIL",
      "title": "Email",
      "numberOfResponses": 42,
      "fields": [{ "uuid": "3f1c...", "type": "INPUT_EMAIL", "title": "Email" }]
    }
  ],
  "hasResponses": true
}
```

#### delete

```json
{
  "deleted": true,
  "movedToTrash": true,
  "formId": "wMXKmo"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Tally forms
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Tally Form Node:** Lists the forms the API key can access.
3. **Log Node:** Displays the result.

### Example Configurations

#### List the forms of one workspace

```json
{
  "apiKey": "{{ secrets.TALLY_API_KEY }}",
  "operation": "list",
  "workspaceIds": ["3jW8Lb"],
  "limit": 100
}
```

#### Read the questions of a form

```json
{
  "apiKey": "{{ secrets.TALLY_API_KEY }}",
  "operation": "listQuestions",
  "formId": "wMXKmo"
}
```

#### Move a form to the trash

```json
{
  "apiKey": "{{ secrets.TALLY_API_KEY }}",
  "operation": "delete",
  "formId": "{{ input.formId }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The key has all the rights of the user who created it: use an account limited to the workspaces the workflow needs.
- Requests only go to `https://api.tally.so`, never follow redirects, and stop after `timeoutMs`.
- The key is never logged. If Tally sends it back in an error, it is replaced by `[REDACTED]`.
- `delete` has no default form ID and is never retried. The form goes to the Tally trash and can be restored there.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Tally error: apiKey is required. ...`
- **Cause:** The API key is empty.
- **Solution:** Create a key under **Settings → API keys** and set it, ideally as `{{ secrets.TALLY_API_KEY }}`.

#### `Tally error [401]: ... Check that the API key is valid and has not been revoked.`
- **Cause:** The key is wrong, was revoked, or its user left the organization.
- **Solution:** Create a new key in Tally.

#### `Tally error [404]: ...`
- **Cause:** The form ID is wrong, or the key's user cannot access this form.
- **Solution:** Copy the ID from the form URL, or run `list` to see the forms the key can access.

#### `Tally error: formId must contain only letters, digits, "-" or "_" ...`
- **Cause:** The form ID holds another character, often because the whole URL was pasted.
- **Solution:** Keep only the last part of the URL, e.g. `wMXKmo`.

#### `Tally error: limit must be an integer from 1 to 500.`
- **Cause:** `limit` (or `page`, `timeoutMs`) is outside its range, or an expression gave text or `null`.
- **Solution:** Use a whole number in the range shown in the message.

#### `Tally error [429]: ... Tally allows 100 requests per minute; wait before running again.`
- **Cause:** Too many requests in one minute.
- **Solution:** Wait a minute, and space out workflows that call Tally in a loop.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
