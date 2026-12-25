---
node_id: "brevo-contact-attribute-action"
title: "Brevo Contact Attribute"
description: "Create, read, update and delete the attributes of the contacts of Brevo."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - brevo
  - contact
  - attribute
  - marketing
related_nodes:
  - brevo-contact-action
  - brevo-email-action
  - brevo-sender-action
  - function
---

<!-- SECTION: header -->
# Brevo Contact Attribute

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Manage the fields that describe your contacts in [Brevo](https://www.brevo.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

An attribute is a field of all the contacts, such as `FIRSTNAME` or `CITY`. This node creates the fields. To write a value for one person, use the [Brevo Contact](/docs/brevo-contact-action) node.

### Key Features

- **All the types:** Text, number, date, yes or no, and choices
- **Choices:** Give the list of the allowed values
- **Formulas:** Let Brevo calculate a value, such as the total of the orders

### Use Cases

- Prepare a Brevo account before importing contacts
- Add a new choice to a list of values
- Check that an attribute exists

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Brevo Contact Attribute** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Brevo Contact Attribute** node. Type your **API Key** and choose the operation `Get Many`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the attributes of your account.

### Get Your API Key

1. Sign in to Brevo and open [SMTP & API](https://app.brevo.com/settings/keys/api).
2. In the **API keys** tab, click **Generate a new API key** and give it a name.
3. Copy the key immediately. Brevo shows it only once.

If Brevo blocks unknown addresses, add the IP address of your Fusion server in [Authorized IPs](https://app.brevo.com/security/authorised_ips).

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Get Many` | List all the attributes | — |
| `Get` | Read an attribute | **Category**, **Name** |
| `Create` | Create an attribute | **Category**, **Name**, and the fields of the category |
| `Update` | Change the choices or the formula of an attribute | **Category**, **Name**, and the fields to change |
| `Delete` | Delete an attribute, with its value in all the contacts | **Category**, **Name** |

### Category

| Category | What it contains | Fields for `Create` |
|----------|------------------|---------------------|
| `normal` | A detail of the contact. This is the most common category | **Type**, and **Multiple Choice Options** for `multiple-choice` |
| `category` | One choice in a list | **Type** `category`, and **Enumeration** |
| `transactional` | The details of an order | **Type** |
| `calculated` | A value calculated for each contact | **Value** |
| `global` | A value calculated for all the contacts | **Value** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Brevo API key |
| Partner Key | `partnerKey` | `string` | ❌ No | — | Only for the partners of Brevo |
| Operation | `operation` | `string` | ✅ Yes | `Get Many` | What to do: see the table above |
| Category | `attributeCategory` | `string` | Except for `Get Many` | — | The category: see the table above |
| Name | `attributeName` | `string` | Except for `Get Many` | — | The name of the attribute, such as `CITY` |
| Type | `attributeType` | `string` | For `Create` | — | `text`, `date`, `float` (a number), `boolean` (yes or no), `multiple-choice`, `category`, `id` or `user` |
| Value | `attributeValue` | `string` | For `calculated` and `global` | — | The formula: see below |
| Multiple Choice Options | `multiCategoryOptions` | `array` | ❌ No | — | The choices of a `multiple-choice` attribute |
| Is Recurring | `isRecurring` | `boolean` | ❌ No | — | On: Brevo calculates the value again regularly |
| Enumeration | `enumeration` | `array` | ❌ No | — | The choices of a `category` attribute: a number (**Value**) and a text (**Label**) |
| Raw Payload (JSON) | `payloadJson` | `string` | ❌ No | — | Other fields of the Brevo API, in JSON: `{"type": "text"}`. The fields above are used first |
| Debug | `debug` | `boolean` | ❌ No | `false` | Write more details in the server logs |

### Formulas

The formulas use the `transactional` attributes. For example, with `ORDER_ID` (type `id`) and `ORDER_PRICE` (type `float`):

| Formula | Result |
|---------|--------|
| `SUM[ORDER_PRICE]` | The total of the orders |
| `COUNT[ORDER_ID]` | The number of orders |
| `COUNT[ORDER_ID,ORDER_PRICE,>,50]` | The number of orders of more than 50 |

Create the `transactional` attribute of type `id` first. Brevo needs it before the others.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Brevo |
| `error` | `Error` | A field is missing, or Brevo refused the operation |

### Output Structure

**`Get`:** the attribute. An attribute with choices also gives them.

```json
{
  "name": "LEVEL",
  "category": "category",
  "enumeration": [
    { "value": 1, "valueStr": "1", "label": "Bronze" },
    { "value": 2, "valueStr": "2", "label": "Gold" }
  ]
}
```

| Operation | Result |
|-----------|--------|
| `Get Many` | `{ "attributes": […] }` |
| `Create` | `{}`: an empty object means that the attribute was created |
| `Update`, `Delete` | `{ "success": true, "statusCode": 204 }` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Text Attribute

| Field | Value |
|-------|-------|
| Operation | `Create` |
| Category | `normal` |
| Name | `CITY` |
| Type | `text` |

You can now use `CITY` in the **Attributes** of the **Brevo Contact** node.

---

### Example: Create a List of Choices

| Field | Value |
|-------|-------|
| Operation | `Create` |
| Category | `category` |
| Name | `LEVEL` |
| Type | `category` |
| Enumeration | **Value** `1` and **Label** `Bronze`, then **Value** `2` and **Label** `Gold` |

To give the level Gold to a contact, write `2` in the **Brevo Contact** node.

---

### Example: Add a Choice

| Field | Value |
|-------|-------|
| Operation | `Update` |
| Category | `category` |
| Name | `LEVEL` |
| Enumeration | `1` = `Bronze`, `2` = `Gold`, `3` = `Platinum` |

For a `multiple-choice` attribute, type only the new choice in **Multiple Choice Options**. The old choices stay.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the names of the contact attributes
```

Start the workflow, then click the **Manual Trigger**. The names of the attributes appear in the **Log** node. Type your own API key first.

### Common Patterns

- **Prepare an import:** Brevo Contact Attribute (create) → Brevo Contact (create or update)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The type of an attribute does not change

**Cause:** Brevo cannot change the type of an attribute.

**Solution:** Delete the attribute and create it again. Its value is lost in all the contacts.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `attributeCategory is required` | **Category** is empty | Choose the category |
| `attributeName is required` | **Name** is empty | Type the name |
| `'type' is required when creating a '…' attribute` | **Type** is empty | Choose the type |
| `'value' is required when creating a '…' attribute` | **Value** is empty | Type the formula |
| `Update requires at least one field to modify` | Nothing to change. A text, number or date attribute has nothing that can be updated | Fill in the choices or the formula |
| `Brevo contact attribute not found for category '…' and name '…'` | No attribute has this name in this category | Check both fields with `Get Many` |
| `payloadJson is not valid JSON: …` | The text is not correct JSON | Write it like `{"type": "text"}` |
| `HTTP 400 [invalid_parameter]: Attribute name must be unique` | The attribute exists | Use another name |
| `HTTP 400 [invalid_parameter]: Incorrect formula. …` | Brevo does not know this formula | Write it like `SUM[ORDER_PRICE]` |
| `HTTP 400 [invalid_parameter]: The variable used in the formula is not a transactional attribute` | The formula uses another category | Use a `transactional` attribute |
| `HTTP 400 [invalid_parameter]: There must be one Transactional Attribute as Primary Key` | The first `transactional` attribute is not an `id` | Create one of type `id` first |
| `HTTP 404 [document_not_found]: Attribute not found` | The attribute does not exist | Check its name and category |
| `HTTP 401 [unauthorized]: Key not found` | **API Key** is wrong or was deleted | Copy the key again, or create a new one |
| `HTTP 401 [unauthorized]: We have detected you are using an unrecognised IP address …` | Brevo blocks the address of your server | Add this address in [Authorized IPs](https://app.brevo.com/security/authorised_ips) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Brevo Contact](/docs/brevo-contact-action) - Write the values of the attributes for a contact
- [Brevo Email](/docs/brevo-email-action) - Send an email
- [Brevo Sender](/docs/brevo-sender-action) - Manage the addresses that send the emails
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
