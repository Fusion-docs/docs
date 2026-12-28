---
node_id: "tally-trigger"
title: "Tally Trigger"
description: "Start a workflow on every new submission of a Tally form, through a signed Tally webhook that the node creates and removes itself."
category: "triggers"
subcategory: "Tally"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - tally
  - forms
  - surveys
  - trigger
  - webhook
related_nodes:
  - tally-submission
  - tally-form
  - webhook
---

<!-- SECTION: overview -->
# Tally Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a Tally form receives a new submission**. You only give an API key and a form ID: the node creates the Tally webhook when the workflow starts and deletes it when the workflow stops. Nothing has to be set up in Tally.

### Use Cases

- **Lead capture:** Send each new contact form to a CRM as soon as it is submitted.
- **Notifications:** Post new registrations in a chat channel or by email.
- **Data entry:** Add each answer to a spreadsheet or a database.

### How it works

1. **Workflow starts:** The node opens its webhook address and creates a Tally webhook on the form for the `FORM_RESPONSE` event, with a signing secret it generates for this run.
2. **Someone submits the form:** Tally sends the submission to the node, signed with that secret.
3. **The node checks the signature first.** A request without a valid `Tally-Signature` is refused with `401` and never starts the workflow.
4. **The workflow runs** with the answers of the submission.
5. **Workflow stops:** The node deletes the Tally webhook and closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Tally API key, used to create and delete the webhook. |

To get a key: in Tally, open **Settings → API keys** (`tally.so/settings/api-keys`) and create a key. It starts with `tly-`. The key has the same rights as the user who created it.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `formId` | `string` | Yes | ID of the form to watch, as shown in its URL: `tally.so/forms/<formId>`, e.g. `wMXKmo`. |

### Requirements

- Tally must reach Fusion over the internet in **HTTPS**. The webhook address is built from the platform setting `FUSION_WEBHOOK_BASE_URL` plus `/tally-trigger/<node id>`. On a local installation, this setting must point to a public HTTPS tunnel; `localhost` and `http://` addresses are refused when the workflow starts.
- Webhooks are free on every Tally plan.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per new submission (see below). |
| `error` | `string` | A problem that happened while the workflow was running, e.g. a failed answer to Tally. |

Problems when the workflow starts (bad key, unknown form, address not public HTTPS) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `eventId` | ID of the Tally event. |
| `eventType` | Always `FORM_RESPONSE`. |
| `createdAt` | When Tally created the event. |
| `formId`, `formName` | The form. |
| `submissionId`, `responseId`, `respondentId` | IDs of the submission and of the respondent. Use `submissionId` with **Tally Submission** to read it again. |
| `submittedAt` | When the form was submitted. |
| `answers` | Answers by question label, e.g. `{ "Email": "ada@example.com" }`. When a label is empty or used twice, the field key is used instead (e.g. `question_3`). |
| `fields` | The full answer list from Tally: `key`, `label`, `type`, `value` and, for choices, `options`. |

### Output Example

```json
{
  "eventId": "a4cb511e-d513-4fa5-baee-b815d718dfd1",
  "eventType": "FORM_RESPONSE",
  "createdAt": "2026-12-28T16:40:11.000Z",
  "formId": "wMXKmo",
  "formName": "Contact form",
  "responseId": "2wgx4n",
  "submissionId": "2wgx4n",
  "respondentId": "dwQKYm",
  "submittedAt": "2026-12-28T16:40:10.000Z",
  "answers": {
    "Name": "Ada Lovelace",
    "Email": "ada@example.com"
  },
  "fields": [
    { "key": "question_1", "label": "Name", "type": "INPUT_TEXT", "value": "Ada Lovelace" },
    { "key": "question_2", "label": "Email", "type": "INPUT_EMAIL", "value": "ada@example.com" }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow on each new Tally submission
```

### How it flows

1. **Tally Trigger:** Starts the workflow when the form is submitted.
2. **Log Node:** Displays the submission.

### Example Configurations

#### Watch a contact form

```json
{
  "apiKey": "{{ secrets.TALLY_API_KEY }}",
  "formId": "wMXKmo"
}
```

Use the answers in the next node with expressions, e.g. `{{ input.answers.Email }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Every request is checked against the signing secret **before** the workflow runs, with a constant-time comparison. Unsigned or forged requests get `401`.
- A new signing secret is generated each time the workflow starts. It is only known to Tally and to the node, and is never shown or logged.
- Submissions hold personal data: only send them to tools that are allowed to keep it.
- The API key is never logged and is replaced by `[REDACTED]` if Tally sends it back in an error.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Tally Trigger: the webhook URL must be public HTTPS. ...`
- **Cause:** `FUSION_WEBHOOK_BASE_URL` is `http://` or `localhost`: Tally cannot reach it.
- **Solution:** On a local installation, start a public HTTPS tunnel to the API and set `FUSION_WEBHOOK_BASE_URL` to `<tunnel address>/webhook` on the engine.

#### `Tally Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### `Tally error [401]: ... Check that the API key is valid and has not been revoked.`
- **Cause:** The key is wrong, was revoked, or its user left the organization.
- **Solution:** Create a new key in Tally.

#### `Tally error [404]: ...` when the workflow starts
- **Cause:** The form ID is wrong, or the key's user cannot access this form.
- **Solution:** Copy the ID from the form URL.

#### `Tally Trigger: could not delete the Tally webhook: ...` when the workflow stops
- **Cause:** Tally refused the delete (key revoked, network problem). The address is closed anyway.
- **Solution:** Remove the leftover webhook in Tally under the form's **Integrations → Webhooks**. It is also removed automatically the next time this node starts.

#### No event after a submission
- **Cause:** The workflow is not running, is paused, or the submission is on another form.
- **Solution:** Start the workflow and check the form ID. While the workflow is paused, Tally receives `503` and retries the event later (after 5 min, 30 min, 1 h, 6 h and 24 h), so short pauses lose nothing.

#### The same submission arrives twice
- **Cause:** Tally sent the event again because it did not get the answer in time.
- **Solution:** The node ignores an `eventId` it has already accepted. With several engines, keep a check on `submissionId` in the workflow if duplicates matter.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
