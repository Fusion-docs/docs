---
node_id: "freshbooks"
title: "FreshBooks"
description: "Manage FreshBooks clients, invoices, estimates, payments, expenses, items, taxes, bills, projects, services, time entries and reports."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - freshbooks
  - accounting
  - invoicing
  - time-tracking
  - finance
related_nodes:
  - quickbooks
  - xero
  - invoice-ninja-invoices
  - harvest
---

<!-- SECTION: overview -->
# FreshBooks

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **FreshBooks** accounting from a workflow: clients, invoices, estimates, payments, expenses, items, taxes, bills and vendors, projects, services, time entries and reports. Pick a **Resource**, then one of the operations that resource supports; only the fields of that operation are shown.

### Use Cases

- **Billing:** Create an invoice from an order or a form, mark it as sent and share its link, or email it from FreshBooks.
- **Payments:** Record a payment on an invoice when your payment provider confirms it.
- **Time tracking:** Log time entries on a project from another tool, or export them for reports.
- **Bookkeeping:** Add expenses and bills, keep clients and vendors in sync with a CRM.
- **Reporting:** Pull the profit & loss, tax summary or payments collected report on a schedule.

### Resources and operations

| Resource | Operations |
|----------|------------|
| `user` | `get` |
| `client` | `getAll`, `get`, `create`, `update`, `delete` |
| `invoice` | `getAll`, `get`, `create`, `update`, `delete`, `markAsSent`, `send`, `getShareLink` |
| `estimate` | `getAll`, `get`, `create`, `update`, `delete`, `markAsSent`, `send` |
| `payment` | `getAll`, `get`, `create`, `update`, `delete` |
| `expense` | `getAll`, `get`, `create`, `update`, `delete` |
| `expenseCategory` | `getAll`, `get` |
| `item` | `getAll`, `get`, `create`, `update`, `delete` |
| `tax` | `getAll`, `get`, `create`, `update`, `delete` |
| `billVendor` | `getAll`, `get`, `create`, `update`, `delete` |
| `bill` | `getAll`, `get`, `create`, `delete` |
| `project` | `getAll`, `get`, `create`, `update`, `delete` |
| `service` | `getAll`, `get`, `create` |
| `timeEntry` | `getAll`, `get`, `create`, `update`, `delete` |
| `report` | `profitLoss`, `taxSummary`, `paymentsCollected` |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `accessToken` | `string` | Yes | FreshBooks OAuth access token, sent as `Authorization: Bearer <token>`. |

To get a token:

1. In FreshBooks, open **Settings → Developer Portal** (`my.freshbooks.com/#/developer`) and create an app.
2. Set a **Redirect URI** (any HTTPS address you control) and tick the **scopes** you need, read and write (clients, invoices, estimates, payments, expenses, taxes, bills, bill vendors, billable items, projects, time entries, reports).
3. Open `https://auth.freshbooks.com/oauth/authorize/?response_type=code&client_id=<client_id>&redirect_uri=<redirect_uri>`, click **Allow**, and copy the `code` from the address you are sent to.
4. Exchange the code with a `POST` to `https://api.freshbooks.com/auth/oauth/token` (`grant_type=authorization_code`, `client_id`, `client_secret`, `code`, `redirect_uri`). The answer holds `access_token` and `refresh_token`.

The access token **expires after 12 hours**. Get a new one with `grant_type=refresh_token`; the refresh token changes each time, so keep the new one.

### Resource and operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | What to work on (default `user`). |
| `<resource>Operation` | `enum` | Yes | The operation for that resource, e.g. `invoiceOperation`. Each resource only lists its own operations. |

### Account and business IDs

FreshBooks uses two IDs. Run **User → get** once: its output lists every business with both.

| Parameter | Type | Resources | Description |
|-----------|------|-----------|-------------|
| `accountId` | `string` | client, invoice, estimate, payment, expense, expenseCategory, item, tax, billVendor, bill, report | Account ID of the business, e.g. `ABC123`. |
| `businessId` | `string` | project, service, timeEntry | Numeric business ID, e.g. `240340`. |
| `id` | `string` | all but user, report | ID of the record, for `get`, `update`, `delete`, `markAsSent`, `send`, `getShareLink`. |

### Lists (getAll)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `returnAll` | `boolean` | `false` | Read every page instead of stopping at `limit`. |
| `limit` | `number` | `50` | Maximum number of results. |
| `visibility` | `enum` | `all` | `all` (active + archived), `active`, `archived` or `deleted`. Accounting resources only. |
| `clientSort` | `enum` | `updated_desc` | Order of the clients. |
| `searchJson` | `string` | | Extra FreshBooks search filters as JSON, sent as `search[key]=value`, e.g. `{"customerid": 123, "date_min": "2026-01-01"}`. |
| `projectActiveOnly`, `projectExcludeCompleted`, `filterClientId` | | | Project filters. |
| `filterProjectId` | `string` | | Only the services of this project. |
| `startedFrom`, `startedTo` | `string` | | Time entry date range (ISO 8601 or `YYYY-MM-DD`). |

