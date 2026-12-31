---
node_id: "resend"
title: "Resend"
description: "Send emails with Resend (single, batch, scheduled or from a template), read sent and received emails, and manage contacts, segments, broadcasts and domains."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - resend
  - email
  - transactional
  - broadcasts
  - contacts
related_nodes:
  - resend-trigger
  - sendgrid
  - postmark
---

<!-- SECTION: overview -->
# Resend

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Resend**, the email API for developers, from a workflow: send an email (now, scheduled, or from a published template), send up to 100 emails at once, read what was sent or received, and manage contacts, segments, broadcasts and sending domains. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Transactional emails:** Send a welcome email, a receipt or a password reset when something happens in another tool.
- **Scheduled reminders:** Schedule an email for a date ("in 1 hour" or an ISO date), then reschedule or cancel it.
- **Newsletters:** Add new sign-ups as contacts in a segment, then create and send a broadcast to that segment.
- **Domain setup:** Add a sending domain, get the DNS records to create, and start its verification.

### Operations

| Operation | Resend endpoint | What it does |
|-----------|-----------------|--------------|
| `sendEmail` | `POST /emails` | Sends one email, now or scheduled, with HTML, text or a template, attachments, tags and headers. |
| `sendBatchEmails` | `POST /emails/batch` | Sends up to 100 emails in one call. |
| `getEmail` | `GET /emails/{id}` | One sent email, with its last event (`delivered`, `opened`...). |
| `listEmails` | `GET /emails` | Sent emails, newest first. |
| `rescheduleEmail` | `PATCH /emails/{id}` | Changes when a scheduled email is sent. |
| `cancelEmail` | `POST /emails/{id}/cancel` | Cancels a scheduled email. |
| `listReceivedEmails` | `GET /emails/receiving` | Emails received on a receiving domain. |
| `getReceivedEmail` | `GET /emails/receiving/{id}` | One received email. |
| `createContact` | `POST /contacts` | Creates a contact, optionally in a segment. |
| `getContact` | `GET /contacts/{id or email}` | One contact, by ID or email address. |
| `updateContact` | `PATCH /contacts/{id or email}` | Changes a contact's name, subscription or properties. |
| `deleteContact` | `DELETE /contacts/{id or email}` | Deletes a contact. |
| `listContacts` | `GET /contacts` | Contacts, optionally of one segment. |
| `addContactToSegment` | `POST /contacts/{id or email}/segments/{segment id}` | Adds a contact to a segment. |
| `createSegment` | `POST /segments` | Creates a segment (formerly audience). |
| `listSegments` | `GET /segments` | Your segments. |
| `createBroadcast` | `POST /broadcasts` | Creates a broadcast to a segment, as a draft or sent right away. |
| `getBroadcast` | `GET /broadcasts/{id}` | One broadcast. |
| `listBroadcasts` | `GET /broadcasts` | Your broadcasts. |
| `sendBroadcast` | `POST /broadcasts/{id}/send` | Sends or schedules a draft broadcast. |
| `deleteBroadcast` | `DELETE /broadcasts/{id}` | Deletes a draft or scheduled broadcast. |
| `createDomain` | `POST /domains` | Adds a sending domain and returns its DNS records. |
| `listDomains` | `GET /domains` | Your domains. |
| `getDomain` | `GET /domains/{id}` | One domain, with its DNS records and status. |
| `verifyDomain` | `POST /domains/{id}/verify` | Starts the domain's DNS verification. |
| `deleteDomain` | `DELETE /domains/{id}` | Removes a domain. |
| `apiRequest` | any | Any other call under `https://api.resend.com`, e.g. `/templates` or `/topics`. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Resend API key, sent as a Bearer token. |

To get the key: in Resend, open **API Keys → Create API Key**. A **Sending access** key is enough for `sendEmail` and `sendBatchEmails`; every other operation needs **Full access**.

