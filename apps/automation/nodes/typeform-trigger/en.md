---
node_id: "typeform-trigger"
title: "Typeform Trigger"
description: "Start a workflow on every new response of a Typeform form, through a signed Typeform webhook that the node creates and removes itself."
category: "triggers"
subcategory: "Typeform"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - typeform
  - forms
  - surveys
  - trigger
  - webhook
related_nodes:
  - typeform
  - tally-trigger
  - webhook
---

<!-- SECTION: overview -->
# Typeform Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a Typeform form receives a new response**. You only give a token and a form ID: the node creates the Typeform webhook when the workflow starts and deletes it when the workflow stops. Nothing has to be set up in Typeform.

### Use Cases

- **Lead capture:** Send each new contact form to a CRM as soon as it is submitted.
- **Notifications:** Post new registrations or low survey scores in a chat channel.
- **Data entry:** Add each response to a spreadsheet or a database.

### How it works

1. **Workflow starts:** The node opens its webhook address and creates a Typeform webhook on the form, with a signing secret it generates for this run.
2. **Someone submits the form:** Typeform sends the response to the node, signed with that secret.
3. **The node checks the signature first.** A request without a valid `Typeform-Signature` is refused with `401` and never starts the workflow.
4. **The workflow runs** with the answers of the response.
5. **Workflow stops:** The node deletes the Typeform webhook and closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Typeform personal access token, used to create and delete the webhook. Scopes: `webhooks:read` and `webhooks:write`. |
| `region` | `enum` | No | Data center of the account: `us` (default), `eu` or `eu-new`. |

To get a token: in Typeform, open **Account → Personal tokens** and generate a token with the scopes `webhooks:read` and `webhooks:write`. It starts with `tfp_`.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `formId` | `string` | Yes | ID of the form to watch, as shown in its URL: `<account>.typeform.com/to/<formId>`, e.g. `u6nXL7`. |

### Requirements

- Typeform must reach Fusion over the internet in **HTTPS**. The webhook address is built from the platform setting `FUSION_WEBHOOK_BASE_URL` plus `/typeform-trigger/<node id>`. On a local installation, this setting must point to a public HTTPS tunnel; `localhost` and `http://` addresses are refused when the workflow starts.
- The node creates its webhook under the tag `fusion-<node id>`. You can see it in Typeform under the form's **Connect → Webhooks**; do not edit it there.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per new response (see below). |
| `error` | `object` | A problem that happened while the workflow was running, as `{ name, message, status }`, e.g. a failed answer to Typeform (`status` is the HTTP status, when there is one). |

Problems when the workflow starts (bad token, missing scope, unknown form, address not public HTTPS) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `eventId` | ID of the Typeform event. |
| `eventType` | Always `form_response`. |
| `formId`, `formTitle` | The form. |
| `responseId` | ID (`token`) of the response. Use it with **Typeform** (`deleteResponses`, or `listResponses` filters). |
| `landedAt`, `submittedAt` | When the respondent opened and submitted the form. |
| `answers` | Answers by question title, e.g. `{ "Your email": "ada@example.com" }`. Choices give their label, multiple choices a list of labels. When a title is empty or used twice, the question `ref` is used instead. |
| `hidden` | Hidden fields of the form, e.g. `{ "source": "newsletter" }`. |
| `variables` | Variables of the form (`key`, `type`, value). |
| `score` | Score calculated by the form, or `null`. |
| `ending` | The ending screen the respondent reached. |
| `rawAnswers` | The answer list as Typeform sends it. |
| `fields` | The questions of the form (`id`, `ref`, `title`, `type`, ...). |

### Output Example

