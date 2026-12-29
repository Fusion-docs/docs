---
node_id: "zammad"
title: "Zammad"
description: "Manage the tickets of a Zammad helpdesk, and list its users and organizations."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - zammad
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
# Zammad

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Read, create, update and delete the tickets of your Zammad helpdesk, and list its users and organizations.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Zammad** node connects a workflow to Zammad, a helpdesk tool that keeps the questions of your customers as tickets.

> ⚠️ **This node was not tested with a real account.** Zammad did not accept new trial accounts when this page was written. This page describes the settings of the node.

### Use Cases

- Create a ticket from a form or a message
- Send a list of open tickets to your team every morning
- Add a note to a ticket when something changes in another tool

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `host` | `string` | ✅ Yes | — | Address of your Zammad, e.g. `support.example.com` |
| `apiToken` | `string` | ✅ Yes | — | API token of your Zammad user |

> ⚠️ Keep the token private. Remove it before you export or share the workflow.

### How to Get the Token

1. Sign in to your Zammad and open your profile.
2. Open **Token Access** and create a new token.
3. Give it a name and choose its permissions. See the list below.
4. Copy the token and paste it in `apiToken`.

| To do this | Permission |
|---|---|
| Read, create and update tickets | `ticket.agent` |
| Delete a ticket | `admin` |
| List users | `ticket.agent` or `admin.user` |
| List organizations | `ticket.agent` or `admin.organization` |

The token cannot do more than your user can do.

You can use [Zammad's own hosting](https://zammad.com/en/pricing), which is paid, or install Zammad on your own server.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `Get Many Tickets` | What to do. See the list below |

| Operation | What it does | Fields used |
|---|---|---|
| `Get Many Tickets` | List the tickets | `expand`, `page`, `perPage` |
| `Get Ticket` | Read one ticket | `ticketId`, `expand` |
| `Search Tickets` | Find tickets | `query`, `expand`, `page`, `perPage` |
| `Create Ticket` | Add a ticket | `title`, `group`, `customer`, `body`, `articleType`, `articleInternal`, `state`, `priority` |
| `Update Ticket` | Change a ticket | `ticketId`, `group`, `body`, `articleType`, `articleInternal`, `state`, `priority` |
| `Delete Ticket` | Delete a ticket | `ticketId` |
| `Get Many Users` | List the users | `page`, `perPage` |
| `Get Many Organizations` | List the organizations | `page`, `perPage` |

### Ticket Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `ticketId` | `string` | For one ticket | — | ID of the ticket |
| `title` | `string` | For create | — | Title of the ticket |
| `group` | `string` | For create | — | Name of the group, e.g. `Users` |
| `customer` | `string` | For create | — | ID or email of the customer. A new email also creates the user |
| `body` | `string` | For create | — | Text of the message. On update, it adds a new message to the ticket |
| `articleType` | `enum` | ✅ Yes | `note` | Type of the message: `note`, `email`, `phone` or `web` |
| `articleInternal` | `boolean` | ✅ Yes | `false` | Turn it on to hide the message from the customer |
| `state` | `string` | ❌ No | — | Name of the state, e.g. `new`, `open` or `closed` |
| `priority` | `string` | ❌ No | — | Name of the priority, e.g. `2 normal` |

> ⚠️ With `articleType` set to `email`, Zammad may send a real email to the customer. Use `note` for your first tests.

### List and Search Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `query` | `string` | For search | — | Words to find, or a filter such as `state.name:open` |
| `expand` | `boolean` | ✅ Yes | `false` | Show names, e.g. of the group and the state, and not only their IDs |
| `page` | `number` | ❌ No | `1` | Page to read. The first page is 1 |
| `perPage` | `number` | ❌ No | `25` | Results per page |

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
| `success` | `object` | The answer from Zammad |
| `error` | `Error` | Zammad refused the request, or a setting is wrong |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the settings only. The token is left out.

### Example: Find the Open Tickets

```json
{
  "host": "support.example.com",
  "operation": "Search Tickets",
  "query": "state.name:open",
  "expand": true,
  "page": 1,
  "perPage": 25
}
```

### Example: Create a Ticket

```json
{
  "host": "support.example.com",
  "operation": "Create Ticket",
  "title": "Printer does not work",
  "group": "Users",
  "customer": "jane@example.com",
  "body": "The printer on floor 2 does not print.",
  "articleType": "note",
  "articleInternal": false,
  "state": "new",
  "priority": "2 normal"
}
```

### Example: Close a Ticket with an Internal Note

```json
{
  "host": "support.example.com",
  "operation": "Update Ticket",
  "ticketId": "12",
  "body": "Solved by phone.",
  "articleType": "note",
  "articleInternal": true,
  "state": "closed"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List tickets from Zammad
```

1. Open the **Zammad** node. Fill in `host` and `apiToken`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer from Zammad. The example only reads tickets, it changes nothing.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Zammad refuses the token

**Cause:** The token is wrong, or it was deleted.

**Solution:** Create a new token in your profile, under **Token Access**.

#### Zammad says you do not have the permission

**Cause:** The token or your user does not have the right to do this operation.

**Solution:** Check the permission list in the configuration section. To delete a ticket, you need `admin`.

#### The ticket is not created

**Cause:** A field is empty, or the group does not exist.

**Solution:** Fill in `title`, `group`, `customer` and `body`. Write the name of the group as it is in Zammad.

#### The ticket is not found

**Cause:** `ticketId` is not the number that you see on the ticket.

**Solution:** Zammad has an ID and a ticket number, and they are different. Use `Search Tickets` to find the ID.

#### The answer shows only numbers for the group and the state

**Cause:** `expand` is off.

**Solution:** Turn on `expand`.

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
