---
node_id: "brevo-contact-action"
title: "Brevo Contact"
description: "Create, read, update and delete the contacts of Brevo."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - brevo
  - contact
  - email
  - marketing
related_nodes:
  - brevo-contact-attribute-action
  - brevo-email-action
  - brevo-sender-action
  - function
---

<!-- SECTION: header -->
# Brevo Contact

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Manage the people who receive your emails in [Brevo](https://www.brevo.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A contact is a person, with an email or your own ID, and details such as the first name. The node adds contacts, changes them, puts them in your lists and removes them.

### Key Features

- **One step to add or update:** `Create or Update` works whether the contact exists or not
- **Lists:** Add a contact to your lists, or remove it from them
- **Unsubscribe:** Stop the marketing emails or SMS of a contact

### Use Cases

- Add each new customer to a mailing list
- Keep Brevo up to date with your CRM
- Unsubscribe a person who asks for it

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Brevo Contact** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Brevo Contact** node. Type your **API Key** and choose the operation `Get Many`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your contacts.

### Get Your API Key

1. Sign in to Brevo and open [SMTP & API](https://app.brevo.com/settings/keys/api).
2. In the **API keys** tab, click **Generate a new API key** and give it a name.
3. Copy the key immediately. Brevo shows it only once.

If Brevo blocks unknown addresses, add the IP address of your Fusion server in [Authorized IPs](https://app.brevo.com/security/authorised_ips).

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create` | Add a contact. It fails if the contact already exists | **Email** or **External ID** |
| `Create or Update` | Add the contact, or change it if it exists | **Email** or **External ID** |
| `Get` | Read a contact | **Contact Identifier** |
| `Get Many` | List the contacts | — |
| `Update` | Change a contact. The empty fields are not changed | **Contact Identifier**, and at least one field to change |
| `Delete` | Delete a contact for ever | **Contact Identifier** |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Brevo API key |
| Partner Key | `partnerKey` | `string` | ❌ No | — | Only for the partners of Brevo |
| Operation | `operation` | `string` | ✅ Yes | `Create` | What to do: see the table above |
| Email | `email` | `string` | For the two `Create` | — | The email of the contact. Not needed if **External ID** is filled in |
| External ID | `extId` | `string` | ❌ No | — | Your own ID for this contact, such as `CUST-1001` |
| Contact Identifier | `contactIdentifier` | `string` | For `Get`, `Update`, `Delete` | — | The email of the contact, or another ID with **Identifier Type** |
| Identifier Type | `identifierType` | `string` | ❌ No | — | What **Contact Identifier** contains: see below |
| Attributes | `attributes` | `array` | ❌ No | — | The details of the contact: see below |
| List IDs | `listIds` | `string` | ❌ No | — | The lists where the contact is added, such as `2,5` |
| Unlink List IDs | `unlinkListIds` | `string` | ❌ No | — | For `Update`: the lists that the contact leaves |
| Email Blacklisted | `emailBlacklisted` | `boolean` | ❌ No | — | On: the contact receives no more marketing emails |
| SMS Blacklisted | `smsBlacklisted` | `boolean` | ❌ No | — | On: the contact receives no more marketing SMS |
| Update Enabled | `updateEnabled` | `boolean` | ❌ No | `true` | For `Create or Update`. Off: the node fails if the contact exists |
| Limit | `limit` | `number` | ❌ No | `50` | For `Get Many`, from 1 to 1000 |
| Offset | `offset` | `number` | ❌ No | `0` | For `Get Many`: the number of contacts to skip |
| Sort | `sort` | `string` | ❌ No | `desc` | For `Get Many`: `desc` for the newest first, `asc` for the oldest first |
| Modified Since | `modifiedSince` | `string` | ❌ No | — | For `Get Many`: only the contacts changed after this date, such as `2027-01-01T00:00:00.000Z` |
| Debug | `debug` | `boolean` | ❌ No | `false` | Write more details in the server logs |

The number of a list is written next to its name in Brevo, in **Contacts**, then **Lists**.

### Identifier Type

With an email, leave this field empty.

| Value | What to type in **Contact Identifier** |
|-------|----------------------------------------|
| `email_id` | The email |
| `ext_id` | Your own ID, the **External ID** |
| `contact_id` | The number given by Brevo |
| `phone_id` | The phone number for SMS |
| `whatsapp_id` | The WhatsApp number |
| `landline_number_id` | The landline number |

### Attributes

Click to add a line, and type the **Name** and the **Value**. The attribute must already exist in Brevo: create it with the [Brevo Contact Attribute](/docs/brevo-contact-attribute-action) node.

| Type of attribute | How to write the value |
|-------------------|------------------------|
| Text | `Sara` |
| Number | `32` |
| Yes or no | `true` or `false` |
| Date | `1994-05-20` |
| Multiple choice | `["Red", "Blue"]` |
| Category | The number of the choice, such as `2` |
| Phone, in `SMS` | With the country code: `+212600000000` |

To empty an attribute, type a space.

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

**`Get`:**

```json
{
  "id": 25,
  "email": "sara@example.com",
  "emailBlacklisted": false,
  "smsBlacklisted": false,
  "createdAt": "2027-01-15T10:00:00.000+01:00",
  "modifiedAt": "2027-01-15T10:00:00.000+01:00",
  "listIds": [2],
  "attributes": { "EXT_ID": "CUST-1001", "FIRSTNAME": "Sara", "LASTNAME": "Alami" }
}
```

| Operation | Result |
|-----------|--------|
| `Create` | `{ "id": 25 }` |
| `Create or Update` | `{ "id": 25 }` for a new contact, `{ "success": true, "statusCode": 204 }` for a contact that was changed |
| `Get Many` | `{ "contacts": […], "count": 120 }`. `count` is the total number of contacts |
| `Update`, `Delete` | `{ "success": true, "statusCode": 204 }` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Add a Customer

| Field | Value |
|-------|-------|
| Operation | `Create or Update` |
| Email | `sara@example.com` |
| External ID | `CUST-1001` |
| Attributes | `FIRSTNAME` = `Sara`, `LASTNAME` = `Alami` |
| List IDs | `2` |

---

### Example: Find a Customer with Your Own ID

| Field | Value |
|-------|-------|
| Operation | `Get` |
| Contact Identifier | `CUST-1001` |
| Identifier Type | `ext_id` |

---

### Example: Unsubscribe a Contact

| Field | Value |
|-------|-------|
| Operation | `Update` |
| Contact Identifier | `sara@example.com` |
| Email Blacklisted | On |

---

### Example: Read All the Contacts

`Get Many` gives 1000 contacts at most. For the next ones, add a second node with **Offset** `1000`, a third with `2000`, and so on.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Add a contact to Brevo
```

Start the workflow, then click the **Manual Trigger**. The answer appears in the **Log** node, and the contact in Brevo. Type your own API key first.

### Common Patterns

- **New customer:** Webhook Trigger → Brevo Contact (create or update) → Brevo Email
- **Copy to a table:** Schedule Trigger → Brevo Contact (get many) → Google Sheets

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### An attribute is not saved, and there is no error

**Cause:** This attribute does not exist in Brevo. Brevo ignores it without a message.

**Solution:** Check its name, or create it with the **Brevo Contact Attribute** node.

#### The contact is not in the list, and there is no error

**Cause:** With `Update`, Brevo ignores a list that does not exist.

**Solution:** Check the number of the list in Brevo.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Either email or extId is required` | **Email** and **External ID** are empty | Fill in one of them |
| `contactIdentifier is required` | **Contact Identifier** is empty | Type the email of the contact |
| `Update requires at least one field to modify` | Nothing to change | Fill in at least one field |
| `listIds must be a comma-separated list of positive integers, …` | The lists are not written as numbers | Write them like `2,5` |
| `limit must be an integer between 1 and 1000, …` | **Limit** is too big or too small | Type a number from 1 to 1000 |
| `HTTP 400 [duplicate_parameter]: Unable to create contact, email is already associated with another Contact` | The contact exists | Use `Create or Update` |
| `HTTP 400 [invalid_parameter]: Invalid email address, ID OR phone number` | **Contact Identifier** is your own ID, without its type | Choose `ext_id` in **Identifier Type** |
| `HTTP 400 [invalid_parameter]: Invalid email address` | The email is not written correctly | Correct the email |
| `HTTP 404 [document_not_found]: Contact does not exist` | No contact has this identifier | Check **Contact Identifier** and **Identifier Type** |
| `HTTP 401 [unauthorized]: Key not found` | **API Key** is wrong or was deleted | Copy the key again, or create a new one |
| `HTTP 401 [unauthorized]: We have detected you are using an unrecognised IP address …` | Brevo blocks the address of your server | Add this address in [Authorized IPs](https://app.brevo.com/security/authorised_ips) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Brevo Contact Attribute](/docs/brevo-contact-attribute-action) - Create the attributes of the contacts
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
