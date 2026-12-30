---
node_id: "fillout"
title: "Fillout"
description: "List and read Fillout forms and submissions, create submissions and delete a submission."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - fillout
  - forms
  - surveys
related_nodes:
  - fillout-trigger
  - typeform
  - tally-form
---

<!-- SECTION: overview -->
# Fillout

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with your **Fillout** forms from a workflow: list your forms, read the questions of a form, read its submissions, add submissions, or delete one. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Reporting:** Read last week's submissions and send them to a spreadsheet or a BI tool.
- **Data import:** Create submissions from another system, so all answers live in Fillout.
- **Search:** Find the submissions that contain an email address before answering a customer.
- **Data protection:** Delete the submission of a person who asked for it.

### Operations

| Operation | Fillout endpoint | What it does |
|-----------|------------------|--------------|
| `listForms` | `GET /forms` | Forms of the organization (`name`, `formId`). |
| `getForm` | `GET /forms/{formId}` | Questions, calculations, URL parameters, scheduling and payment fields of a form. |
| `listSubmissions` | `GET /forms/{formId}/submissions` | Submissions of a form, with filters and paging. |
| `getSubmission` | `GET /forms/{formId}/submissions/{submissionId}` | One submission. |
| `createSubmissions` | `POST /forms/{formId}/submissions` | Adds up to 10 submissions in one call. |
| `deleteSubmission` | `DELETE /forms/{formId}/submissions/{submissionId}` | Deletes one submission. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Fillout API key, sent as `Authorization: Bearer <key>`. |
| `region` | `enum` | No | `us` (default, `api.fillout.com`) or `eu` (`eu-api.fillout.com`). |

To get a key: an admin of the Fillout organization opens **Settings → Developer → API key** and enables the API. The REST API is available on every Fillout plan, including the free one. The same page shows the API address of the account: if it is `eu-api.fillout.com`, set `region` to `eu`.

A Fillout API key has **access to the whole organization**: there are no scopes. Regenerating it in Fillout disables the old key at once.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `listForms` | One of the operations above. |
| `formId` | `string` | all but listForms | | Public ID of the form, as shown at the end of its share link: `forms.fillout.com/t/<formId>`. Letters, digits, `-` and `_` only. |
| `submissionId` | `string` | getSubmission, deleteSubmission | | ID of the submission (`submissionId` in the output of `listSubmissions`). |
| `limit` | `number` | listSubmissions | `50` | Submissions per call, from 1 to 150. |
| `offset` | `number` | listSubmissions | `0` | Number of submissions to skip, for paging. |
| `status` | `enum` | listSubmissions | `finished` | `finished` (submitted) or `in_progress` (started but not submitted; needs a Fillout Business plan or higher). |
| `afterDate` | `string` | listSubmissions | | Only submissions made after this date, in ISO 8601 with a time zone, e.g. `2025-01-01T00:00:00Z`. |
| `beforeDate` | `string` | listSubmissions | | Only submissions made before this date, same format. |
| `sort` | `enum` | listSubmissions | `asc` | `asc` (oldest first) or `desc` (newest first). |
| `search` | `string` | listSubmissions | | Only submissions that contain this text. |
| `includeEditLink` | `boolean` | listSubmissions, getSubmission | `false` | Add `editLink` to each submission. |
| `submissions` | `object[]` | createSubmissions | | 1 to 10 submissions (see below). |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Fillout, from 1000 to 300000 ms. |

#### Submissions to create

Each submission needs `questions`: a list of `{ "id": "<question id>", "value": <answer> }`. Get the question IDs with `getForm`. Optional fields: `urlParameters`, `submissionTime`, `lastUpdatedAt`, `scheduling`, `payments` and `login`.

```json
[
  {
    "questions": [
      { "id": "nameQ1", "value": "Ada Lovelace" },
      { "id": "emailQ2", "value": "ada@example.com" }
    ],
    "urlParameters": [{ "id": "source", "name": "source", "value": "crm" }]
  }
]
```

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
| `success` | `object` | The Fillout answer, as Fillout returns it. `deleteSubmission` returns `{ deleted, formId, submissionId }`. |
| `error` | `Error` | Missing or invalid field, or the Fillout error (e.g. `Fillout error [404]: ...` followed by the Fillout answer). |

#### listSubmissions (shortened)

```json
{
  "responses": [
    {
      "submissionId": "abc123-def456",
      "submissionTime": "2026-12-29T10:01:12.000Z",
      "lastUpdatedAt": "2026-12-29T10:01:12.000Z",
      "questions": [
        { "id": "emailQ2", "name": "Email", "type": "EmailInput", "value": "ada@example.com" }
      ],
      "calculations": [],
      "urlParameters": [{ "id": "source", "name": "source", "value": "newsletter" }]
    }
  ],
  "totalResponses": 1,
  "pageCount": 1
}
```

#### deleteSubmission

```json
{
  "deleted": true,
  "formId": "foAdHjd1Duus",
  "submissionId": "abc123-def456"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Fillout forms
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Fillout Node:** Lists the forms of the organization.
3. **Log Node:** Displays the result.

### Example Configurations

#### Read last month's submissions, newest first

```json
{
  "apiKey": "{{ secrets.FILLOUT_API_KEY }}",
  "operation": "listSubmissions",
  "formId": "foAdHjd1Duus",
  "afterDate": "2026-11-01T00:00:00Z",
  "beforeDate": "2026-12-01T00:00:00Z",
  "sort": "desc",
  "limit": 150
}
```

#### Delete the submission of one person

```json
{
  "apiKey": "{{ secrets.FILLOUT_API_KEY }}",
  "operation": "deleteSubmission",
  "formId": "foAdHjd1Duus",
  "submissionId": "{{ input.submissionId }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The key gives access to the whole Fillout organization: keep it to the workflows that need it.
- Requests only go to the Fillout host of the chosen region, never follow redirects, and stop after `timeoutMs`.
- The key is never logged. If Fillout sends it back in an error, it is replaced by `[REDACTED]`.
- `createSubmissions` and `deleteSubmission` are never retried: a retry could create submissions twice. `deleteSubmission` has no default IDs.
- `editLink` lets anyone who has it change the submission: only turn on `includeEditLink` when the workflow needs it.
- Submissions hold personal data: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Fillout error: apiKey is required. ...`
- **Cause:** The API key is empty.
- **Solution:** Ask an admin to enable the API under **Settings → Developer → API key**, and set the key, ideally as `{{ secrets.FILLOUT_API_KEY }}`.

#### `Fillout error [401]: ... Check that the API key is valid and was not regenerated.`
- **Cause:** The key is wrong, or it was regenerated in Fillout.
- **Solution:** Copy the current key from **Settings → Developer**.

#### `Fillout error [400]: ... If the message names another API address, change region.`
- **Cause:** The account is in another region than the one chosen.
- **Solution:** Set `region` to the region named in the message (`eu` for `eu-api.fillout.com`).

#### `Fillout error [404]: ...`
- **Cause:** The form or submission ID is wrong, or belongs to another organization.
- **Solution:** Run `listForms` or `listSubmissions` to get the right ID.

#### `Fillout error: submissions[0] must be an object with a questions list.`
- **Cause:** A submission to create has no `questions` list.
- **Solution:** Build each submission as shown above, with the question IDs from `getForm`.

#### `Fillout error [429]: ... Fillout allows 5 requests per second, and 10 per minute to create or delete submissions; wait before running again.`
- **Cause:** Too many requests for this API key.
- **Solution:** Space out workflows that call Fillout in a loop, especially creates and deletes.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial documentation |

<!-- /SECTION: changelog -->
