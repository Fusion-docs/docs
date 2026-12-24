---
node_id: "odoo"
title: "Odoo"
description: "Interact with Odoo ERP via JSON-RPC - manage records, query data, and call methods."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - odoo
  - erp
  - crm
  - json-rpc
  - records
  - business
related_nodes:
  - hub-spot
  - copper
  - clearbit
---

<!-- SECTION: header -->
# Odoo

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Read and write the records of an Odoo instance over JSON-RPC, from the CRM to stock and accounting.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node talks to an Odoo instance over JSON-RPC: it reads records, creates, updates and deletes them, lists the fields of a model and calls a method of the ORM.

### Use Cases

- Create a lead in the CRM from a form or an email.
- Read the orders of the day and send them to a report.
- Keep a product catalogue in step with another system.

### How It Works

1. The node signs in with the database name, the user and the API key.
2. It calls the chosen operation on the chosen model.
3. The answer leaves on `success`; any refusal leaves on `error`.

Odoo checks the rights of the user behind the API key, so a call can be refused for that reason alone.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `host` | `string` | Yes | — | URL of the instance, for example `https://mycompany.odoo.com` |
| `database` | `string` | Yes | — | Name of the Odoo database |
| `username` | `string` | Yes | — | Login email or user name |
| `apiKey` | `string` | Yes | — | API key of that user, used in place of the password |

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `Search & Read` | `Search & Read`, `Create Record`, `Update Record`, `Delete Record`, `Get Fields`, `Call Method` |
| `modelName` | `select` | Yes | — | Model to work on: `res.partner`, `crm.lead`, `sale.order`, `sale.order.line`, `purchase.order`, `purchase.order.line`, `account.move`, `account.move.line`, `stock.picking`, `stock.move`, `product.product`, `product.template`, `project.project`, `project.task`, `hr.employee`, `res.users`, `res.company` |

### Parameters of each operation

Only the block of the chosen operation is read; the others are ignored.

| Operation | Block | Fields |
|-----------|-------|--------|
| `Search & Read` | `searchReadParams` | `domain` (Odoo domain), `fields` (array), `limit` (number, 25 by default), `offset` (number) |
| `Create Record` | `createParams` | `values` (object, required) |
| `Update Record` | `updateParams` | `recordId` (number, required), `values` (object, required) |
| `Delete Record` | `deleteParams` | `recordId` (number, required) |
| `Get Fields` | `getFieldsParams` | `attributes` (array, `["string", "type", "required"]` by default) |
| `Call Method` | `callMethodParams` | `method` (text, required), `args` (array), `kwargs` (object) |

### API key

In Odoo, open **Preferences -> Account Security -> New API Key**. The key replaces the password of that user, and it carries the same rights, so give it a user whose rights match what the workflow does.

### Plan

On Odoo's own pricing plans, the external API is only available on the **Custom** plan, not on One App Free or Standard. A new Odoo Online trial also accepted the calls of this node when it was tested in December 2026. See [External API](https://www.odoo.com/documentation/18.0/developer/reference/external_api.html) in the Odoo documentation.

The temporary databases of `https://demo.odoo.com/start` do not work with this node: their shared host answers `404` on `/jsonrpc`. Use an instance that has its own address, such as `https://mycompany.odoo.com`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `any` | What the operation returns |
| `error` | `Error` | Odoo refused the call, or a required field of the block is missing |

### Output Structure

What comes back depends on the operation:

| Operation | Content |
|-----------|---------|
| `Search & Read` | The records that match the domain, with the fields asked for |
| `Create Record` | The id of the new record |
| `Update Record`, `Delete Record` | Whether the write was accepted |
| `Get Fields` | The fields of the model, with the attributes asked for |
| `Call Method` | Whatever the called method returns |

`Search & Read` returns an array directly, without a wrapper object. Every record carries its `id`, even when `id` is not listed in `fields`:

```json
[
  { "id": 3, "name": "Jane Doe", "email": "jane@example.com" },
  { "id": 1, "name": "My Company", "email": "info@example.com" }
]
```

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Read the customers

```json
{
  "operation": "Search & Read",
  "modelName": "res.partner",
  "searchReadParams": {
    "domain": [["customer_rank", ">", 0]],
    "fields": ["name", "email", "phone"],
    "limit": 20
  }
}
```

### Create a lead

```json
{
  "operation": "Create Record",
  "modelName": "crm.lead",
  "createParams": {
    "values": { "name": "{{input.subject}}", "email_from": "{{input.email}}" }
  }
}
```

### Read the fields of a model

```json
{
  "operation": "Get Fields",
  "modelName": "sale.order",
  "getFieldsParams": { "attributes": ["string", "type", "required"] }
}
```

Use it once when you do not know the technical name of a field.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read records from Odoo and log them
```

The workflow is **Manual Trigger -> odoo -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `Not authenticated — call authenticate() first`

The node could not sign in, so the operation was never sent. This message was seen with a host that answers `404` on `/jsonrpc`. Check that `host` is the address of your own instance, then check the database name, the user and the API key.

#### `Access Denied`

The user, the API key or the database name is wrong. The database is not always the same as the subdomain: read it in **Settings -> About**.

#### The call returns nothing

The domain matched no record. Try an empty domain `[]` first, then narrow it down.

#### `Object ... doesn't exist` or an unknown field

The technical name is not the label shown in the interface. Run `Get Fields` on the model to read the real names.

#### `AccessError` on create or write

The key carries the rights of its user. Use a user that is allowed to write on that model, or ask the Odoo administrator for the right group.

#### The free trial ended

An Odoo online trial lasts a limited time. When it expires the instance stops answering and every call fails on `error`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [hub-spot](/docs/hub-spot)
- [copper](/docs/copper)
- [clearbit](/docs/clearbit)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
