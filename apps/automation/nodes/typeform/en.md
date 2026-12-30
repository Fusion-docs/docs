---
node_id: "typeform"
title: "Typeform"
description: "List and read Typeform forms, responses and workspaces, and delete forms or responses."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - typeform
  - forms
  - surveys
related_nodes:
  - typeform-trigger
  - tally-form
  - tally-submission
---

<!-- SECTION: overview -->
# Typeform

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with your **Typeform** account from a workflow: list your forms and workspaces, read a form, read the responses of a form, or delete a form or some of its responses. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Reporting:** Read last week's responses of a survey and send them to a spreadsheet or a BI tool.
- **Search:** Find the responses that contain an email address before answering a customer.
- **Data protection:** Delete the responses of a person who asked for it.
- **Cleanup:** Delete test forms at the end of a campaign.

### Operations

| Operation | Typeform endpoint | What it does |
|-----------|-------------------|--------------|
| `listForms` | `GET /forms` | Forms you can access, page by page. |
| `getForm` | `GET /forms/{formId}` | One form, with its fields, logic and settings. |
| `deleteForm` | `DELETE /forms/{formId}` | Deletes the form **and all its responses**. |
| `listResponses` | `GET /forms/{formId}/responses` | Responses of a form, with filters. |
| `deleteResponses` | `DELETE /forms/{formId}/responses` | Asks Typeform to delete up to 1000 responses. |
| `listWorkspaces` | `GET /workspaces` | Workspaces you can access, page by page. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Typeform personal access token, sent as `Authorization: Bearer <token>`. |
| `region` | `enum` | No | Data center of the account: `us` (default, `api.typeform.com`), `eu` (`api.eu.typeform.com`) or `eu-new` (`api.typeform.eu`). |

To get a token: in Typeform, open **Account → Personal tokens** and generate a token. It starts with `tfp_`. Give it only the scopes the workflow needs:

| Operation | Scope |
|-----------|-------|
| `listForms`, `getForm` | `forms:read` |
| `deleteForm` | `forms:write` |
| `listResponses` | `responses:read` |
| `deleteResponses` | `responses:write` |
| `listWorkspaces` | `workspaces:read` |

If your account stores its responses in the EU, choose `eu` or `eu-new`: a token used on the wrong data center is refused.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `listForms` | One of the operations above. |
| `formId` | `string` | getForm, deleteForm, listResponses, deleteResponses | | ID of the form, as shown in its URL: `<account>.typeform.com/to/<formId>`, e.g. `u6nXL7`. Letters, digits, `-` and `_` only. |
| `search` | `string` | listForms, listWorkspaces | | Only forms or workspaces whose name contains this text. |
| `workspaceId` | `string` | listForms | | Only the forms of this workspace. Run `listWorkspaces` to find its ID. |
| `page` | `number` | listForms, listWorkspaces | `1` | Page number, from 1. The output field `page_count` gives the number of pages. |
| `pageSize` | `number` | listForms, listWorkspaces, listResponses | `25` | Items per page: up to 200 for forms and workspaces, up to 1000 for responses. |
| `responseType` | `enum` | listResponses | `completed` | `completed` (submitted), `partial` (saved before the end), `started` (opened only) or `all`. |
| `since` | `string` | listResponses | | Only responses from this date on (included), in ISO 8601 with a time zone, e.g. `2025-01-01T00:00:00Z`. |
| `until` | `string` | listResponses | | Only responses up to this date (included), same format. |
| `after` | `string` | listResponses | | Only responses after this response ID (`token`) in the sort order. To read every response, pass the `token` of the last item of the previous call. |
| `before` | `string` | listResponses | | Only responses before this response ID in the sort order. |
| `query` | `string` | listResponses | | Only responses that contain this exact text in an answer, a hidden field or a variable. |
| `responseIds` | `string[]` | deleteResponses | | IDs (`token`) of the responses to delete, from 1 to 1000. Duplicates are removed. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Typeform, from 1000 to 300000 ms. |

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
| `success` | `object` | The Typeform answer, as Typeform returns it. `deleteForm` and `deleteResponses` return a summary (see below). |
| `error` | `Error` | Missing or invalid field, or the Typeform error (e.g. `Typeform error [404]: ...` followed by the Typeform answer). |

#### listForms (shortened)

```json
{
  "total_items": 1,
  "page_count": 1,
  "items": [
    {
      "id": "u6nXL7",
      "title": "Customer feedback",
      "created_at": "2026-11-02T09:12:44Z",
      "last_updated_at": "2026-12-20T15:03:10Z",
      "_links": { "display": "https://example.typeform.com/to/u6nXL7" }
    }
  ]
}
```

#### listResponses (shortened)