### Create and update fields

Only the fields of the chosen resource are shown. On **update**, only the fields you fill are changed.

| Resource | Main fields |
|----------|-------------|
| client | `firstName`, `lastName`, `organization`, `email`, `phone`, `currencyCode` |
| invoice / estimate | `clientId` (required), `linesJson`, `createDate` (today), `dueOffsetDays`, `poNumber`, `note`, `currencyCode` |
| payment | `invoiceId` (required), `amount` (required), `date` (today), `paymentType` (Cash), `note` |
| expense | `categoryId` (required), `amount` (required), `date`, `vendor`, `staffId` (1), `clientId`, `projectId`, `note` |
| item | `name`, `description`, `unitCost`, `quantity`, `sku`, `currencyCode` |
| tax | `name`, `taxRate`, `taxNumber` |
| billVendor | `vendorName` (required), `email`, `phone`, `currencyCode` |
| bill | `vendorId` (required), `linesJson` (required), `issueDate` (today), `dueOffsetDays`, `currencyCode` |
| project | `title` (required), `clientId`, `description`, `dueDate`, `projectType`, `billingMethod`, `rate`, `fixedPrice`, `internal` |
| service | `name`, `billable` |
| timeEntry | `duration` in seconds (required), `startedAt` (now), `isLogged`, `note`, `clientId`, `projectId`, `serviceId` |

Every resource that writes also has `additionalJson`: any other FreshBooks field, as a JSON object merged into the request (FreshBooks field names, e.g. `{"p_city": "Rabat"}`).

**`linesJson`** takes a JSON array. The short form `[{"name": "Design", "qty": 2, "unitCost": 150}]` is turned into FreshBooks lines in the document currency; the FreshBooks form (`"unit_cost": {"amount": "150", "code": "USD"}`) also works. Bill lines use `categoryid`, `description`, `quantity` and `unitCost`.

**`unchanged` choices:** `projectType`, `billingMethod`, `paymentType`, `internal`, `billable` and `isLogged` start on `unchanged`. On update the current value is kept; on create FreshBooks (or the node) uses its default: `hourly_rate`, `business_rate`, `Cash`, billable `true`, logged `true`.

### Send, mark as sent, share link

| Operation | Fields | What it does |
|-----------|--------|--------------|
| `markAsSent` | `id` | Marks the invoice or estimate as sent **without** emailing it. |
| `send` | `id`, `emailRecipients`, `emailSubject`, `emailBody`, `includePdf` | FreshBooks emails the document. Empty recipients: the client's email. |
| `getShareLink` | `id` | Returns the client view link of an invoice. The invoice must be sent or marked as sent first. |

