---
node_id: "zendesk"
title: "Zendesk"
description: "Manage Zendesk tickets, comments, users and organizations."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - zendesk
  - helpdesk
  - tickets
  - support
  - customers
related_nodes:
  - freshdesk
  - intercom
  - http-request
---

<!-- SECTION: header -->
# Zendesk

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Read, create, update and delete Zendesk tickets, add comments, and manage users and organizations.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Zendesk** node connects a workflow to Zendesk, a tool that keeps the questions of your customers as tickets.

> ⚠️ **Zendesk is a paid service.** This page describes the settings of the node, but the node was not tested with a real account.

> ⚠️ **Zendesk will remove API tokens on 30 April 2027.** This node logs in with an API token, so it may stop working after this date.

### Use Cases

- Create a ticket from a form or a message
- Add a comment to a ticket when an order changes
- Send the list of new tickets to your team every morning

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `subdomain` | `string` | ✅ Yes | — | First part of your Zendesk address, e.g. `acme` for `acme.zendesk.com` |
| `email` | `string` | ✅ Yes | — | Email of the agent who uses the token |
| `apiToken` | `string` | ✅ Yes | — | Zendesk API token |

> ⚠️ Keep the token private. Remove it before you export or share the workflow.

### How to Get the Token

You need to be an administrator of your Zendesk account.

1. Open **Admin Center** and go to **Apps and integrations → APIs**.
2. [Turn on API token access](https://support.zendesk.com/hc/en-us/articles/4408889192858-Managing-API-token-access-to-the-Zendesk-API).
3. Add an API token and copy it.
4. Paste it in `apiToken`, and write your Zendesk email in `email`.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `Get Many Tickets` | What to do. See the list below |

| Operation | What it does | Fields used |
|---|---|---|
| `Get Many Tickets` | List the tickets | `perPage`, `cursor` |
| `Get Ticket` | Read one ticket | `ticketId` |
| `Create Ticket` | Add a ticket | `subject`, `body`, `requesterName`, `requesterEmail`, `priority`, `ticketType`, `status` |
| `Update Ticket` | Change a ticket | `ticketId`, `subject`, `priority`, `ticketType`, `status` |
| `Delete Ticket` | Delete a ticket | `ticketId` |
| `Add Comment` | Add a comment to a ticket | `ticketId`, `body`, `commentPublic` |
| `Get Many Users` | List the users | `perPage`, `cursor` |
| `Get User` | Read one user | `userId` |
| `Create User` | Add a user | `name`, `userEmail`, `role` |
| `Get Many Organizations` | List the organizations | `perPage`, `cursor` |

### Ticket Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `ticketId` | `string` | For one ticket | — | ID of the ticket |
| `subject` | `string` | ❌ No | — | Subject of the ticket |
| `body` | `string` | For create and comment | — | Text of the ticket, or text of the comment |
| `requesterName` | `string` | ❌ No | — | Name of the customer. Zendesk creates the user if needed |
| `requesterEmail` | `string` | ❌ No | — | Email of the customer |
| `priority` | `enum` | ❌ No | — | `urgent`, `high`, `normal` or `low` |
| `ticketType` | `enum` | ❌ No | — | `problem`, `incident`, `question` or `task` |
| `status` | `enum` | ❌ No | — | `new`, `open`, `pending`, `hold`, `solved` or `closed` |
| `commentPublic` | `boolean` | ✅ Yes | `true` | On: the customer sees the comment. Off: internal note |

> ⚠️ Zendesk may send an email to the customer when you create a ticket or add a public comment. Turn off `commentPublic` for your first tests.

### User Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `userId` | `string` | For `Get User` | — | ID of the user |
| `name` | `string` | For `Create User` | — | Name of the user |
| `userEmail` | `string` | ❌ No | — | Email of the user |
| `role` | `enum` | ❌ No | — | `end-user`, `agent` or `admin` |

### List Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `perPage` | `number` | ❌ No | `25` | Results per page, from 1 to 100 |
| `cursor` | `string` | ❌ No | — | Leave it empty for the first page. For the next page, use the `page[after]` cursor of the last answer |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer from Zendesk |
| `error` | `Error` | Zendesk refused the request, or a setting is wrong |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the settings only. The token is left out.

### Example: List the Tickets

```json
{
  "subdomain": "acme",
  "email": "agent@example.com",
  "operation": "Get Many Tickets",
  "perPage": 25
}
```

### Example: Create a Ticket

```json
{
  "subdomain": "acme",
  "email": "agent@example.com",
  "operation": "Create Ticket",
  "subject": "Printer does not work",
  "body": "The printer on floor 2 does not print.",
  "requesterName": "Jane",
  "requesterEmail": "jane@example.com",
  "priority": "normal",
  "ticketType": "problem"
}
```

### Example: Add an Internal Note

```json
{
  "subdomain": "acme",
  "email": "agent@example.com",
  "operation": "Add Comment",
  "ticketId": "12",
  "body": "The customer called again.",
  "commentPublic": false
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Zendesk tickets
```

1. Open the **Zendesk** node. Fill in `subdomain`, `email` and `apiToken`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer from Zendesk. The example only reads tickets, it changes nothing.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Zendesk refuses the login

**Cause:** The email or the token is wrong, or API token access is off.

**Solution:** Check that token access is on in **Admin Center**, and that `email` is the email of an agent.

#### Zendesk is not found

**Cause:** `subdomain` is wrong.

**Solution:** Write only the first part of the address, e.g. `acme` and not `acme.zendesk.com`.

#### A new trial account asks you to contact Zendesk Customer Support

**Cause:** Zendesk locks some new accounts until its support checks them.

**Solution:** Select **Get help** on this message and wait for the answer of the support.

#### The list is not complete

**Cause:** The node reads one page at a time.

**Solution:** Read the next page with `cursor`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Freshdesk](/docs/freshdesk) - Manage tickets in Freshdesk
- [Intercom](/docs/intercom) - Talk with your customers in Intercom
- [HTTP Request](/docs/http-request) - Call any other API

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