Without a verified domain, Resend only sends from `onboarding@resend.dev` to your own account address. To send to anyone, add and verify a domain (`createDomain`, then `verifyDomain`, or **Domains** in Resend).

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `sendEmail` | One of the operations above. |
| `from` | `string` | sendEmail, createBroadcast | | Sender, as `email@example.com` or `Name <email@example.com>`, on a verified domain. Required, except when a template sets it. |
| `to` | `string` | sendEmail | | Recipient, or several separated by commas (at most 50). |
| `cc`, `bcc` | `string` | sendEmail | | Copy and hidden copy recipients, separated by commas. |
| `replyTo` | `string` | sendEmail, createBroadcast | | Address(es) that replies go to. |
| `subject` | `string` | sendEmail, createBroadcast | | Subject line. Required, except when a template sets it. |
| `html` | `string` | sendEmail, createBroadcast | | HTML body. In broadcasts, `{{{contact.first_name\|there}}}` and `{{{RESEND_UNSUBSCRIBE_URL}}}` are filled per contact. |
| `text` | `string` | sendEmail, createBroadcast | | Plain-text body. When empty, Resend makes one from the HTML. |
| `templateId` | `string` | sendEmail | | ID or alias of a published Resend template, used instead of HTML and Text. |
| `templateVariables` | `object` | sendEmail | | Values for the template's variables, e.g. `{"PRODUCT": "Shoes", "PRICE": 29}`. |
| `scheduledAt` | `string` | sendEmail, rescheduleEmail, createBroadcast, sendBroadcast | | When to send: ISO 8601 (`2026-12-31T09:00:00Z`) or plain English (`in 1 hour`). Empty sends now. Required for `rescheduleEmail`. |
| `tags` | `object` | sendEmail | | Tags for tracking, as `{"name": "value"}`. Letters, digits, `_` and `-` only. |
| `headers` | `object` | sendEmail | | Custom email headers, e.g. `{"X-Entity-Ref-ID": "123"}`. |
| `attachments` | `object[]` | sendEmail | | Files, each `{"filename": "a.pdf", "content": "<base64>"}` or `{"filename": "a.pdf", "path": "https://..."}`; add `contentId` to show an image inline. At most 40 MB per email. |
| `idempotencyKey` | `string` | sendEmail, sendBatchEmails | | A unique key (e.g. an order ID) so that a retried run does not send twice. Resend keeps it 24 hours. |
| `emails` | `object[]` | sendBatchEmails | | 1 to 100 emails in Resend's format: `{"from", "to", "subject", "html"}`, plus `cc`, `bcc`, `reply_to`, `text`, `tags`, `headers`, `template`. No attachments or `scheduled_at` in a batch. |
| `emailId` | `string` | getEmail, rescheduleEmail, cancelEmail, getReceivedEmail | | ID of the email. |
| `contactEmail` | `string` | createContact | | Email address of the new contact. |
| `contact` | `string` | getContact, updateContact, deleteContact, addContactToSegment | | The contact's ID or email address. |
| `firstName`, `lastName` | `string` | createContact, updateContact | | The contact's name. |
| `unsubscribed` | `boolean` | createContact, updateContact | | On: the contact gets no broadcasts. Empty keeps it as it is. |
| `properties` | `object` | createContact, updateContact | | Custom properties that exist in Resend, e.g. `{"company": "Acme"}`. In `updateContact`, `null` clears one. |
| `segmentId` | `string` | createContact, listContacts, addContactToSegment, createBroadcast | | ID of a segment. Required for `addContactToSegment` and `createBroadcast`. |
| `segmentName` | `string` | createSegment | | Name of the new segment. |
| `broadcastName` | `string` | createBroadcast | | Internal name, shown only in Resend. |
| `sendNow` | `boolean` | createBroadcast | `false` | On: send (or schedule with `scheduledAt`) right away. Off: keep a draft for `sendBroadcast`. |
| `broadcastId` | `string` | getBroadcast, sendBroadcast, deleteBroadcast | | ID of the broadcast. |
| `domainName` | `string` | createDomain | | Domain or subdomain to send from, e.g. `mail.example.com`. |
| `region` | `enum` | createDomain | `us-east-1` | `us-east-1`, `eu-west-1`, `sa-east-1` or `ap-northeast-1`. |
| `domainId` | `string` | getDomain, verifyDomain, deleteDomain | | ID of the domain. |
| `limit` | `number` | list operations | `20` | Items to return, from 1 to 100. |
| `after` | `string` | list operations | | For the next page: the `nextCursor` of the previous run. |
| `before` | `string` | list operations | | For the previous page: an item ID. Not with `after`. |
| `method` | `enum` | apiRequest | `GET` | `GET`, `POST`, `PATCH`, `PUT` or `DELETE`. |
| `path` | `string` | apiRequest | | Path under `https://api.resend.com`, e.g. `/templates`. |
| `query` | `object` | apiRequest | | Query parameters, e.g. `{"limit": 50}`. |
| `body` | `object` | apiRequest | | JSON body for `POST`, `PATCH` and `PUT` (an array for `/emails/batch`). |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Resend, from 1000 to 300000 ms. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.email }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result described below, or Resend's answer. |
| `error` | `object` | The error, as `{ name, message, status }` (`status` is the HTTP status from Resend, when there is one). |

### Output Examples

#### sendEmail

```json
{
  "id": "4ef9a417-02e9-4d39-ad75-9611e0fcc33c",
  "to": ["jane@example.com"],
  "scheduledAt": null
}
```

#### sendBatchEmails

