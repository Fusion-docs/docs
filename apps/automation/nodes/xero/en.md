---
node_id: "xero"
title: "Xero"
description: "Read and manage accounts, contacts, invoices, items and payments in Xero."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - xero
  - accounting
  - invoices
  - contacts
  - payments
related_nodes:
  - quickbooks
  - invoice-ninja
  - stripe
---

<!-- SECTION: header -->
# Xero

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Read and manage the accounts, contacts, invoices, items and payments of your Xero organisation.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Xero** node connects a workflow to Xero, an online accounting service. It works with **accounts**, **contacts**, **invoices**, **items** and **payments**.

> ⚠️ **Four operations do not work: `updateItem`, `deleteContact`, `deleteInvoice` and `deletePayment`.** Do these actions on the Xero website. See the troubleshooting section.

### Use Cases

- Create a draft invoice when a customer accepts a quote
- Add new customers from a form to your Xero contacts
- Send the list of invoices to your team every week

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `accessToken` | `string` | ✅ Yes | — | Access token from Xero. It stops working after 30 minutes |
| `tenantId` | `string` | ❌ No | — | ID of your Xero organisation. We recommend to fill it in |
| `baseUrl` | `string` | ❌ No | `https://api.xero.com/api.xro/2.0` | Address of the Xero API. Do not change it |

> ⚠️ Keep the token private. Remove it before you export or share the workflow.

### How to Get the Token

You can test for free with the **Demo Company** of Xero. It contains made-up data, and Xero resets it after 28 days.

