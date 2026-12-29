---
node_id: "cosmos-database"
title: Cosmos Database
description: Manage Azure Cosmos DB for NoSQL databases using a connection string or endpoint and key.
category: data
subcategory: databases
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- azure
- cosmos-db
- database
- nosql
related_nodes:
- cosmos-container-data
- cosmos-query
- cosmos-change-feed
---


<!-- SECTION: header -->

# Cosmos Database

> **Category:** Data | **Type:** Action Node

Manage databases in an Azure Cosmos DB for NoSQL account. Select a method to retrieve or manage databases. Use a dedicated demo account when experimenting with operations that modify resources.

<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

- Access to an authorized Cosmos DB for NoSQL account and credentials with permission for the chosen operation.
- Network connectivity from Fusion Automation to the account endpoint. Azure access and resource usage may require an active subscription and incur charges.

### Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connectionString` | string | No | — | Cosmos DB connection string containing the account endpoint and key. Use a secret reference. |
| `endpoint` | string (URL) | No | — | Account endpoint, when supplying separate credentials. |
| `key` | string | No | — | Authorized account key when using the endpoint. Store securely. |
| `databaseId` | string | No | — | Identifies the target database for operations on a specific resource. |
| `method` | enum | No | `POST` | Method selected in the form: `GET`, `POST`, or `DELETE`. |
| `createOptions` | object | No | — | Creation settings shown for POST. |
| `createOptions.throughput` | number | No | — | Requested provisioned throughput. |
| `createOptions.maxThroughput` | number | No | — | Requested maximum throughput for autoscale configurations. |
| `createOptions.autoUpgradePolicy` | object | No | — | Automatic throughput upgrade settings. |
| `createOptions.autoUpgradePolicy.throughputPolicy` | object | No | — | Policy for changing provisioned throughput. |
| `createOptions.autoUpgradePolicy.throughputPolicy.incrementPercent` | number | No | — | Requested percentage increment. |
| `createOptions.autoUpgradePolicy.throughputPolicy.throughputIncreaseIntervalInMinutes` | number | No | — | Requested interval between increases, in minutes. |
| `requestOptions` | object | No | — | Optional request settings. |
| `timeoutMs` | number | No | 20000 | Request timeout in milliseconds. |

Provide a valid authentication configuration even though the credential fields are individually optional in the form.

### Methods

| Method | Intended use |
| --- | --- |
| `GET` | Retrieve database information; the example proposes listing databases without a database ID. |
| `POST` | Create a database with the applicable options. |
| `DELETE` | Delete a specified database. This is destructive; use only an authorized disposable resource. |

The description also mentions updates, but no separate PUT or PATCH method was available in the supplied configuration form. Exact runtime behavior was not verified.

### Outputs

The Success port is expected to return operation-specific database information. The Error port reports failures. The exact response schema was not confirmed because an authorized account was unavailable.

<!-- /SECTION: configuration -->

---

<!-- SECTION: workflow-example -->

## Example Workflow

### List databases in a Cosmos DB account

```fusion-workflow
src: example.workflow.json
title: List Cosmos DB databases
```

1. Connect Manual Trigger to Cosmos Database.
2. Configure an authorized Cosmos DB for NoSQL account using its connection string or endpoint and key. Keep credentials in the secret manager.
3. Select `GET`, leave Database ID empty to request the database list, and set Timeout (ms) to `30000`. Leave creation and request options empty.
4. Connect Success to Log to inspect the result. Start the workflow only after authorized account access is available.

Expected behavior: return the available databases in the account without modifying resources. The example was prepared but could not be executed because authorized Cosmos DB account access was unavailable. The graph and GET-without-ID behavior have not been validated live.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->

## Related

- [Cosmos Container Data](/docs/cosmos-container-data) – Perform item operations in a container.
- [Cosmos Query](/docs/cosmos-query) – Execute queries against Cosmos DB.
- [Cosmos Change Feed](/docs/cosmos-change-feed) – React to document changes.

<!-- /SECTION: related -->
