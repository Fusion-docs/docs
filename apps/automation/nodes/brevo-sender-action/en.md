---
node_id: "brevo-sender-action"
title: "Brevo Sender"
description: "Create, delete and list the email senders (name + address used in the From field) of a Brevo account."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - brevo
  - email
  - senders
  - marketing
related_nodes:
  - brevo-email-action
  - brevo-contact-action
---

<!-- SECTION: overview -->
# Brevo Sender

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage the **senders** of a **Brevo** account: the name and email address that appear in the *From* field of campaigns and transactional emails. The node can **create** a sender, **delete** one, or **list** them.

### Use Cases

- **Onboarding:** Create a sender for each new client or brand set up in another system.
- **Clean-up:** Delete senders that are no longer used.
- **Checks:** List the senders and their status before sending emails with the **Brevo Email** node.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Brevo API key (v3), sent in the `api-key` header. |
| `partnerKey` | `string` | No | `partner-key` header, only for Brevo solution partners. |

Create the key in Brevo: **profile menu → SMTP & API → API keys → Generate a new API key**.

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `Create` (default), `Delete` or `Get Many`. |
| `name` | `string` | `Create` | Yes | Sender display name, e.g. `Acme Support`. |
| `email` | `string` | `Create` | Yes | Sender email address. |
| `senderId` | `string` | `Delete` | Yes | Numeric ID of the sender, e.g. `15`. |
| `returnAll` | `boolean` | `Get Many` | No | Return every sender. Default `false`. |
| `limit` | `number` | `Get Many` | No | Number of senders to return when `returnAll` is off. Default `10`. |
| `debug` | `boolean` | all | No | Log the result in the server logs. Default `false`. |

> A new sender must be **verified** before it can send: Brevo asks the owner of the address to confirm it, unless the address belongs to a domain already authenticated in Brevo.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.email }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` / `array` | The Brevo answer (see below). |
| `error` | `Error` | Missing parameter, or the Brevo error, e.g. `HTTP 401 [unauthorized]: Key not found`. |

### Output Examples

#### Create

`id` is the new sender ID. `spfError` / `dkimError` are `true` when the domain of the address is not authenticated (SPF / DKIM) in Brevo.

```json
{
  "id": 15,
  "spfError": false,
  "dkimError": false
}
```

#### Delete

```json
{
  "success": true,
  "statusCode": 204
}
```

#### Get Many

```json
[
  {
    "id": 1,
    "name": "Acme",
    "email": "hello@acme.com",
    "active": true,
    "ips": []
  },
  {
    "id": 15,
    "name": "Acme Support",
    "email": "support@acme.com",
    "active": false,
    "ips": []
  }
]
```

`active` is `false` while the sender is not verified yet.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Brevo senders
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Brevo Sender Node:** Lists the senders.
3. **Log Node:** Displays them.

### Example Configurations

#### Create a sender

```json
{
  "apiKey": "{{ secrets.BREVO_API_KEY }}",
  "operation": "Create",
  "name": "Acme Support",
  "email": "support@acme.com"
}
```

#### Delete a sender

```json
{
  "apiKey": "{{ secrets.BREVO_API_KEY }}",
  "operation": "Delete",
  "senderId": "15"
}
```

#### List all senders

```json
{
  "apiKey": "{{ secrets.BREVO_API_KEY }}",
  "operation": "Get Many",
  "returnAll": true
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The API key gives full access to the Brevo account: use a key dedicated to Fusion and revoke it if it leaks.
- Only create senders for addresses you own; unverified senders cannot send.
- `Delete` cannot be undone.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `HTTP 401 [unauthorized]: Key not found`
- **Cause:** Wrong or revoked API key, or an SMTP key used instead of an API key.
- **Solution:** Generate a new key under **SMTP & API → API keys**.

#### `HTTP 400`: invalid parameter
- **Cause:** Invalid email address, or a sender with this address already exists.
- **Solution:** Check the address, or list the senders first.

#### `senderId must be a positive integer`
- **Cause:** `senderId` is not a number.
- **Solution:** Use the numeric `id` returned by `Create` or `Get Many`.

#### `HTTP 404` on Delete
- **Cause:** No sender has this ID.
- **Solution:** List the senders to get the right ID.

#### The sender is created but `active` is `false`
- **Cause:** The address is not verified yet.
- **Solution:** Confirm the address from the Brevo email, or authenticate its domain in Brevo.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: create, delete and list senders |

<!-- /SECTION: changelog -->