### Reports

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `reportStartDate` | `string` | start of the year | `YYYY-MM-DD` |
| `reportEndDate` | `string` | today | `YYYY-MM-DD` |
| `reportCurrency` | `string` | business currency | ISO currency code. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, resource, operation, data }`, plus `count` and `total` for lists and `businesses` for User → get. |
| `error` | `Error` | Missing field, bad JSON, or the FreshBooks error message (e.g. `FreshBooks API error (422): invoiceid: ...`). |

`data` is the FreshBooks record or list, as FreshBooks returns it. Deletes return `{ deleted: true, id }` (and `record` when FreshBooks sends the deleted record back).

#### User → get (shortened)

```json
{
  "success": true,
  "resource": "user",
  "operation": "get",
  "businesses": [
    {
      "businessId": 240340,
      "accountId": "ABC123",
      "businessUuid": "425ab30a-...",
      "name": "Acme Studio",
      "role": "owner"
    }
  ],
  "data": {
    "id": 14599725,
    "first_name": "Sara",
    "email": "sara@example.com"
  }
}
```

#### Invoice → create (shortened)

```json
{
  "success": true,
  "resource": "invoice",
  "operation": "create",
  "data": {
    "id": 371443,
    "invoiceid": 371443,
    "invoice_number": "0000012",
    "customerid": 454147,
    "create_date": "2026-12-28",
    "amount": {
      "amount": "300.00",
      "code": "USD"
    },
    "outstanding": {
      "amount": "300.00",
      "code": "USD"
    },
    "v3_status": "draft",
    "lines": [
      {
        "name": "Design",
        "qty": "2",
        "unit_cost": {
          "amount": "150.00",
          "code": "USD"
        }
      }
    ]
  }
}
```

#### Client → getAll (shortened)

```json
{
  "success": true,
  "resource": "client",
  "operation": "getAll",
  "count": 1,
  "total": 3,
  "data": [
    {
      "id": 454147,
      "organization": "Fusion Test 1",
      "email": "client@example.com",
      "currency_code": "USD",
      "vis_state": 0
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find your FreshBooks account
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **FreshBooks Node:** Reads your user and lists your businesses with their account and business IDs.
3. **Log Node:** Displays the result.

### Example Configurations

#### Find your account and business IDs

```json
{
  "accessToken": "{{ secrets.FRESHBOOKS_TOKEN }}",
  "resource": "user",
  "userOperation": "get"
}
```

#### Create an invoice

```json
{
  "accessToken": "{{ secrets.FRESHBOOKS_TOKEN }}",
  "resource": "invoice",
  "invoiceOperation": "create",
  "accountId": "ABC123",
  "clientId": "{{ input.clientId }}",
  "linesJson": "[{\"name\":\"Design\",\"qty\":2,\"unitCost\":150}]",
  "dueOffsetDays": 30
}
```

#### Mark an invoice as sent and get its link

```json
{
  "accessToken": "{{ secrets.FRESHBOOKS_TOKEN }}",
  "resource": "invoice",
  "invoiceOperation": "getShareLink",
  "accountId": "ABC123",
  "id": "{{ input.data.id }}"
}
```

#### Record a payment

```json
{
  "accessToken": "{{ secrets.FRESHBOOKS_TOKEN }}",
  "resource": "payment",
  "paymentOperation": "create",
  "accountId": "ABC123",
  "invoiceId": "{{ input.invoiceId }}",
  "amount": 300,
  "paymentType": "Bank Transfer"
}
```

#### Log a time entry

```json
{
  "accessToken": "{{ secrets.FRESHBOOKS_TOKEN }}",
  "resource": "timeEntry",
  "timeEntryOperation": "create",
  "businessId": "240340",
  "projectId": "13463659",
  "duration": 3600,
  "note": "Design review"
}
```

#### Unpaid invoices of a client

```json
{
  "accessToken": "{{ secrets.FRESHBOOKS_TOKEN }}",
  "resource": "invoice",
  "invoiceOperation": "getAll",
  "accountId": "ABC123",
  "visibility": "active",
  "searchJson": "{\"customerid\": 454147}",
  "returnAll": true
}
```

#### Profit & loss for the year

```json
{
  "accessToken": "{{ secrets.FRESHBOOKS_TOKEN }}",
  "resource": "report",
  "reportOperation": "profitLoss",
  "accountId": "ABC123",
  "reportStartDate": "2026-01-01",
  "reportEndDate": "2026-12-31"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the access token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The token can read and change all the accounting of the business for the scopes it was given: only tick the scopes the workflow needs.
- Tokens expire after 12 hours. Keep the client secret and the refresh token out of workflows and logs.
- `send` emails real clients, and `create` on invoices, payments and bills changes your books: test on a test business first.
- Deletes of accounting records are soft deletes (FreshBooks `vis_state` 1): they can be restored in FreshBooks. Projects, time entries and taxes are deleted for good.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `FreshBooks API error (401)`
- **Cause:** The token expired (after 12 hours), was revoked, or is not an access token.
- **Solution:** Get a new access token with the refresh token, or redo the authorization.

#### `FreshBooks API error (403)`
- **Cause:** The app does not have the scope for this resource (e.g. no `bills` scope).
- **Solution:** Add the scope in the Developer Portal and authorize again; older tokens keep their old scopes.

#### `accountId is required for this operation` / `businessId is required for this operation`
- **Cause:** Projects, services and time entries use the numeric **business ID**; everything else uses the **account ID**.
- **Solution:** Run **User → get** and copy both from `businesses`.

#### `Cannot create share link because the invoice was not marked as sent`
- **Cause:** FreshBooks only shares sent invoices.
- **Solution:** Run `markAsSent` (or `send`) on the invoice first.

#### `... is not valid JSON`
- **Cause:** `linesJson`, `searchJson` or `additionalJson` is not valid JSON.
- **Solution:** Use double quotes around keys and text, e.g. `[{"name":"Design","qty":1,"unitCost":100}]`.

#### A list stops at 100 records
- **Cause:** FreshBooks returns at most 100 records per page.
- **Solution:** Turn on `returnAll`, or raise `limit`: the node reads the pages for you.

#### Deleted records do not show in getAll
- **Cause:** `visibility` `all` means active + archived, as in FreshBooks.
- **Solution:** Set `visibility` to `deleted`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
