---
node_id: "fillout-trigger"
title: "Fillout Trigger"
description: "Start a workflow on every new submission of a Fillout form, through a Fillout webhook that the node creates and removes itself."
category: "triggers"
subcategory: "Fillout"
version: "1.0.1"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - fillout
  - forms
  - surveys
  - trigger
  - webhook
related_nodes:
  - fillout
  - typeform-trigger
  - tally-trigger
---

<!-- SECTION: overview -->
# Fillout Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a Fillout form receives a new submission**. You only give an API key and a form ID: the node creates the Fillout webhook when the workflow starts and deletes it when the workflow stops. Nothing has to be set up in Fillout.

### Use Cases

- **Lead capture:** Send each new contact form to a CRM as soon as it is submitted.
- **Notifications:** Post new registrations or bookings in a chat channel.
- **Data entry:** Add each submission to a spreadsheet or a database.

### How it works

1. **Workflow starts:** The node opens a webhook address that ends with a random secret, new for each run, and creates a Fillout webhook on the form with that address.
2. **Someone submits the form:** Fillout calls that address with the submission.
3. **The node reads the submission again** through the Fillout API with your key, using the submission ID of the request. Only this answer starts the workflow: the answers in the request are never used.
   - If the request arrives without a readable ID (for example with an empty body), the node lists the newest submissions made since the workflow started and runs each one it has not run yet, oldest first.
4. **The workflow runs** with the answers of the submission.
5. **Workflow stops:** The node deletes the Fillout webhook and closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Fillout API key, used to create and delete the webhook and to read each submission. |
| `region` | `enum` | No | `us` (default) or `eu`. |

To get a key: an admin of the Fillout organization opens **Settings → Developer → API key** and enables the API. Webhooks and the API are available on every Fillout plan, including the free one.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `formId` | `string` | Yes | Public ID of the form to watch, as shown at the end of its share link: `forms.fillout.com/t/<formId>`, e.g. `foAdHjd1Duus`. |

### Requirements

- Fillout must reach Fusion over the internet in **HTTPS**. The webhook address is built from the platform setting `FUSION_WEBHOOK_BASE_URL` plus `/fillout-trigger/<node id>/<secret>`. On a local installation, this setting must point to a public HTTPS tunnel; `localhost` and `http://` addresses are refused when the workflow starts.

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
| `error` | `object` | A problem that happened while the workflow was running, as `{ name, message, status }`, e.g. the submission or the list of new submissions could not be read (`status` is the HTTP status from Fillout, when there is one). |

Problems when the workflow starts (bad key, wrong region, unknown form, address not public HTTPS) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `formId` | The form. |
| `submissionId` | ID of the submission. Use it with **Fillout** (`getSubmission`, `deleteSubmission`). |
| `submissionTime`, `lastUpdatedAt` | When the form was submitted and last changed. |
| `answers` | Answers by question name, e.g. `{ "Email": "ada@example.com" }`. When a name is empty or used twice, the question ID is used instead. |
| `questions` | The full answer list: `id`, `name`, `type`, `value`. |
| `calculations`, `urlParameters` | Calculated values and URL parameters of the submission. |
| `scheduling`, `payments`, `quiz`, `login` | Filled when the form uses these features, otherwise empty. |

### Output Example

```json
{
  "formId": "foAdHjd1Duus",
  "submissionId": "abc123-def456",
  "submissionTime": "2026-12-29T10:01:12.000Z",
  "lastUpdatedAt": "2026-12-29T10:01:12.000Z",
  "answers": {
    "Name": "Ada Lovelace",
    "Email": "ada@example.com"
  },
  "questions": [
    { "id": "nameQ1", "name": "Name", "type": "ShortAnswer", "value": "Ada Lovelace" },
    { "id": "emailQ2", "name": "Email", "type": "EmailInput", "value": "ada@example.com" }
  ],
  "calculations": [],
  "urlParameters": [{ "id": "source", "name": "source", "value": "newsletter" }],
  "scheduling": [],
  "payments": [],
  "quiz": null,
  "login": null
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow on each new Fillout submission
```

### How it flows

1. **Fillout Trigger:** Starts the workflow when the form is submitted.
2. **Log Node:** Displays the submission.

### Example Configurations

#### Watch a contact form

```json
{
  "apiKey": "{{ secrets.FILLOUT_API_KEY }}",
  "formId": "foAdHjd1Duus"
}
```

Use the answers in the next node with expressions, e.g. `{{ input.answers.Email }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

Fillout does not sign its webhooks. The node protects the workflow in two ways instead:

- **Secret address:** the webhook address ends with a random 64-character secret, new each time the workflow starts. Requests to any other address never reach the node.
- **Re-read:** the node reads each submission again through the Fillout API with your key and only uses that answer. Even someone who learned the address could not inject data: an ID that does not exist on the form starts nothing, and a request without an ID only makes the node read the form's own submissions.

Also:
- The key gives access to the whole Fillout organization: keep it to the workflows that need it.
- The key is never logged and is replaced by `[REDACTED]` if Fillout sends it back in an error.
- Submissions hold personal data: only send them to tools that are allowed to keep it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Fillout Trigger: the webhook URL must be public HTTPS. ...`
- **Cause:** `FUSION_WEBHOOK_BASE_URL` is `http://` or `localhost`: Fillout cannot reach it.
- **Solution:** On a local installation, start a public HTTPS tunnel to the API and set `FUSION_WEBHOOK_BASE_URL` to `<tunnel address>/webhook` on the engine.

#### `Fillout Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### `Fillout error [401]: ... Check that the API key is valid and was not regenerated.`
- **Cause:** The key is wrong, or it was regenerated in Fillout.
- **Solution:** Copy the current key from **Settings → Developer**.

#### `Fillout error [400]: ... If the message names another API address, change region.`
- **Cause:** The account is in another region than the one chosen.
- **Solution:** Set `region` to the region named in the message.

#### `Fillout Trigger: could not delete the Fillout webhook: ...` when the workflow stops
- **Cause:** Fillout refused the delete (key regenerated, network problem). The address is closed anyway.
- **Solution:** Remove the leftover webhook in the form's webhook integration settings in Fillout. Its deliveries fail harmlessly until then.

#### `Fillout Trigger: Could not read submission <id>: ...` or `Could not read the new submissions: ...`
- **Cause:** Fillout refused the read (key regenerated, Fillout unavailable, rate limit).
- **Solution:** Check the key and the region. The submission stays in Fillout: send it again with **Retry integration** once the problem is fixed.

#### No event after a submission
- **Cause:** The workflow is not running, is paused, or the submission is on another form. Submissions made before the workflow started never run it.
- **Solution:** Start the workflow and check the form ID. **Fillout does not resend failed deliveries by itself:** a submission made while the workflow was paused or stopped is shown as failed in Fillout, and can be sent again with **Retry integration** once the workflow runs.

#### The same submission arrives twice
- **Cause:** The submission was edited with its edit link, or a delivery was retried by hand.
- **Solution:** The node ignores a `submissionId` it has already accepted while it runs. With several engines, keep a check on `submissionId` in the workflow if duplicates matter.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.1 | 2026-12-31 | The ID is read where Fillout sends it (`submission.submissionId`); a request without a readable ID makes the node read the new submissions |
| 1.0.0 | 2026-12-29 | Initial documentation |

<!-- /SECTION: changelog -->
