---
node_id: "tally-submission"
title: "Tally Submission"
description: "List, read and delete the submissions of a Tally form, with status, date and ID filters."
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
  - submissions
related_nodes:
  - tally-form
  - tally-trigger
  - jotform
  - kobotoolbox-submission
---

<!-- SECTION: overview -->
# Tally Submission

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with the **submissions** of a Tally form from a workflow: list them with filters, read one submission with its answers, or delete one. Pick an **Operation**; only the fields of that operation are shown.

To start a workflow as soon as a form is submitted, use **Tally Trigger** instead of reading submissions on a schedule.

### Use Cases

- **Exports:** Copy the completed submissions of a period to a spreadsheet or a database.
- **Catch-up:** Read only the submissions that came after the last one you processed (`afterId`).
- **Follow-up:** Read one submission when another tool gives you its ID.
- **Privacy:** Delete a submission when a respondent asks for it.

### Operations

| Operation | Tally endpoint | What it does |
|-----------|----------------|--------------|
| `list` | `GET /forms/{formId}/submissions` | Submissions of a form, page by page, with filters. |
| `get` | `GET /forms/{formId}/submissions/{submissionId}` | One submission with its answers. |
| `delete` | `DELETE /forms/{formId}/submissions/{submissionId}` | Deletes one submission **for good**. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Tally API key, sent as `Authorization: Bearer <key>`. |

To get a key: in Tally, open **Settings → API keys** (`tally.so/settings/api-keys`) and create a key. It starts with `tly-`. The key has the same rights as the user who created it.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `list` | `list`, `get` or `delete`. |
| `formId` | `string` | all | | ID of the form, as shown in its URL: `tally.so/forms/<formId>`, e.g. `wMXKmo`. |
| `submissionId` | `string` | get, delete | | ID of the submission, e.g. the `id` returned by `list`. |
| `filter` | `enum` | list | `all` | `all`, `completed` (finished submissions) or `partial` (unfinished ones). |
| `startDate` | `string` | list | | Only submissions sent on or after this ISO 8601 date, e.g. `2026-01-01` or `2026-01-01T08:00:00+01:00`. |
| `endDate` | `string` | list | | Only submissions sent on or before this ISO 8601 date. |
| `afterId` | `string` | list | | Only submissions that came after this submission ID. |
| `page` | `number` | list | `1` | Page number, from 1. The output field `hasMore` says whether another page exists. |
| `limit` | `number` | list | `50` | Submissions per page, from 1 to 500. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Tally, from 1000 to 300000 ms. |

Dates are sent to Tally in UTC: `2026-01-01` means `2026-01-01T00:00:00.000Z`, and `2026-01-31T23:59:59+01:00` becomes `2026-01-31T22:59:59.000Z`. `startDate` must not be after `endDate`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.submissionId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Tally answer, as Tally returns it. `delete` returns `{ deleted, formId, submissionId }`. |
| `error` | `Error` | Missing or invalid field, or the Tally error (e.g. `Tally error [404]: ...` followed by the Tally answer). |

Each submission lists only the questions that were answered. `formattedAnswer` is the answer as Tally shows it; `answer` is the raw value.

#### list (shortened)

```json
{
  "page": 1,
  "limit": 50,
  "hasMore": false,
  "totalNumberOfSubmissionsPerFilter": { "all": 3, "completed": 2, "partial": 1 },
  "questions": [{ "id": "question_1", "type": "INPUT_EMAIL", "title": "Email" }],
  "submissions": [
    {
      "id": "Rbk9YP",
      "formId": "wMXKmo",
      "isCompleted": true,
      "submittedAt": "2026-12-27T18:42:10.000Z",
      "responses": [
        {
          "questionId": "question_1",
          "answer": "ada@example.com",
          "formattedAnswer": "ada@example.com"
        }
      ]
    }
  ]
}
```

#### delete

```json
{
  "deleted": true,
  "formId": "wMXKmo",
  "submissionId": "Rbk9YP"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the completed submissions of a Tally form
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Tally Submission Node:** Lists the submissions of the form.
3. **Log Node:** Displays the result.

### Example Configurations

#### Completed submissions of January

```json
{
  "apiKey": "{{ secrets.TALLY_API_KEY }}",
  "operation": "list",
  "formId": "wMXKmo",
  "filter": "completed",
  "startDate": "2026-01-01",
  "endDate": "2026-01-31T23:59:59Z",
  "limit": 500
}
```

#### Only the new submissions since the last run

```json
{
  "apiKey": "{{ secrets.TALLY_API_KEY }}",
  "operation": "list",
  "formId": "wMXKmo",
  "afterId": "{{ input.lastSubmissionId }}"
}
```

#### Delete a submission

```json
{
  "apiKey": "{{ secrets.TALLY_API_KEY }}",
  "operation": "delete",
  "formId": "wMXKmo",
  "submissionId": "{{ input.submissionId }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Submissions hold personal data: only send them to tools that are allowed to keep it.
- `previewUrl` and `pdfUrl` in each submission contain a Tally access token that does not expire: anyone with the link can see the submission. Do not post them in public channels or logs.
- `delete` removes the submission **for good**. It has no default ID and is never retried.
- Requests only go to `https://api.tally.so`, never follow redirects, and stop after `timeoutMs`. The key is never logged and is replaced by `[REDACTED]` if Tally sends it back in an error.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Tally error [401]: ... Check that the API key is valid and has not been revoked.`
- **Cause:** The key is wrong, was revoked, or its user left the organization.
- **Solution:** Create a new key under **Settings → API keys**.

#### `Tally error [404]: ...`
- **Cause:** The form or submission ID is wrong, or the key's user cannot access this form.
- **Solution:** Copy the form ID from its URL, and the submission ID from a `list` result.

#### `Tally error: startDate must be an ISO 8601 date, for example 2025-01-31T00:00:00Z.`
- **Cause:** The date uses another format, e.g. `01/02/2026`, whose meaning depends on the country.
- **Solution:** Write `YYYY-MM-DD`, or a full date and time with `Z` or an offset such as `+01:00`.

#### `Tally error: startDate must be before or equal to endDate.`
- **Cause:** The two dates are swapped.
- **Solution:** Put the earliest date in `startDate`.

#### `Tally error: filter must be one of all, completed, partial.`
- **Cause:** An expression gave another value.
- **Solution:** Use one of the three values.

#### A list stops at 50 submissions
- **Cause:** `limit` is 50 by default.
- **Solution:** Raise `limit` (up to 500), or read the next pages with `page` while `hasMore` is `true`.

#### `Tally error [429]: ... Tally allows 100 requests per minute; wait before running again.`
- **Cause:** Too many requests in one minute.
- **Solution:** Wait a minute; to react to new submissions, use **Tally Trigger** instead of polling.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