```json
{
  "eventId": "01JGB7Q3K8T5S6V7W8X9Y0Z1A2",
  "eventType": "form_response",
  "formId": "u6nXL7",
  "formTitle": "Customer feedback",
  "responseId": "a1b2c3d4e5f6g7h8",
  "landedAt": "2026-12-29T10:00:00Z",
  "submittedAt": "2026-12-29T10:01:12Z",
  "answers": {
    "Your email": "ada@example.com",
    "Which plan do you use?": "Pro",
    "How likely are you to recommend us?": 9
  },
  "hidden": { "source": "newsletter" },
  "variables": [{ "key": "score", "type": "number", "number": 9 }],
  "score": 9,
  "ending": { "id": "DefaultTyScreen", "ref": "default_tys" },
  "rawAnswers": [
    { "type": "email", "email": "ada@example.com", "field": { "id": "Fk3ZQf", "ref": "email", "type": "email" } }
  ],
  "fields": [
    { "id": "Fk3ZQf", "ref": "email", "title": "Your email", "type": "email" }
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
title: Run a workflow on each new Typeform response
```

### How it flows

1. **Typeform Trigger:** Starts the workflow when the form is submitted.
2. **Log Node:** Displays the response.

### Example Configurations

#### Watch a feedback form

```json
{
  "apiKey": "{{ secrets.TYPEFORM_TOKEN }}",
  "formId": "u6nXL7"
}
```

Use the answers in the next node with expressions, e.g. `{{ input.answers["Your email"] }}` or `{{ input.hidden.source }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Every request is checked against the signing secret **before** the workflow runs, with a constant-time comparison. Unsigned or forged requests get `401`.
- A new signing secret is generated each time the workflow starts. It is only known to Typeform and to the node, and is never shown or logged.
- The token only needs `webhooks:read` and `webhooks:write`: it cannot read or delete forms and responses through the API.
- Responses hold personal data: only send them to tools that are allowed to keep it.
- The token is never logged and is replaced by `[REDACTED]` if Typeform sends it back in an error.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Typeform Trigger: the webhook URL must be public HTTPS. ...`
- **Cause:** `FUSION_WEBHOOK_BASE_URL` is `http://` or `localhost`: Typeform cannot reach it.
- **Solution:** On a local installation, start a public HTTPS tunnel to the API and set `FUSION_WEBHOOK_BASE_URL` to `<tunnel address>/webhook` on the engine.

#### `Typeform Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### `Typeform error [401]: {"code":"unauthorized",...}. Check that the token is valid, has not been revoked, has the scope this operation needs, and that the account region is right.` when the workflow starts
- **Cause:** Most often the token lacks `webhooks:read` or `webhooks:write`: a token made for the **Typeform** action node usually does not have them. It can also be a wrong or revoked token, or an account on another data center. Typeform answers `401` in all these cases.
- **Solution:** Generate a new token with **Webhooks: Read** and **Webhooks: Write** under **Account → Personal tokens** (scopes cannot be added to an existing token). If the account stores its data in the EU, set `region` to `eu` or `eu-new`.

#### `Typeform error [403]: ... Check that the token has the scope this operation needs, and that the account region is right.`
- **Cause:** The token's account is not allowed to manage webhooks on this form, or the account is on another data center.
- **Solution:** Use a token of an account with access to the form, or change `region`.

#### `Typeform error [404]: ...` when the workflow starts
- **Cause:** The form ID is wrong, or the token's account cannot access this form.
- **Solution:** Copy the ID from the form URL.

#### `Typeform Trigger: could not delete the Typeform webhook: ...` when the workflow stops
- **Cause:** Typeform refused the delete (token revoked, network problem). The address is closed anyway.
- **Solution:** Delete the webhook `fusion-<node id>` in Typeform under the form's **Connect → Webhooks**. It is also replaced automatically the next time this node starts.

#### No event after a submission
- **Cause:** The workflow is not running, is paused, or the response is on another form.
- **Solution:** Start the workflow and check the form ID. While the workflow is paused, Typeform receives `503` and retries the event every few minutes for up to 10 hours, so short pauses lose nothing.

#### The same response arrives twice
- **Cause:** Typeform sent the event again because it did not get the answer in time.
- **Solution:** The node ignores an `eventId` it has already accepted. With several engines, keep a check on `responseId` in the workflow if duplicates matter.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial documentation |

<!-- /SECTION: changelog -->
