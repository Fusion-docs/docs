---
node_id: "cosmos-upsert"
title: Cosmos Upsert
description: Create missing documents and patch provided fields on existing documents in an Azure Cosmos DB for NoSQL container.
category: data
subcategory: databases
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- azure
- cosmos-db
- upsert
- nosql
related_nodes:
- cosmos-container-data
- cosmos-query
- cosmos-change-feed
---


<!-- SECTION: header -->

# Cosmos Upsert

> **Category:** Data | **Type:** Action Node

Create documents that do not exist and patch the supplied fields when documents already exist, according to the node description. This is useful for synchronizing records or applying incremental changes to a Cosmos DB for NoSQL container.

<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

- Authorized Azure Cosmos DB for NoSQL account, database, and container.
- Connection string with the necessary item write permissions, stored securely.
- A known partition key definition and a dedicated test container for the example. Resource usage may incur charges.

### Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connectionString` | string | Yes | — | Authorized Cosmos DB connection string. Use a secret reference. |
| `databaseId` | string | Yes | — | Target database identifier. |
| `containerId` | string | Yes | — | Target container identifier. |
| `documents` | array | — | — | Documents to create or patch. Add an item for each document. |
| `documents[].id` | string | No | — | Document ID. The node description also indicates that `body.id` can be used. |
| `documents[].partitionKey` | value | No (UI) | — | Partition key value for the item. It must match the container's partition key definition and document data. |
| `documents[].body` | object | Yes | — | Document fields to create or update. Use Add entry in the body editor. |
| `useStoredProcedure` | boolean | No | false | Enable stored procedure mode when an appropriate stored procedure is available. |
| `storedProcedureId` | string | No | — | Identifier of the stored procedure, when using stored procedure mode. |
| `storedProcedurePartitionKey` | string | No | — | Partition key value for executing the stored procedure. |

### Outputs

Success is expected to return the operation result for the submitted documents. Error reports execution failures. Exact response fields were not verified.

<!-- /SECTION: configuration -->

---

<!-- SECTION: workflow-example -->

## Example Workflow

### Upsert a synthetic item in a test container

```fusion-workflow
src: example.workflow.json
title: Upsert a demo Cosmos DB document
```

1. Connect Manual Trigger to Cosmos Upsert.
2. Configure the authorized connection string, Database ID and Container ID for a disposable demo container configured with the partition key path `/category`.
3. Under Documents, click Add item. Set ID to `fusion-demo-item-001`, Partition Key to `demo`, and use the following Body fields:

```json
{
  "id": "fusion-demo-item-001",
  "category": "demo",
  "status": "created"
}
```

4. Leave Use Stored Procedure disabled and the stored procedure fields empty. Connect Success to Log.
5. Run only against the authorized demo container. To illustrate the patch behavior, change the status to `updated` and rerun using the same ID and partition key.

Expected behavior: the first execution creates the demo item; the next execution updates its supplied fields without replacing unrelated fields, according to the node description. The example was not executed because authorized Azure Cosmos DB account access was unavailable. The actual output and patch behavior remain unverified.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->

## Related

- [Cosmos Container Data](/docs/cosmos-container-data) – Read, insert and query container items.
- [Cosmos Query](/docs/cosmos-query) – Execute Cosmos SQL queries.
- [Cosmos Change Feed](/docs/cosmos-change-feed) – React to item changes.

<!-- /SECTION: related -->