```json
{
  "total_items": 1,
  "page_count": 1,
  "items": [
    {
      "token": "a1b2c3d4e5f6g7h8",
      "landed_at": "2026-12-28T10:00:00Z",
      "submitted_at": "2026-12-28T10:01:12Z",
      "hidden": { "source": "newsletter" },
      "answers": [
        { "type": "email", "email": "ada@example.com", "field": { "id": "Fk3ZQf", "ref": "email", "type": "email" } }
      ]
    }
  ]
}
```

#### deleteForm

```json
{
  "deleted": true,
  "formId": "u6nXL7"
}
```

#### deleteResponses

```json
{
  "deletionRequested": true,
  "formId": "u6nXL7",
  "responseIds": ["a1b2c3d4e5f6g7h8"]
}
```

Typeform deletes responses in the background: `deletionRequested` means Typeform registered the request. Unknown IDs are ignored.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Typeform forms
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Typeform Node:** Lists the forms the token can access.
3. **Log Node:** Displays the result.

### Example Configurations

#### Read last month's submitted responses

```json
{
  "apiKey": "{{ secrets.TYPEFORM_TOKEN }}",
  "operation": "listResponses",
  "formId": "u6nXL7",
  "since": "2026-11-01T00:00:00Z",
  "until": "2026-11-30T23:59:59Z",
  "pageSize": 1000
}
```

#### Find the responses of one person

```json
{
  "apiKey": "{{ secrets.TYPEFORM_TOKEN }}",
  "operation": "listResponses",
  "formId": "u6nXL7",
  "responseType": "all",
  "query": "{{ input.email }}"
}
```

#### Delete responses

```json
{
  "apiKey": "{{ secrets.TYPEFORM_TOKEN }}",
  "operation": "deleteResponses",
  "formId": "u6nXL7",
  "responseIds": ["a1b2c3d4e5f6g7h8"]
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Give the token only the scopes the workflow needs: a read-only workflow does not need `forms:write` or `responses:write`.
- Requests only go to the Typeform host of the chosen region, never follow redirects, and stop after `timeoutMs`.
- The token is never logged. If Typeform sends it back in an error, it is replaced by `[REDACTED]`.
- `deleteForm` and `deleteResponses` have no default IDs and are never retried. `deleteForm` also deletes every response of the form.
- Responses hold personal data: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Typeform error: apiKey is required. ...`
- **Cause:** The token is empty.
- **Solution:** Generate a token under **Account → Personal tokens** and set it, ideally as `{{ secrets.TYPEFORM_TOKEN }}`.

#### `Typeform error [401]: {"code":"unauthorized",...}. Check that the token is valid, has not been revoked, has the scope this operation needs, and that the account region is right.`
- **Cause:** The token is wrong or was revoked, it lacks the scope of the operation (see the table above), or the account is on another data center. Typeform answers `401` in all these cases.
- **Solution:** Check the token's scopes under **Account → Personal tokens**; scopes cannot be changed, so generate a new token with the right ones. If the account stores its data in the EU, set `region` to `eu` or `eu-new`.

#### `Typeform error [403]: ... Check that the token has the scope this operation needs, and that the account region is right.`
- **Cause:** The token's account is not allowed to do this on the form, or the account is on another data center.
- **Solution:** Use a token of an account with access to the form, or change `region`.

#### `Typeform error [404]: ...`
- **Cause:** The form ID is wrong, or the token's account cannot access this form.
- **Solution:** Copy the ID from the form URL, or run `listForms` to see the forms the token can access.

#### `Typeform error: formId must contain only letters, digits, "-" or "_" ...`
- **Cause:** The form ID holds another character, often because the whole URL was pasted.
- **Solution:** Keep only the last part of the URL, e.g. `u6nXL7`.

#### `Typeform error: since must be an ISO 8601 date, for example 2025-01-31T00:00:00Z.`
- **Cause:** The date uses another format, or a date-time has no time zone.
- **Solution:** Use a date such as `2025-01-31` or a date-time ending with `Z` or an offset such as `+01:00`.

#### `Typeform error: pageSize must be an integer from 1 to 200.`
- **Cause:** `pageSize` is above 200 for forms or workspaces (responses allow 1000), or an expression gave text or `null`.
- **Solution:** Use a whole number in the range shown in the message.

#### `Typeform error [429]: ... Typeform allows 2 requests per second per account; wait before running again.`
- **Cause:** Too many requests in one second for this Typeform account.
- **Solution:** Space out workflows that call Typeform in a loop.

#### A response just submitted is missing from `listResponses`
- **Cause:** Typeform can take some time before a new response appears in the API.
- **Solution:** To react to each new response at once, use **Typeform Trigger** instead.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial documentation |

<!-- /SECTION: changelog -->