```json
{ "ids": ["ae2014de-c168-4c61-8267-70d2662a1ce1", "faccb7a5-8a28-4e9a-ac64-8da1cc3bc1cb"], "count": 2 }
```

#### List operations

```json
{
  "emails": [{ "id": "4ef9a417-02e9-4d39-ad75-9611e0fcc33c", "subject": "Welcome", "last_event": "delivered" }],
  "count": 1,
  "hasMore": true,
  "nextCursor": "4ef9a417-02e9-4d39-ad75-9611e0fcc33c"
}
```

The list key is `emails`, `contacts`, `segments`, `broadcasts` or `domains`. Put `nextCursor` in `after` to read the next page.

#### Other operations

- `rescheduleEmail`: `{ "id", "scheduledAt", "rescheduled": true }`; `cancelEmail`: `{ "id", "cancelled": true }`.
- `createContact`: `{ "id", "email" }`; `updateContact`: `{ "id", "updated": true }`; `deleteContact`: `{ "id", "deleted": true }`.
- `addContactToSegment`: `{ "segmentId", "added": true }`.
- `createBroadcast`: `{ "id", "sent", "scheduledAt" }`; `sendBroadcast`: `{ "id", "sent": true, "scheduledAt" }`.
- `verifyDomain`: `{ "id", "verificationStarted": true }`: the check runs in the background, `getDomain` shows the result.
- The `get*` operations, `createSegment`, `createDomain` and `apiRequest` return Resend's answer as it is.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send an email with Resend
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **Resend:** Sends the email.
3. **Log Node:** Displays the email ID.

### Example Configurations

#### Welcome email

```json
{
  "apiKey": "{{ secrets.RESEND_API_KEY }}",
  "operation": "sendEmail",
  "from": "Acme <hello@acme.com>",
  "to": "{{ input.email }}",
  "subject": "Welcome to Acme",
  "html": "<p>Hi {{ input.firstName }}, welcome aboard!</p>",
  "idempotencyKey": "welcome-{{ input.userId }}"
}
```

#### Email from a template, scheduled

```json
{
  "apiKey": "{{ secrets.RESEND_API_KEY }}",
  "operation": "sendEmail",
  "to": "{{ input.email }}",
  "templateId": "order-shipped",
  "templateVariables": { "ORDER": "{{ input.orderId }}" },
  "scheduledAt": "in 1 hour"
}
```

#### Add a sign-up to a segment

```json
{
  "apiKey": "{{ secrets.RESEND_API_KEY }}",
  "operation": "createContact",
  "contactEmail": "{{ input.email }}",
  "firstName": "{{ input.firstName }}",
  "segmentId": "78261eea-8f8b-4381-83c6-79fa7120f1cf"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows. Use a **Sending access** key when the workflow only sends emails.

- The node only calls `https://api.resend.com`, and never follows a redirect, so the key cannot be sent anywhere else.
- IDs and the `apiRequest` path are checked before the request is built, so a value can never change the host that is called.
- The key is never logged and is replaced by `[REDACTED]` if it shows up in an error.
- Sends are never retried automatically. Set `idempotencyKey` so that a workflow run that is retried does not send the same email twice.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Resend error [403 ...]: You can only send testing emails to your own email address ...`
- **Cause:** No verified domain: Resend only sends from `onboarding@resend.dev` to your own account address.
- **Solution:** Send to your own address while testing, or add and verify a domain at **Domains** in Resend and send from it.

#### `Resend error [...]: The ... domain is not verified ...`
- **Cause:** The `from` address uses a domain that is not verified yet.
- **Solution:** Finish the domain's DNS setup, run `verifyDomain`, and check its status with `getDomain`.

#### `Resend error [401 restricted_api_key]: ...`
- **Cause:** A Sending access key was used for an operation other than sending.
- **Solution:** Create a **Full access** key for this workflow.

#### `Resend error [401 ...]` or `[400 validation_error]: API key is invalid`
- **Cause:** The key is wrong or was deleted.
- **Solution:** Create a new key at **API Keys** in Resend and update the secret.

#### `Resend error [429 rate_limit_exceeded]: ...`
- **Cause:** More than 10 requests per second for the team.
- **Solution:** Space out the runs, or use `sendBatchEmails` for many emails.

#### `Resend error [429 daily_quota_exceeded]` or `monthly_quota_exceeded`
- **Cause:** The plan's sending quota is used up (the free plan sends 100 emails a day, 3,000 a month).
- **Solution:** Wait for the reset or upgrade the plan.

#### `Resend error: a template cannot be combined with HTML or Text ...`
- **Cause:** `templateId` was given together with `html` or `text`.
- **Solution:** Leave HTML and Text empty when you send from a template.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
