---
node_id: "yodlee"
title: "Yodlee"
description: "Read bank accounts, transactions and investments with the Yodlee API."
category: "Business & Commerce"
subcategory: "Finance & Accounting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - yodlee
  - banking
  - accounts
  - transactions
  - finance
related_nodes:
  - http-request
  - quickbooks
---

<!-- SECTION: header -->
# Yodlee

> **Category:** Business & Commerce | **Subcategory:** Finance & Accounting | **Type:** Action Node

Read bank accounts, transactions and investments with the Yodlee API.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Yodlee is a service that collects the bank data of a user in one place. The **Yodlee** node is made to read this data.

> ❌ **This node does not work at the moment.** In our tests, `getProviders`, `getAccounts`, `getUser` and `getTransactions` all failed with `fetch failed`: the node could not connect to Yodlee. The node has no setting to change the address. The other operations were not tested.

### Use Cases

- List the accounts of a user
- Read the transactions of a month
- Find a bank in the list of Yodlee

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiKey` | `string` | For all operations | — | Client ID of your Yodlee account |

> ⚠️ Keep this value private. Remove it before you export or share the workflow.

The Yodlee API normally asks for a token, made with a Client ID **and** a secret. The node only has the `apiKey` field.

### How to Get the Client ID

1. Create an account on the [Yodlee developer portal](https://developer.yodlee.com/user/register).
2. Open the dashboard and copy the **Client ID** of the sandbox. The sandbox is free and has test users.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `getAccounts` | What to do. See the list below |

| Operation | What it does |
|---|---|
| `getAccounts` | List the accounts |
| `getAccount` | Read one account. Needs `accountId` |
| `createManualAccount` | Add an account by hand. Needs `requestBody` |
| `getTransactions` | List the transactions |
| `getHoldings` | List the investments |
| `getProviders` | List the banks that Yodlee knows |
| `getProvider` | Read one bank. Needs `providerId` |
| `getUser` | Read the user |
| `getStatements` | List the statements |
| `getDocuments` | List the documents |

### Fields

The node shows only the fields of the operation you choose.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `accountId` | `string` | For `getAccount` | — | ID of the account |
| `providerId` | `string` | For `getProvider` | — | ID of the bank |
| `requestBody` | `string` | For `createManualAccount` | — | The account to add, as JSON text |
| `container` | `string` | ❌ No | — | Type of account, e.g. `bank`, `creditCard` or `investment` |
| `status` | `string` | ❌ No | — | Status of the account, e.g. `ACTIVE` |
| `include` | `string` | ❌ No | — | More data to add, e.g. `profile` or `holder` |
| `fromDate` | `string` | ❌ No | — | First day, e.g. `2026-12-01` |
| `toDate` | `string` | ❌ No | — | Last day, e.g. `2026-12-31` |
| `limit` | `number` | ❌ No | — | Number of results |
| `offset` | `number` | ❌ No | — | Number of results to skip |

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
| `success` | `object` | The answer from Yodlee. We never received one in our tests |
| `error` | `Error` | The message `fetch failed`, with the name of the operation |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The Client ID is left out.

### Example: List Banks

```json
{
  "operation": "getProviders",
  "limit": 5
}
```

**Output** (`error`, real result):

```json
{
  "name": "Error",
  "message": "Yodlee getProviders failed: fetch failed"
}
```

### Example: Transactions of a Month

This example shows the settings only.

```json
{
  "operation": "getTransactions",
  "fromDate": "2026-12-01",
  "toDate": "2026-12-31",
  "limit": 20
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List banks with Yodlee
```

1. Open the **Yodlee** node and paste your Client ID in `apiKey`.
2. Save, start the workflow and fire the **Manual Trigger**.

At the moment, the node sends an error to its `error` output, so the **Log** node stays empty.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Yodlee getProviders failed: fetch failed`

**Cause:** The node cannot connect to Yodlee. The four operations we tested gave this error, and the sandbox of Yodlee was online at the same time.

**Solution:** There is no setting to fix it. Use the **HTTP Request** node to call the Yodlee API until the node is repaired.

#### Yodlee says `Invalid token in authorization header`

**Cause:** You call the API with **HTTP Request**, and the token is missing or too old.

**Solution:** Ask Yodlee for a new token with your Client ID and your secret.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Call the Yodlee API directly
- [QuickBooks](/docs/quickbooks) - Customers and invoices in QuickBooks

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
