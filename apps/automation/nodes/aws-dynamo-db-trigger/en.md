---
node_id: "aws-dynamo-db-trigger"
title: "AWS DynamoDB - New Item Trigger"
description: "Start a workflow when a new item is added to an AWS DynamoDB table."
category: "Triggers & Ingress"
subcategory: "Webhooks & API Ingress"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - dynamodb
  - database
  - trigger
  - polling
related_nodes:
  - aws-dynamo-db
  - if-else
---

<!-- SECTION: header -->
# AWS DynamoDB - New Item Trigger

> **Category:** Triggers & Ingress | **Subcategory:** Webhooks & API Ingress | **Type:** Trigger Node

Start a workflow when a new item is added to an AWS DynamoDB table.

> ⚠️ **AWS is a paid service.** This page describes the settings of the node, but the node was not tested with a real AWS account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS DynamoDB - New Item Trigger** node reads a table again and again. When it finds an item it has not seen before, it starts the workflow.

### Use Cases

- Send an email for each new order
- Copy new items to another tool

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Access Key

1. Sign in to the [AWS Console](https://console.aws.amazon.com) and open **IAM**.
2. Create a user for Fusion, and give it only the permissions it needs:

   | Used for | Permission |
   |----------|------------|
   | Reading the table | `dynamodb:Scan` |

3. Open the user, then **Security credentials → Create access key**.
4. Put the two values in `accessKeyId` and `secretAccessKey`.

> ⚠️ Keep the keys private. Remove them before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `region` | `string` | ✅ Yes | `eu-north-1` | AWS region of the table, e.g. `eu-west-3` |
| `accessKeyId` | `string` | ❌ No | — | Access key ID of an AWS user |
| `secretAccessKey` | `string` | ❌ No | — | Secret key that goes with it |
| `tableName` | `string` | ✅ Yes | — | Table to watch |
| `keyAttributes` | `array` | ❌ No | — | Fields that identify an item, e.g. `id`. The node uses them to know which items are new |
| `filterExpression` | `string` | ❌ No | — | Only return items that match, e.g. `city = :c` |
| `expressionAttributeValues` | `object` | ❌ No | — | Values used in the filter, e.g. `{":c": "Paris"}` |
| `intervalMs` | `number` | ✅ Yes | `15000` | Time between two checks, in milliseconds |
| `emitOnStart` | `boolean` | ✅ Yes | `false` | Also return the items that already exist when the workflow starts |
| `pageSize` | `number` | ✅ Yes | `100` | Items read in each request |

> ⚠️ Always fill in the two keys. When they are empty, the node uses the AWS login of the server, if there is one.

> ⚠️ AWS charges for reads. On a big table, use a longer `intervalMs`, for example `300000` for 5 minutes.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node starts the workflow, so it has no input.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | The new items |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Watch a Table

```json
{
  "region": "eu-north-1",
  "tableName": "orders",
  "keyAttributes": [
    "id"
  ],
  "intervalMs": 15000,
  "emitOnStart": false,
  "pageSize": 100
}
```

### Example 2: Only Some Items

```json
{
  "region": "eu-north-1",
  "tableName": "orders",
  "keyAttributes": [
    "id"
  ],
  "filterExpression": "city = :c",
  "expressionAttributeValues": {
    ":c": "Paris"
  },
  "intervalMs": 60000,
  "emitOnStart": false,
  "pageSize": 100
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Start when a DynamoDB item is added
```

1. Open the trigger and fill in `accessKeyId` and `secretAccessKey`.
2. Set `region`, `tableName` and `keyAttributes` to match your table.
3. Save and start the workflow.
4. Add an item to the table.

The **Log** node should show the new item after the next check.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### AWS refuses the key

**Cause:** The access key is wrong, was deleted, or the user does not have the permission for this operation.

**Solution:** Check both keys, then check the permissions of the user in **IAM**.

#### Nothing happens when the workflow starts

**Cause:** The items were already in the table, and `emitOnStart` is off.

**Solution:** Add a new item, or turn on `emitOnStart`.

#### An attribute name is a reserved keyword

**Cause:** `filterExpression` uses a word that AWS keeps for itself, such as `status` or `name`. The node has no field for a replacement name.

**Solution:** Use another field, or filter later with an [If-Else](/docs/if-else) node.

#### The result is empty, or the resource is not found

**Cause:** `region` is not the region where you created the resource.

**Solution:** Copy the region shown at the top of the AWS Console.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS DynamoDB](/docs/aws-dynamo-db) - Read and change items
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