1. Create a free account on [Xero Developer](https://developer.xero.com/), and open **My Apps**.
2. Create a **Web app**. Use `http://localhost/` as the redirect address.
3. Copy the **Client ID**, and generate a **Client Secret**.
4. Open this address in your browser, with your own Client ID:

   ```text
   https://login.xero.com/identity/connect/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=http://localhost/&scope=accounting.settings%20accounting.contacts%20accounting.invoices%20accounting.payments&state=123
   ```

5. Choose your organisation, and allow access. The next page does not load: this is normal. Copy the text after `code=` in its address, up to the next `&`.
6. Ask for the token in the next 5 minutes:

   ```bash
   curl -X POST https://identity.xero.com/connect/token -u "CLIENT_ID:CLIENT_SECRET" -d grant_type=authorization_code -d code=CODE -d redirect_uri=http://localhost/
   ```

7. Copy the value of `access_token` into `accessToken`.
8. Ask for your organisations, and copy the `tenantId` of the right one:

   ```bash
   curl https://api.xero.com/connections -H "Authorization: Bearer ACCESS_TOKEN"
   ```

[Xero explains these steps here](https://developer.xero.com/documentation/guides/oauth2/auth-flow).

### Scopes

| To work with | Scope |
|---|---|
| Accounts and items | `accounting.settings` |
| Contacts | `accounting.contacts` |
| Invoices | `accounting.invoices` |
| Payments | `accounting.payments` |

### Operation

Choose one value for `operation`. The default is `getAccounts`.

| Resource | Works | Does not work |
|---|---|---|
| Accounts | `getAccounts`, `createAccount`, `updateAccount` | — |
| Contacts | `getContacts`, `getContact`, `createContact`, `updateContact` | `deleteContact` |
| Invoices | `getInvoices`, `getInvoice`, `createInvoice`, `updateInvoice` | `deleteInvoice` |
| Items | `getItems`, `getItem`, `createItem`, `deleteItem` | `updateItem` |
| Payments | `getPayments`, `createPayment` | `deletePayment` |

> ⚠️ When you change the operation, some fields become empty. Check them again before you save.

### IDs

The operations that read, update or delete one element need its ID: `accountId`, `contactId`, `invoiceId`, `itemId` or `paymentId`. You find the IDs in the lists.

### List Filters

| Field | Used in | Description |
|---|---|---|
| `where` | All lists | Condition, e.g. `Type=="BANK"` for accounts |
| `order` | All lists | Field used to sort the list, e.g. `Name ASC` |
| `ifModifiedSince` | All lists | Only what changed after this date |
| `includeArchived` | Contacts, invoices, items | Also show the archived elements |
| `IDs`, `ContactIDs`, `Statuses` | Invoices | Only these invoices, contacts or statuses |
| `page` | Invoices | Page to read |

### Account Fields

| Field | Description |
|---|---|
| `Code` | Your code for the account, e.g. `400` |
| `Name` | Name of the account |
| `Type` | Type, e.g. `REVENUE` or `EXPENSE` |
| `Description`, `TaxType` | Text and tax type |
| `EnablePaymentsToAccount` | Allow payments to this account |

### Contact Fields

| Field | Description |
|---|---|
| `Name` | Name of the contact |
| `FirstName`, `LastName`, `EmailAddress` | Details of the person |
| `Phones`, `Addresses` | Lists of phone numbers and addresses |
| `IsSupplier`, `IsCustomer` | Type of contact |

### Invoice Fields

| Field | Description |
|---|---|
| `Type` | `ACCREC` for a sales invoice, `ACCPAY` for a bill. Needed to create an invoice |
| `ContactID` or `ContactName` | The customer or the supplier |
| `LineItems` | The lines. Each one has a `Description`, a `Quantity`, a `UnitAmount` and an `AccountCode`. Needed to create an invoice |
| `Date`, `DueDate` | Dates, e.g. `2026-12-29` |
| `Status` | `DRAFT`, `SUBMITTED`, `AUTHORISED`, `PAID` or `VOIDED` |
| `Reference`, `CurrencyCode` | Your own reference, and the currency |

> ⚠️ `updateInvoice` also sends the values chosen in the `Type` and `Status` lists. Check them before you save.

### Item Fields

| Field | Description |
|---|---|
| `Code`, `Name` | Your code and the name of the item |
| `Description`, `PurchaseDescription` | Texts for sales and for purchases |
| `SalesUnitPrice`, `SalesAccountCode`, `SalesTaxType` | Price, account and tax when you sell it |
| `PurchaseUnitPrice`, `PurchaseAccountCode`, `PurchaseTaxType` | Price, account and tax when you buy it |

### Payment Fields

| Field | Description |
|---|---|
| `InvoiceID` | Invoice that is paid. Its status must be `AUTHORISED` |
| `AccountCode` | Code of the bank account, e.g. `090` |
| `Date`, `Amount` | Date and amount of the payment |
| `Reference`, `CurrencyRate` | Your own reference, and the exchange rate |

> A payment is only a record in Xero. The node does not move real money.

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
| `success` | `object` | The answer from Xero |
| `error` | `Error` | Xero refused the request, or a setting is wrong |

| Operation | Content of `success` |
|---|---|
| Lists, get, create and update | `Status`, `ProviderName`, and a list: `Accounts`, `Contacts`, `Invoices`, `Items` or `Payments`. The list has one element when you work with one element |
| `deleteItem` | `success`: `true` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The token is left out of these examples, and the outputs are shortened.

### Example: List the Bank Accounts

```json
{
  "operation": "getAccounts",
  "accountFilters": {
    "where": "Type==\"BANK\""
  }
}
```

**Output:**

```json
{
  "Status": "OK",
  "Accounts": [
    {
      "AccountID": "562555f2-8cde-4ce9-8203-0363922537a4",
      "Code": "090",
      "Name": "Business Bank Account",
      "Status": "ACTIVE",
      "Type": "BANK",
      "CurrencyCode": "USD"
    },
    {
      "AccountID": "72f1dcfe-5d7d-4239-bf9d-e12469309716",
      "Code": "091",
      "Name": "Business Savings Account",
      "Status": "ACTIVE",
      "Type": "BANK"
    }
  ]
}
```

### Example: Create a Contact

```json
{
  "operation": "createContact",
  "contactData": {
    "Name": "Fusion Docs Test",
    "FirstName": "Fusion",
    "EmailAddress": "fusion.test@example.com"
  }
}
```

**Output:**

```json
{
  "Status": "OK",
  "Contacts": [
    {
      "ContactID": "b24a3ec1-5705-46c5-8370-b318389539ae",
      "ContactStatus": "ACTIVE",
      "Name": "Fusion Docs Test",
      "FirstName": "Fusion",
      "EmailAddress": "fusion.test@example.com"
    }
  ]
}
```

### Example: Create a Draft Invoice

```json
{
  "operation": "createInvoice",
  "invoiceData": {
    "Type": "ACCREC",
    "ContactID": "b24a3ec1-5705-46c5-8370-b318389539ae",
    "Date": "2026-12-29",
    "DueDate": "2027-01-15",
    "LineItems": [
      {
        "Description": "Test line",
        "Quantity": 2,
        "UnitAmount": 12.5,
        "AccountCode": "200"
      }
    ],
    "Status": "DRAFT",
    "Reference": "Fusion docs test"
  }
}
```

**Output:**

```json
{
  "Status": "OK",
  "Invoices": [
    {
      "Type": "ACCREC",
      "InvoiceID": "f2c409de-5f0b-4946-984a-f2460f34e02c",
      "InvoiceNumber": "INV-0035",
      "Reference": "Fusion docs test",
      "Status": "DRAFT",
      "SubTotal": 25,
      "TotalTax": 2.06,
      "Total": 27.06,
      "AmountDue": 27.06,
      "CurrencyCode": "USD"
    }
  ]
}
```

### Example: Record a Payment

```json
{
  "operation": "createPayment",
  "paymentData": {
    "InvoiceID": "f2c409de-5f0b-4946-984a-f2460f34e02c",
    "AccountCode": "090",
    "Date": "2026-12-29",
    "Amount": 10,
    "Reference": "Fusion docs test"
  }
}
```

**Output:**

```json
{
  "Status": "OK",
  "Payments": [
    {
      "PaymentID": "d7b5c3e3-eed5-4730-afa3-989199a19fb0",
      "Amount": 10,
      "Status": "AUTHORISED",
      "Invoice": {
        "InvoiceNumber": "INV-0035",
        "AmountDue": 17.06,
        "AmountPaid": 10
      }
    }
  ]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Xero accounts
```

1. Open the **Xero** node. Fill in `accessToken` and `tenantId`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows the accounts of your organisation.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Xero API error (401)`

**Cause:** The token is older than 30 minutes, or it is wrong.

**Solution:** Get a new token. If the operation is `deletePayment`, see below.

#### `Type and LineItems are required for creating an invoice`

**Cause:** The invoice has no line.

**Solution:** Add at least one line in `LineItems`.

#### `updateItem` fails with `A validation exception occurred`

**Cause:** The `updateItem` operation is broken in the node. It fails even when the ID, the code and the name are correct.

**Solution:** Change the item on the Xero website.

#### `Body is unusable: Body has already been read`

**Cause:** The `deleteContact` and `deleteInvoice` operations are broken in the node. Nothing is deleted.

**Solution:** Archive the contact or delete the invoice on the Xero website.

#### `deletePayment` fails with `Xero API error (401)`

**Cause:** The `deletePayment` operation is broken in the node. It fails even with a valid token that can create payments.

**Solution:** Delete the payment on the Xero website.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [QuickBooks](/docs/quickbooks) - Another online accounting service
- [Invoice Ninja](/docs/invoice-ninja) - Invoices and clients
- [Stripe](/docs/stripe) - Online payments

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
