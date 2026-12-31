---
node_id: "resend-trigger"
title: "Resend Trigger"
description: "Start a workflow on Resend events (an email sent, delivered, opened, clicked, bounced or received, a contact or a domain changed), through a Resend webhook that the node creates and removes itself."
category: "triggers"
subcategory: "Resend"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - resend
  - email
  - trigger
  - webhook
related_nodes:
  - resend
---

<!-- SECTION: overview -->
# Resend Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **on a Resend event**: an email was sent, delivered, opened, clicked, bounced, marked as spam or received, or a contact or a domain changed. You give an API key and the event: the node creates the Resend webhook when the workflow starts and deletes it when the workflow stops. Nothing has to be set up in Resend.

### Use Cases

- **Bounces:** When an email bounces, mark the address as invalid in your CRM.
- **Engagement:** When a recipient opens or clicks an email, update a lead score.
- **Inbound emails:** When an email reaches your receiving domain, create a ticket from it.
- **Delivery log:** Keep every email event in a database or a spreadsheet.

### How it works

1. **Workflow starts:** The node opens its own address and creates a Resend webhook to it for the chosen event. The address carries a random token, new for each run.
2. **The event happens:** Resend calls that address with the event.
3. **The node checks the token** before anything else. A call without the right token is refused and never starts the workflow.
4. **The workflow runs** once per event. A retry by Resend of an event already received is ignored.
5. **Workflow stops:** The node deletes the Resend webhook and closes its address.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Resend API key with **Full access**, used to create the webhook when the workflow starts and delete it when it stops. |

To get the key: in Resend, open **API Keys → Create API Key** and choose **Full access**.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `event` | `enum` | Yes | `email.delivered` | The event that starts the workflow (see below). |

| Event | When |
|-------|------|
| `email.sent` | Resend accepted the email and is sending it. |
| `email.delivered` | The recipient's server accepted the email. |
| `email.delivery_delayed` | Delivery is delayed, e.g. the recipient's inbox is full. |
| `email.bounced` | The recipient's server refused the email for good. |
| `email.complained` | The recipient marked the email as spam. |
| `email.opened` | The recipient opened the email (needs open tracking on the domain). |
| `email.clicked` | The recipient clicked a link (needs click tracking on the domain). |
| `email.failed` | The email could not be sent, e.g. a quota was reached. |
| `email.received` | An email reached your receiving domain. |
| `email.scheduled` | An email was scheduled. |
| `email.suppressed` | Resend did not send to an address on its suppression list. |
| `allEmailEvents` | Any of the email events above. |
| `contact.created`, `contact.updated`, `contact.deleted` | A contact changed. |
| `domain.updated` | A domain changed, e.g. after its verification. |

### Requirements

- Resend must reach Fusion over the internet in **HTTPS**. The webhook address is built from the platform setting `FUSION_WEBHOOK_BASE_URL` plus `/resend-trigger/<node id>`. On a local installation, this setting must point to a public HTTPS tunnel; `localhost` and `http://` addresses are refused when the workflow starts.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per Resend call (see below). |
| `error` | `object` | A problem that happened while the workflow was running, as `{ name, message }`, e.g. the node could not answer Resend. |

Problems when the workflow starts (bad key, address not public HTTPS) are shown as a start error of the workflow.

### Event fields

| Field | Description |
|-------|-------------|
| `event` | The event type, e.g. `email.delivered`. |
| `createdAt` | When Resend created the event. |
| `emailId` | ID of the email, to use with the **Resend** node's `getEmail` (or `getReceivedEmail` for `email.received`). `null` for contact and domain events. |
| `from` | Sender of the email. |
| `to` | Recipients of the email, as a list. |
| `subject` | Subject of the email. |
| `data` | The event's data as Resend sends it (e.g. `bounce`, `click`, or the contact or domain). |
| `payload` | The whole body Resend sent. |

### Output Example

```json
{
  "event": "email.delivered",
  "createdAt": "2026-12-31T09:00:02.000Z",
  "emailId": "4ef9a417-02e9-4d39-ad75-9611e0fcc33c",
  "from": "Acme <hello@acme.com>",
  "to": ["jane@example.com"],
  "subject": "Welcome to Acme",
  "data": {
    "email_id": "4ef9a417-02e9-4d39-ad75-9611e0fcc33c",
    "from": "Acme <hello@acme.com>",
    "to": ["jane@example.com"],
    "subject": "Welcome to Acme",
    "created_at": "2026-12-31T09:00:00.000Z"
  },
  "payload": {
    "type": "email.delivered",
    "created_at": "2026-12-31T09:00:02.000Z",
    "data": { "email_id": "4ef9a417-02e9-4d39-ad75-9611e0fcc33c" }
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
title: Run a workflow when a Resend email bounces
```

### How it flows

1. **Resend Trigger:** Starts the workflow when an email bounces.
2. **Log Node:** Displays the event.

### Example Configurations

#### Bounced emails

```json
{
  "apiKey": "{{ secrets.RESEND_API_KEY }}",
  "event": "email.bounced"
}
```

Use the event in the next node with expressions, e.g. `{{ input.to[0] }}` or `{{ input.data.bounce.message }}`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- **Token in the address:** the node adds a random token to the address of the webhook it creates. Only calls with this token start the workflow; the check runs in constant time.
- **New token per run:** the webhook is created when the workflow starts, with a new token, and deleted when it stops. A webhook left by a crashed run of the same node is deleted at the next start.
- **No duplicates:** Resend may send an event again; the node recognizes it by its delivery ID and runs the workflow only once.
- The API key is never logged and is replaced by `[REDACTED]` if it shows up in an error.
- Events hold email addresses and, for received emails, their content: only send them to tools that are allowed to keep them.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Resend Trigger: the webhook URL must be public HTTPS. ...`
- **Cause:** `FUSION_WEBHOOK_BASE_URL` is `http://` or `localhost`: Resend cannot reach it.
- **Solution:** On a local installation, start a public HTTPS tunnel to the API and set `FUSION_WEBHOOK_BASE_URL` to `<tunnel address>/webhook` on the engine.

#### `Resend Trigger: the webhook capability is not available in this engine.`
- **Cause:** The engine running the workflow does not provide webhooks.
- **Solution:** Run the workflow on a Fusion engine with webhooks enabled.

#### `Resend error [401 restricted_api_key]: ...` when the workflow starts
- **Cause:** The key only has Sending access: it cannot create webhooks.
- **Solution:** Use a **Full access** key.

#### `Resend Trigger: could not delete the Resend webhook: ...`
- **Cause:** Resend refused the delete when the workflow stopped. The address is closed anyway.
- **Solution:** Remove the leftover webhook at **Webhooks** in Resend, or start the workflow again: the node deletes its leftover webhook at start.

#### No event for opens or clicks
- **Cause:** Open or click tracking is off for the sending domain.
- **Solution:** Turn on tracking for the domain in Resend (**Domains → your domain → Configuration**).

#### No event at all
- **Cause:** The workflow is not running, or the event is not the chosen one.
- **Solution:** Start the workflow and check `event`. While the workflow is **paused**, the node answers Resend that it is unavailable (`503`) and Resend retries later; events sent while it is **stopped** are not received.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
