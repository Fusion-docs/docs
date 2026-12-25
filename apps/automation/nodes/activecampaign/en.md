---
node_id: "activecampaign"
title: "ActiveCampaign"
description: "Manage the contacts, lists, tags, companies, deals and store orders of ActiveCampaign."
category: "Communication & Messaging"
subcategory: "Email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - activecampaign
  - crm
  - contacts
  - email-marketing
related_nodes:
  - brevo-contact-action
  - mailchimp-marketing
  - function
---

<!-- SECTION: header -->
# ActiveCampaign

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Manage your contacts and your sales in [ActiveCampaign](https://www.activecampaign.com), an email marketing and CRM service.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each node does one operation: add a contact, put a tag on a contact, create a deal, and so on.

### Key Features

- **Contacts:** Add, update, search and delete them, and manage their lists and tags
- **Companies and deals:** Follow your customers and your sales
- **Online store:** Send your customers and your orders to ActiveCampaign

### Use Cases

- Add the people who fill in a form on your website
- Put a tag on a contact after a purchase
- Create a deal when a customer asks for a price

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **ActiveCampaign** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **ActiveCampaign** node and fill in the API URL and the API key. In the resource list, choose `Contact`, then the operation `List search and filter contacts`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your contacts.

### Get Your API URL and Key

1. Sign in to ActiveCampaign and open **Settings**, then **Developer**.
2. Copy the **URL**, such as `https://youraccount.api-us1.com`, and the **Key**.

The key gives access to the whole account of its user. Keep it secret.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API URL | `apiUrl` | `string` | ✅ Yes | — | The URL of the **Developer** page |
| API Key | `apiKey` | `string` | ✅ Yes | — | The key of the **Developer** page |
| Resource | `resource` | `string` | ✅ Yes | `Account` | What to work with: see the list below |
| Contact Operation | `contactOperation` | `string` | ✅ Yes | — | What to do. The name changes with the resource: **Deal Operation**, **List Operation**, and so on |
| Data | `data` | `object` | ✅ Yes | — | The fields of the chosen operation: see the sections below |

| Resource | What it is |
|----------|------------|
| `Contact` | A person, with an email address |
| `List` | A group of contacts who receive your emails |
| `Tag` | A label to put on contacts |
| `Account` | A company |
| `Account Contact Association` | The link between a contact and a company |
| `Deal` | A sale to follow in a pipeline |
| `Connection` | The link between ActiveCampaign and your online store |
| `EcomCustomer` | A customer of your online store |
| `EcomOrder` | An order of your online store |

The form shows only the fields of the chosen operation.

### Lists of Results

The operations that return a list use these fields. They are under **Search Params**, or directly under **Tag** for the tags.

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Limit | `limit` | `number` | ❌ No | `20` | How many items to return, 100 at most |
| Offset | `offset` | `number` | ❌ No | `0` | How many items to skip: `20` shows the second page when **Limit** is `20` |
| Page | `page` | `number` | ❌ No | — | Leave it empty when you use **Offset** |

### Contact

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create a contact` | Add a new contact. It fails when the email exists already | **Email** |
| `Sync a contact` | Add the contact, or update it when the email exists already | **Email** |
| `Update a contact` | Change a contact | **ID**, **Email** and the fields to change |
| `Get a contact` | Read a contact | **ID** |
| `Delete a contact` | Delete a contact for good | **ID** |
| `List search and filter contacts` | List or search the contacts | **Search Params**, all optional |
| `Update list status for a contact` | Subscribe the contact to a list, or unsubscribe them | **Contact List Subscription** |
| `Get a contact tag associations` | List the tags of a contact | **ID** |
| `Add a tag to a contact` | Put a tag on a contact | **Contact Tag Subscription** |
| `Remove a tag from a contact` | Take a tag off a contact | **Contact Tag Subscription** |

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| ID | `id` | `number` | See above | — | The number of the contact |
| Email | `email` | `string` | See above | — | The email address |
| First Name | `firstName` | `string` | ❌ No | — | The first name |
| Last Name | `lastName` | `string` | ❌ No | — | The last name |
| Phone | `phone` | `string` | ❌ No | — | The phone number |
| Field Values | `fieldValues` | `array` | ❌ No | — | Your custom fields: **Field ID** and **Field Value** for each one |

**Contact List Subscription:**

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| List ID | `list` | `string` | ✅ Yes | — | The number of the list |
| Contact ID | `contact` | `string` | ✅ Yes | — | The number of the contact |
| Subscription Status | `status` | `string` | ✅ Yes | `1` | `1` subscribes the contact, `2` unsubscribes them |
| Source ID | `sourceid` | `number` | ❌ No | `0` | Type `4` to subscribe again a contact who unsubscribed |

Subscribe only people who agreed to receive your emails. A new subscription can also start an automation that sends emails.

**Contact Tag Subscription:** always replace the two default values.

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Contact ID | `contact` | `number` | ✅ Yes | `1` | The number of the contact |
| Tag ID | `tag` | `number` | ✅ Yes | `20` | The number of the tag, not its name |

**Search Params**, with **Limit** and **Offset**:

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Email | `email` | `string` | ❌ No | — | The exact email address |
| Email Like | `email_like` | `string` | ❌ No | — | A part of the email address |
| General Search | `search` | `string` | ❌ No | — | A part of the name, the email or the phone number |
| Phone Prefix | `phone` | `string` | ❌ No | — | The first digits of the phone number |
| List ID | `listid` | `string` | ❌ No | — | Only the contacts of this list |
| Tag ID | `tagid` | `number` | ❌ No | — | Only the contacts with this tag |
| Status | `status` | `string` | ❌ No | — | `-1` any, `0` unconfirmed, `1` active, `2` unsubscribed, `3` bounced |
| Contact IDs | `ids` | `array` | ❌ No | — | Only these contacts |
| Exclude Contact | `exclude` | `number` | ❌ No | — | Leave this contact out |
| Form ID | `formid` | `number` | ❌ No | — | Only the contacts who came from this form |
| Segment ID | `segmentid` | `string` | ❌ No | — | Only the contacts of this segment |

### List

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create a list` | Create a list | **List Name**, **List Slug**, **Sender URL**, **Sender Reminder** |
| `Retrieve a list` | Read a list | **id** |
| `Retrieve all lists` | List the lists | **searchParams**, all optional |
| `Delete a list` | Delete a list | **id** |
| `Create a list group permission` | Give a group of users access to a list | **listid**, **groupid** |

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| id | `id` | `string` | See above | — | The number of the list |
| List Name | `name` | `string` | To create | — | The name of the list |
| List Slug | `stringid` | `string` | To create | — | A short name with hyphens: `my-newsletter` |
| Channel | `channel` | `string` | ❌ No | `email` | `email` or `sms` |
| Sender URL | `sender_url` | `string` | ❌ No | — | The website of this list |
| Sender Reminder | `sender_reminder` | `string` | ❌ No | — | Why people receive your emails: `You signed up on our website` |
| Send Last Broadcast | `send_last_broadcast` | `boolean` | ❌ No | `false` | Send the last campaign to each new subscriber |
| Carbon Copy Emails | `carboncopy` | `string` | ❌ No | — | Addresses that receive a copy of every email, separated by commas |
| Subscription Notify Emails | `subscription_notify` | `string` | ❌ No | — | Addresses to tell when someone subscribes |
| Unsubscription Notify Emails | `unsubscription_notify` | `string` | ❌ No | — | Addresses to tell when someone unsubscribes |
| List Owner User ID | `user` | `number` | ❌ No | — | The user who owns the list |
| listid | `listid` | `number` | For the permission | — | The number of the list |
| groupid | `groupid` | `number` | For the permission | — | The number of the group of users |

### Tag

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create a tag` | Create a tag | **Tag Name** |
| `Retrieve a tag` | Read a tag | **id** |
| `Update a tag` | Change a tag | **id** and the fields to change |
| `Delete a tag` | Delete a tag, also from its contacts | **id** |
| `List all tags` | List or search the tags | **search** |

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| id | `id` | `number` | See above | — | The number of the tag |
| Tag Name | `tag` | `string` | To create | — | The name, 250 characters at most, without commas |
| Tag Type | `tagType` | `string` | ❌ No | `contact` | `contact` for contacts, `template` for email templates |
| Tag Description | `description` | `string` | ❌ No | — | A short text about the tag |
| search | `search` | `string` | ❌ No | — | A part of the name |
| type | `type` | `string` | ❌ No | `contact` | The type of tags to list |
| direction | `direction` | `string` | ❌ No | `asc` | `asc` or `desc` |
| order | `order` | `string` | ❌ No | `alpha` | The list is sorted by name |
| includeAutomationStatus | `includeAutomationStatus` | `string` | ❌ No | `1` | `1` also tells if an automation uses the tag |

### Account

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create an account` | Create a company | **Account Name** |
| `Update an account` | Change a company | **ID**, **Account Name**, **Owner ID** and the fields to change |
| `Get an account` | Read a company | **ID** |
| `Delete an account` | Delete a company. Its contacts stay | **ID** |
| `Bulk delete accounts` | Delete several companies | **ids** |
| `Get all accounts` | List the companies | **Search** |
| `List search and filter accounts` | Search the companies | **Search** |
| `Create an account note` | Add a note to a company | **ID**, **Account Note Content** |
| `Update an account note` | Change a note | **ID**, **Account Note ID**, **Account Note Content** |

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| ID | `id` | `number` | See above | — | The number of the company |
| Account Name | `name` | `string` | See above | — | The name. Two companies cannot have the same name |
| Account Website | `accountUrl` | `string` | ❌ No | — | The website |
| Owner ID | `owner` | `number` | ❌ No | `1` | The user who follows this company |
| Custom Fields | `fields` | `array` | ❌ No | — | Your custom fields: **Custom Field ID**, **Field Value**, and **Field Currency** for an amount |
| Note → Account Note ID | `noteId` | `string` | See above | — | The number of the note |
| Note → Account Note Content | `note` | `string` | See above | — | The text of the note |
| ids | `ids` | `array` | See above | — | The numbers of the companies to delete. When one does not exist, nothing is deleted |
| Search Params → Search | `search` | `string` | ❌ No | — | A part of the name |
| Search Params → Count Deals | `count_deals` | `boolean` | ❌ No | `false` | Also return the number of deals and contacts |

### Account Contact Association

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create an association` | Link a contact to a company | **Contact ID**, **Account ID** |
| `Update an association` | Change the job title | **id**, **Job Title** |
| `Get an association` | Read a link | **id** |
| `Delete an association` | Remove the link. The contact and the company stay | **id** |
| `Get all associations` | List the links | — |

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| id | `id` | `number` | See above | — | The number of the link |
| Contact ID | `contact` | `number` | See above | — | The number of the contact. A contact has one company only |
| Account ID | `account` | `number` | See above | — | The number of the company |
| Job Title | `jobTitle` | `string` | ❌ No | — | The job of the contact in this company |

### Deal

Create a pipeline in ActiveCampaign first: a new account has none.

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create a deal` | Create a deal | **Deal Title**, **Deal Value**, **Currency**, **Primary Contact ID** or **Account ID**, **Pipeline ID** or **Stage ID**, **Owner ID** |
| `Update a deal` | Change a deal | **Deal ID**, **Deal Status** and the fields to change |
| `Get a deal` | Read a deal | **Deal ID** |
| `Delete a deal` | Delete a deal | **Deal ID** |
| `Create a deal note` | Add a note | **Deal ID**, **Deal Note** |
| `Get a deal note` | Read a note | **Deal ID**, **Deal Note ID** |
| `Update a deal note` | Change a note | **Deal ID**, **Deal Note ID**, **Deal Note** |
| `Delete a deal note` | Delete a note | **Deal ID**, **Deal Note ID** |

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Deal ID | `id` | `number` | See above | — | The number of the deal |
| Deal Title | `title` | `string` | See above | — | The name of the deal |
| Deal Description | `description` | `string` | ❌ No | — | A longer text |
| Primary Contact ID | `contact` | `string` | See above | — | The number of the contact |
| Account ID | `account` | `string` | See above | — | The number of the company |
| Deal Value (Cents) | `value` | `number` | See above | — | The amount in cents: `45678` for $456.78 |
| Currency | `currency` | `string` | See above | — | Three small letters: `usd`, `eur`, `mad` |
| Pipeline ID | `group` | `string` | See above | — | The number of the pipeline |
| Stage ID | `stage` | `string` | See above | — | The number of the stage. Empty: the first stage of the pipeline |
| Owner ID | `owner` | `string` | See above | — | The user who follows the deal |
| Deal Percentage | `percent` | `number` | ❌ No | — | The progress of the deal |
| Deal Status | `status` | `number` | ❌ No | `0` | `0` open, `1` won, `2` lost |
| Custom Fields | `fields` | `array` | ❌ No | — | Your custom fields, as for a company |
| Note → Deal Note ID | `id` | `number` | See above | — | The number of the note |
| Note → Deal Note | `note` | `string` | See above | — | The text of the note |

### Connection

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create a connection` | Create the link with your store | **Service Name**, **External ID**, **Connection Name**, **Logo URL**, **Link URL** |
| `Get a connection` | Read a connection | **Connection ID** |
| `Update a connection` | Change a connection | **Connection ID** and the fields of the creation |
| `Delete a connection` | Delete a connection | **Connection ID** |
| `List all connections` | List the connections | **searchParams**, all optional |

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Connection ID | `id` | `string` | See above | — | The number of the connection |
| Service Name | `service` | `string` | See above | — | The name of the store service: `my-shop` |
| External ID | `externalid` | `string` | See above | — | The number of your store in this service |
| Connection Name | `name` | `string` | See above | — | The name to show in ActiveCampaign |
| Logo URL | `logoUrl` | `string` | See above | — | The address of a logo |
| Link URL | `linkUrl` | `string` | See above | — | The page where you manage the store |
| Connection Status | `status` | `number` | ❌ No | — | `0` error, `1` connected |
| Sync Status | `syncStatus` | `number` | ❌ No | — | `0` stopped, `1` running |
| List ID | `listId` | `string` | ❌ No | — | The list that receives the new contacts of the store |

**Filters** has **Service Filter** and **External ID Filter**.

### EcomCustomer

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create an e-commerce customer` | Add a customer. A contact with this email is created too | **Connection ID**, **External ID**, **Email** |
| `Get an e-commerce customer` | Read a customer | **id** |
| `Update an e-commerce customer` | Change a customer | **id**, **Connection ID**, **External ID**, **Email** |
| `Delete an e-commerce customer` | Delete a customer. The contact stays | **id** |
| `List e-commerce customers` | List the customers | **searchParams**, all optional |

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| id | `id` | `number` | See above | — | The number of the customer in ActiveCampaign |
| Connection ID | `connectionid` | `string` | See above | — | The number of the connection |
| External ID | `externalid` | `string` | See above | — | The number of the customer in your store |
| Email | `email` | `string` | See above | — | The email address |
| Accepts Marketing | `acceptsMarketing` | `string` | ❌ No | — | `1` when the customer accepts marketing emails, `0` when not |

**Filters** has **Filter Email**, **Filter External ID** and **Filter Connection ID**.

### EcomOrder

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `Create an e-commerce order` | Add an order | **External Order ID**, **Order Source**, **Customer Email**, **Order Products**, **Total Price**, **Currency**, **Connection ID**, **Customer ID**, **External Created Date** |
| `Get an e-commerce order` | Read an order | **ID** |
| `Update an e-commerce order` | Change an order | **ID**, all the **Order Products**, and the fields to change |
| `Delete an e-commerce order` | Delete an order | **ID** |
| `List e-commerce orders` | List the orders | **Search Params**, all optional |
| `List e-commerce order products` | List the products of all the orders | — |

When you update an order, send all its products again. ActiveCampaign removes the products that are not in the request.

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| ID | `id` | `number` | See above | — | The number of the order in ActiveCampaign |
| External Order ID | `externalid` | `string` | See above | — | The number of the order in your store |
| External Checkout ID | `externalcheckoutid` | `string` | For an abandoned cart | — | The number of the cart, instead of **External Order ID** |
| Order Source | `source` | `string` | To create | — | `1` for a new order, `0` for an old one. Only `1` starts the automations |
| Customer Email | `email` | `string` | To create | — | The email of the customer |
| Order Products | `orderProducts` | `array` | See above | — | The products: see below |
| Total Price (Cents) | `totalPrice` | `number` | To create | — | The total in cents, with shipping and tax |
| Shipping Amount (Cents) | `shippingAmount` | `number` | ❌ No | — | The shipping price |
| Tax Amount (Cents) | `taxAmount` | `number` | ❌ No | — | The tax |
| Discount Amount (Cents) | `discountAmount` | `number` | ❌ No | — | The total discount |
| Currency | `currency` | `string` | To create | — | Three capital letters: `USD`, `EUR`, `MAD` |
| Connection ID | `connectionid` | `number` | To create | — | The number of the connection |
| Customer ID | `customerid` | `number` | To create | — | The number of the customer in ActiveCampaign |
| Order URL | `orderUrl` | `string` | ❌ No | — | The page of the order in your store |
| External Created Date | `externalCreatedDate` | `string` | To create | — | When the order was placed: `2026-12-25T10:00:00Z` |
| External Updated Date | `externalUpdatedDate` | `string` | ❌ No | — | When the order last changed |
| Abandoned Date | `abandonedDate` | `string` | For an abandoned cart | — | When the customer left the cart |
| Shipping Method | `shippingMethod` | `string` | ❌ No | — | The delivery service |
| Order Number | `orderNumber` | `string` | ❌ No | — | The number shown to the customer |
| Order Discounts | `orderDiscounts` | `array` | ❌ No | — | **Discount Name**, **Discount Type** (`order` or `shipping`) and **Discount Amount** in cents |

Each product:

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Product Name | `name` | `string` | ✅ Yes | — | The name |
| Product Price (Cents) | `price` | `number` | ✅ Yes | — | The price of one item, in cents |
| Quantity | `quantity` | `number` | ✅ Yes | — | How many items |
| Product External ID | `externalid` | `string` | ✅ Yes | — | The number of the product in your store |
| Product Category | `category` | `string` | ❌ No | — | The category |
| SKU | `sku` | `string` | ❌ No | — | The stock code |
| Product Description | `description` | `string` | ❌ No | — | A short text |
| Product Image URL | `imageUrl` | `string` | ❌ No | — | The address of a picture |
| Product URL | `productUrl` | `string` | ❌ No | — | The page of the product |

**Filters** can use the connection, the customer, the email, the order number, the date and **Filter State**: `0` pending, `1` completed, `2` abandoned, `3` recovered, `4` waiting. **Orders** sorts the list: `ASC` or `DESC`.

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
| `success` | `object` | The answer of ActiveCampaign |
| `error` | `Error` | A field is missing, or ActiveCampaign refused the request |

### Output Structure

These examples show the most useful fields. ActiveCampaign returns more.

**One item:** the result is under the name of the item: `contact`, `list`, `tag`, `account`, `accountContact`, `deal`, `note`, `connection`, `ecomCustomer` or `ecomOrder`.

```json
{
  "contact": {
    "id": "2",
    "email": "sara@example.com",
    "firstName": "Sara",
    "lastName": "Alami",
    "phone": "0600000000",
    "cdate": "2026-12-25T09:03:33-06:00"
  }
}
```

**A list:** the name is plural: `contacts`, `lists`, `tags`, `accounts`, `accountContacts`, `connections`, `ecomCustomers`, `ecomOrders` or `ecomOrderProducts`.

```json
{
  "contacts": [
    { "id": "2", "email": "sara@example.com", "firstName": "Sara", "lastName": "Alami" }
  ],
  "meta": { "total": "1" }
}
```

**A deletion:** an empty object, `{}`. `Bulk delete accounts` returns `{ "meta": { "success": true } }`.

| Field | Description |
|-------|-------------|
| `id` | The number of the item, as a text. Many fields of the form need a number: see the examples |
| `cdate` | When the item was created |
| `meta.total` | The number of items in all the pages |

The subscription and the tag operations return the contact with `contactList` or `contactTag`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Add or Update a Contact

| Field | Value |
|-------|-------|
| Resource | `Contact` |
| Contact Operation | `Sync a contact` |
| Contact → Email | `sara@example.com` |
| Contact → First Name | `Sara` |

Use it when you do not know if the contact exists already.

---

### Example: Put a Tag on a New Contact

**Contact ID** needs a number, and ActiveCampaign returns the `id` as a text. Convert it first:

1. Add a **Function** node after the **ActiveCampaign** node of the example above:

```javascript
return { id: Number(input.contact.id) };
```

2. Add a second **ActiveCampaign** node with `Contact` and `Add a tag to a contact`. Next to **Contact ID**, click **Expression**, open **Function**, then `success`, and choose `id`.
3. In **Tag ID**, type the number of the tag. `List all tags` shows it.

---

### Example: Find a Contact by Email

| Field | Value |
|-------|-------|
| Resource | `Contact` |
| Contact Operation | `List search and filter contacts` |
| Contact → Search Params → Email | `sara@example.com` |

When nobody has this email, `contacts` is an empty list.

---

### Example: Create a Deal

| Field | Value |
|-------|-------|
| Resource | `Deal` |
| Deal Operation | `Create a deal` |
| Deal → Deal Title | `Website for Aba` |
| Deal → Primary Contact ID | `2` |
| Deal → Deal Value (Cents) | `45678` |
| Deal → Currency | `usd` |
| Deal → Pipeline ID | `1` |
| Deal → Owner ID | `1` |

The value is $456.78.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the contacts of ActiveCampaign
```

Type your own API URL and key, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the number, the name and the email of each contact, and the **Log** node shows them.

### Common Patterns

- **Website form:** Webhook Trigger → ActiveCampaign (`Sync a contact`) → Function → ActiveCampaign (`Add a tag to a contact`)
- **New sale:** Webhook Trigger → ActiveCampaign (`Create a deal`) → message to the team

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The list stops at 20 items

**Cause:** **Limit** is `20` by default.

**Solution:** Set **Limit** to `100`, and add `100` to **Offset** for each next page. `meta.total` shows the total.

#### Some requests fail in a big workflow

**Cause:** ActiveCampaign accepts 5 requests per second.

**Solution:** Add a pause between the requests.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Request failed with status 403` | The key is wrong, or its user does not have this permission | Copy the key again from **Settings**, then **Developer** |
| `404 not found` | The API URL is wrong | Copy the URL from the same page |
| `No Result found for` | The item does not exist, or it was deleted | Check its number. `Subscriber` means contact, and `CustomerAccount` means company |
| `Email address already exists in the system` | The contact exists already | Use `Sync a contact` |
| `The related contact does not exist` | The number of the contact is wrong | Check **Contact ID** |
| `The provided pipeline id does not exist` | The number of the pipeline is wrong, or the account has no pipeline | Create a pipeline in ActiveCampaign, and check **Pipeline ID** |
| `Commas are not allowed in tag names` | The tag name has a comma | Remove it |
| `Contact id is required for this operation` | The number is empty. The same message exists for the other resources | Fill in the number |
| `This field is required` | A required field is empty, such as **Email** | Fill it in |
| `Invalid number` | The value chosen with **Expression** is a text | Convert it with `Number(…)` in a **Function** node |
| `Invalid string` | The value chosen with **Expression** is a number | Convert it with `String(…)` in a **Function** node |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Brevo Contact](/docs/brevo-contact-action) - Manage contacts with Brevo
- [Mailchimp Marketing](/docs/mailchimp-marketing) - Manage audiences with Mailchimp
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
