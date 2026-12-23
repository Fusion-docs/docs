---
node_id: "mailchimp-transactional"
title: "Mandrill"
description: "Send a transactional email through Mailchimp Transactional (Mandrill), as raw HTML or from a stored template."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - mandrill
  - mailchimp
  - mailchimp-transactional
  - email
  - transactional-email
  - templates
related_nodes:
  - mailchimp
  - mailchimp-marketing
  - function
  - log
---

<!-- SECTION: header -->
# Mandrill

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Send a transactional email with [Mailchimp Transactional](https://mailchimp.com/developer/transactional/) (formerly Mandrill) — either your own HTML or a template stored in your account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node calls one of two Mandrill endpoints, depending on `useTemplate`:

```text
POST https://mandrillapp.com/api/1.0/messages/send.json           (HTML)
POST https://mandrillapp.com/api/1.0/messages/send-template.json  (template)
```

The API key travels **in the JSON body** (`key`), as Mandrill expects. Each run sends **one email to one recipient**.

### Key Features

- **Two content modes:** Raw HTML, or a stored template by slug
- **Template injection:** Fill editable template regions with `template_content`
- **Rejection detection:** A message Mandrill rejects is sent to the error output, with the reason
- **Custom sender name**

### Use Cases

- Order confirmations, receipts and invoices
- Password resets and verification links
- Alerts and notifications from a workflow
- Welcome emails after a sign-up

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Mailchimp Transactional (Mandrill) API key |
| `toEmail` | `string` | ✅ Yes | — | Recipient address |
| `subject` | `string` | ✅ Yes | — | Subject line |
| `fromEmail` | `string` | ✅ Yes | — | Sender address, on a verified sending domain |
| `fromName` | `string` | ❌ No | — | Sender display name |
| `useTemplate` | `boolean` | ❌ No | `false` | Use a stored template instead of HTML |
| `htmlContent` | `string` | Conditional | — | The email body. Used when `useTemplate` is `false` |
| `templateSlug` | `string` | Conditional | — | Template slug. Required when `useTemplate` is `true` |
| `templateContent` | `string` | ❌ No | `[]` | JSON array filling the template's editable regions |

### HTML Mode (`useTemplate: false`)

`htmlContent` is sent as the message body. It isn't checked by the node — an empty value sends an empty email.

### Template Mode (`useTemplate: true`)

- `templateSlug` is sent as `template_name`. Without it the node fails before calling the API.
- `htmlContent` is ignored.
- `subject` and `fromEmail` from the node are still sent, and override the template's own defaults.
- `templateContent` must be a **valid JSON** array of `{ "name", "content" }` objects, where `name` matches an `mc:edit` region in the template:

```json
[
  { "name": "main", "content": "<p>Thanks for your order!</p>" },
  { "name": "footer", "content": "See you soon" }
]
```

`templateContent` must be valid JSON, with double quotes around names and values.

> The node fills the template's editable regions (`template_content`) with these values.

### Sending Domain

`fromEmail` must belong to a domain you've added and verified (SPF and DKIM) in Mandrill. Otherwise the message is rejected.

### API Key

Create a key in Mandrill under **Settings → SMTP & API Info**. A **test key** accepts calls without delivering anything, which is useful while building. Store the key in Fusion's secret system:

```json
{
  "apiKey": "{{secrets.mandrillApiKey}}"
}
```

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — bind values with expressions, e.g. `toEmail: {{input.customer.email}}` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` | Mandrill's response, passed through unchanged |
| `error` | `Error` | A validation, API or rejection failure |

### Output Structure

Mandrill returns one entry per recipient — here always one:

```json
[
  {
    "email": "customer@example.com",
    "status": "sent",
    "_id": "abc123abc123abc123abc123abc123",
    "reject_reason": null,
    "queued_reason": null
  }
]
```

| `status` | Meaning | Output |
|----------|---------|--------|
| `sent` | Accepted and sent | `success` |
| `queued` / `scheduled` | Accepted, will be sent later | `success` |
| `rejected` | Refused — see `reject_reason` | `error` |
| `invalid` | Bad recipient address | `success` — check `status` yourself |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: HTML Email

```json
{
  "apiKey": "{{secrets.mandrillApiKey}}",
  "toEmail": "customer@example.com",
  "subject": "Your order has shipped",
  "fromEmail": "orders@yourcompany.com",
  "fromName": "Your Company",
  "htmlContent": "<h1>Good news!</h1><p>Your order is on its way.</p>"
}
```

---

### Example: Values from a Previous Node

```json
{
  "apiKey": "{{secrets.mandrillApiKey}}",
  "toEmail": "{{input.customer.email}}",
  "subject": "Invoice {{input.invoice.number}}",
  "fromEmail": "billing@yourcompany.com",
  "htmlContent": "<p>Hello {{input.customer.name}}, your invoice total is {{input.invoice.total}}.</p>"
}
```

---

### Example: Stored Template

```json
{
  "apiKey": "{{secrets.mandrillApiKey}}",
  "toEmail": "customer@example.com",
  "subject": "Welcome aboard",
  "fromEmail": "hello@yourcompany.com",
  "useTemplate": true,
  "templateSlug": "welcome-email",
  "templateContent": "[{\"name\": \"main\", \"content\": \"<p>Thanks for signing up!</p>\"}]"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Send a transactional email with Mandrill
```

### Common Patterns

- **Order confirmation:** Webhook (new order) → Mandrill → Database (store `_id`)
- **Alerting:** Monitor → If (threshold) → Mandrill
- **Several recipients:** List of emails → Loop → Mandrill
- **Bounce handling:** Mandrill → If (`status` = `invalid`) → Update CRM

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Transactional API Error: Invalid API key`

**Cause:** The key is wrong, revoked, or not a Transactional key (a Mailchimp Marketing key won't work).

**Solution:** Copy the key from Mandrill's **SMTP & API Info** page.

#### `Transactional API Error: unsigned` (or another `reject_reason`)

**Cause:** Mandrill rejected the message. `unsigned` means the sending domain isn't verified; others include `hard-bounce`, `spam`, `unsub` and `rule`.

**Solution:** Verify your domain's SPF/DKIM, and check the recipient isn't on your rejection list.

#### `Template Slug is required when useTemplate is true.`

**Cause:** Template mode is on but `templateSlug` is empty.

**Solution:** Set the slug, or turn `useTemplate` off.

#### `Unexpected token ... in JSON` / `... is not valid JSON`

**Cause:** `templateContent` isn't valid JSON — usually single quotes.

**Solution:** Use double quotes, as in the example above.

#### `Transactional API Error: No such template "..."`

**Cause:** The slug doesn't match a template in this account.

**Solution:** Check the slug (not the display name) in Mandrill → **Templates**.

#### The node succeeded but nothing arrived

**Cause:** A test API key, a `queued` status, or `status: invalid`.

**Solution:** Check `status` in the output and Mandrill's **Outbound → Activity** page.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Invalid API key` | Wrong key | Check the key |
| `Template Slug is required...` | Missing slug | Set `templateSlug` |
| JSON parse error | Bad `templateContent` | Use valid JSON |
| `unsigned` | Domain not verified | Set up SPF/DKIM |
| `hard-bounce` / `spam` / `unsub` | Recipient blocked | Check the rejection list |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Mailchimp](/docs/mailchimp) - Manage audiences and members
- [Mailchimp Marketing](/docs/mailchimp-marketing) - Marketing campaigns
- [Function](/docs/function) - Build the HTML body
- [Mailchimp Transactional API reference](https://mailchimp.com/developer/transactional/api/messages/) - Full API reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
