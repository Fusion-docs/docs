---
node_id: "velo-payments"
title: "Velo Payments"
description: "Pay people and companies and follow the payments with Velo Payments."
category: "Business & Commerce"
subcategory: "Payments"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - velo
  - payments
  - payouts
  - payees
  - finance
related_nodes:
  - if-else
  - split-out
  - schedule-trigger
---

<!-- SECTION: header -->
# Velo Payments

> **Category:** Business & Commerce | **Subcategory:** Payments | **Type:** Action Node

Send payments to people and companies, and follow them.

> ⚠️ **Velo Payments has no public sign-up.** The Velo team gives the access, for the sandbox too. This page describes the settings of the node, but the node was not tested with a real account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Velo Payments is a service that companies use to pay many people. The **Velo Payments** node manages the people you pay and the payments you send.

| Word | Meaning |
|------|---------|
| Payor | The company that pays |
| Payee | The person or company that is paid |
| Payout | A group of payments sent together |
| Payment | The money sent to one payee |

### Use Cases

- List the people you pay
- Create a payout every month
- Check that a payment was sent

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Access

1. Contact [Velo Payments](https://www.velopayments.com) and ask for sandbox access.
2. Put your key in `apiKey` and your secret in `apiSecret`.
3. Run the node once with `authenticate` to get an access token.
4. Put this token in `accessToken` for the other operations.

> ⚠️ Keep the key, the secret and the token private. Do not leave them in a workflow you share.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `authenticate` | What to do, see below |
| `environment` | `select` | ❌ No | `sandbox` | `sandbox` for tests or `production` for real payments |
| `apiKey` | `string` | For `authenticate` | — | Velo Payments API key |
| `apiSecret` | `string` | For `authenticate` | — | Velo Payments API secret |
| `accessToken` | `string` | For the other operations | — | Token given by `authenticate` |
| `payeeId` | `string` | See below | — | ID of the payee |
| `payorId` | `string` | See below | — | ID of the payor |
| `payoutId` | `string` | See below | — | ID of the payout |
| `paymentId` | `string` | See below | — | ID of the payment |
| `requestBody` | `string` | See below | — | Data to send, in JSON |
| `updatedSince` | `string` | See below | — | Start date, in ISO 8601 format, e.g. `2026-12-01T00:00:00Z` |
| `page` | `number` | ❌ No | `1` | Page number, for lists |
| `pageSize` | `number` | ❌ No | `25` | Results per page, from 1 to 1000 |

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `authenticate` | Gets an access token | `apiKey`, `apiSecret` |
| `listPayees` | Lists the payees | — |
| `getPayee` | Reads a payee | `payeeId` |
| `createPayee` | Adds a payee | `requestBody` |
| `listPayors` | Lists the payors | — |
| `getPayor` | Reads a payor | `payorId` |
| `listPayouts` | Lists the payouts | — |
| `getPayout` | Reads a payout | `payoutId` |
| `createPayout` | Creates a payout | `requestBody` |
| `listPayments` | Lists the payments | — |
| `getPayment` | Reads a payment | `paymentId` |
| `getSourceAccountBalance` | Reads the money available | `payorId` |
| `listFundingAuditDeltas` | Lists the changes in the funding | `payorId`, `updatedSince` |

> ⚠️ With `production`, `createPayout` works with real money. Test in `sandbox` first.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from the service |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List the Payees

```json
{
  "operation": "listPayees",
  "environment": "sandbox",
  "page": 1,
  "pageSize": 25
}
```

### Example: Read a Payment

```json
{
  "operation": "getPayment",
  "environment": "sandbox",
  "paymentId": "YOUR_PAYMENT_ID"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Velo payees
```

1. Get an access token with the `authenticate` operation.
2. Open the **Velo Payments** node, put the token in `accessToken`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Velo refuses the request

**Cause:** The access token is missing, wrong or too old, or it belongs to the other environment.

**Solution:** Run `authenticate` again with the same `environment`, and copy the new token.

#### The payee or payout is not created

**Cause:** `requestBody` is not valid JSON, or a field that Velo needs is missing.

**Solution:** Check the JSON, and use the fields from the API documentation of Velo.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Choose what to do with the result
- [Split Out](/docs/split-out) - Handle the results one by one
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
