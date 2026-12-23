---
node_id: "cosmos-change-feed"
title: "Cosmos Change Feed"
description: "Start a workflow when documents are added or updated in an Azure Cosmos DB container."
category: "Databases & Memory"
subcategory: "NoSQL Databases"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - azure
  - cosmos-db
  - trigger
  - change-feed
  - nosql
related_nodes:
  - cosmos-query
  - cosmos-container-data
  - function
---

<!-- SECTION: header -->
# Cosmos Change Feed

> **Category:** Databases & Memory | **Subcategory:** NoSQL Databases | **Type:** Trigger Node

Start a workflow when documents are added or updated in an Azure Cosmos DB container.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This trigger checks the change feed of a container at a regular interval, and sends the changed documents to the workflow in batches.

By default, the Cosmos DB change feed contains new and updated documents. Deleted documents are not reported.

### Use Cases

- Send a notification when an order is created
- Copy changes to another database
- Update a search index

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `connectionString` | `string` | Yes | — | Connection string of the Cosmos DB account |
| `databaseId` | `string` | Yes | — | Name of the database |
| `containerId` | `string` | Yes | — | Name of the container |
| `startFrom` | `enum` | Yes | `now` | `now`: only new changes. `beginning`: all documents first |
| `maxItemsPerBatch` | `number` | Yes | `10` | Changes read per call, from `1` to `100` |
| `pollIntervalMs` | `number` | Yes | `2000` | Time between two checks, in milliseconds |

> With `beginning`, every existing document goes through the workflow. On a large container, this can start many actions and use a lot of request units.

### Connection String

In the Azure portal, open the Cosmos DB account and go to **Keys**. Copy a connection string and store it as a secret. Never commit it in a workflow file.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

This is a trigger node, so it has no input.

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | A batch of changed documents |
| `error` | `Error` | The change feed could not be read |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### React to New Changes

```json
{
  "connectionString": "{{secrets.cosmosConnection}}",
  "databaseId": "shop",
  "containerId": "orders",
  "startFrom": "now",
  "maxItemsPerBatch": 10,
  "pollIntervalMs": 5000
}
```

### Process Existing Documents First

```json
{
  "connectionString": "{{secrets.cosmosConnection}}",
  "databaseId": "shop",
  "containerId": "orders",
  "startFrom": "beginning",
  "maxItemsPerBatch": 50,
  "pollIntervalMs": 2000
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: React to changes in a Cosmos DB container
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The workflow does not start

With `now`, only changes made after the start are read. Add or update a document to test it.

#### Deleted documents are missing

The default change feed does not report them. A common solution is to add a field such as `deleted: true` to the document before removing it.

#### Authentication fails

Copy the connection string again from **Keys**, and check the database and container names.

#### Too many requests

Increase `pollIntervalMs` or reduce `maxItemsPerBatch`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Cosmos Query](/docs/cosmos-query) - Read documents with a query
- [Cosmos Container Data](/docs/cosmos-container-data) - Work with the documents of a container
- [Change feed documentation](https://learn.microsoft.com/azure/cosmos-db/change-feed) - Official reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
