---
node_id: "cosmos-delete"
title: Cosmos Delete
description: Delete documents from an Azure Cosmos DB for NoSQL container by item ID and partition key.
category: data
subcategory: databases
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- azure
- cosmos-db
- delete
- nosql
related_nodes:
- cosmos-upsert
- cosmos-container-data
- cosmos-query
---


<!-- SECTION: header -->

# Cosmos Delete

> **Category:** Data | **Type:** Action Node

Delete specified items from a Cosmos DB for NoSQL container using item deletes or stored procedures for batches. Deletion is destructive: identify each target precisely and use an authorized disposable test container when trying the example.

<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

- Authorized Azure Cosmos DB for NoSQL account, database and container.
- Connection string with permission to delete the intended items. Store it securely.
- Known document IDs and matching partition key values. Resource usage may incur charges.

### Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connectionString` | string | Yes | — | Cosmos DB connection string. Use a secret reference. |
| `databaseId` | string | Yes | — | Target database identifier. |
| `containerId` | string | Yes | — | Target container identifier. |
| `targets` | array | — | — | Items explicitly selected for deletion. Add an item for each target. |
| `targets[].id` | string | Yes | — | Exact ID of an existing document to delete. |
| `targets[].partitionKey` | value | Yes | — | Matching partition key value for that document. |
| `useStoredProcedure` | boolean | No | false | Enables stored procedure mode when configured. |
| `storedProcedureId` | string | No | — | Identifier of the stored procedure when using stored procedure mode. |
| `storedProcedurePartitionKey` | string | No | — | Partition key value for executing the stored procedure. |

### Outputs

Success is expected to report the result of the requested item deletion. Error reports execution failures. The actual response schema was not verified.

<!-- /SECTION: configuration -->

---

<!-- SECTION: workflow-example -->

## Example Workflow

### Delete a synthetic test item

```fusion-workflow
src: example.workflow.json
title: Delete a single Cosmos DB demo item
```

1. Connect Manual Trigger to Cosmos Delete.
2. Use the dedicated demo container from the [Cosmos Upsert](/docs/cosmos-upsert) example, with partition key path `/category`. Confirm that the synthetic item exists and that deletion is authorized. Do not use production data.
3. Configure the connection string, Database ID and Container ID for that demo environment.
4. Under Targets, add exactly one item: set ID to `fusion-demo-item-001` and Partition Key to `demo`. Ensure these values match the item to delete.
5. Leave Use Stored Procedure disabled and stored procedure settings empty. Connect Success to Log to inspect the result.
6. Only after verifying the intended target, run the workflow once and confirm the synthetic item is no longer present in the test container.

Expected behavior: delete the identified synthetic document and return the operation result. No deletion was executed because authorized Azure Cosmos DB account access was unavailable. The example graph, actual response and deletion behavior remain unverified.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->

## Related

- [Cosmos Upsert](/docs/cosmos-upsert) – Create or update known documents.
- [Cosmos Container Data](/docs/cosmos-container-data) – Read, insert and query container items.
- [Cosmos Query](/docs/cosmos-query) – Execute Cosmos SQL queries.

<!-- /SECTION: related -->
