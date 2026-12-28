---
node_id: "aws-dynamo-db"
title: "AWS DynamoDB"
description: "Read, save, change and delete items in an AWS DynamoDB table."
category: "Databases & Memory"
subcategory: "NoSQL Databases"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - dynamodb
  - database
  - nosql
related_nodes:
  - aws-dynamo-db-trigger
  - if-else
---

<!-- SECTION: header -->
# AWS DynamoDB

> **Category:** Databases & Memory | **Subcategory:** NoSQL Databases | **Type:** Action Node

Read, save, change and delete items in an AWS DynamoDB table.

> ⚠️ **AWS is a paid service.** This page describes the settings of the node, but the node was not tested with a real AWS account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

DynamoDB is a database from AWS. It keeps **items** in **tables**, and each item has a **key** to find it. The **AWS DynamoDB** node works with one table at a time.

### Use Cases

- Save the data of a form
- Find a customer by ID
- Change the status of an order

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Access Key

1. Sign in to the [AWS Console](https://console.aws.amazon.com) and open **IAM**.
2. Create a user for Fusion, and give it only the permissions it needs:

   | Operation | Permission |
   |-----------|------------|
   | `create` | `dynamodb:CreateTable` |
   | `put` | `dynamodb:PutItem` |
   | `get` | `dynamodb:GetItem` |
   | `update` | `dynamodb:UpdateItem` |
   | `delete` | `dynamodb:DeleteItem` |
   | `query` | `dynamodb:Query` |
   | `scan` | `dynamodb:Scan` |

3. Open the user, then **Security credentials → Create access key**.
4. Put the two values in `accessKeyId` and `secretAccessKey`.

> ⚠️ Keep the keys private. Remove them before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `region` | `string` | ✅ Yes | `eu-north-1` | AWS region of the table, e.g. `eu-west-3` |
| `accessKeyId` | `string` | ❌ No | — | Access key ID of an AWS user |
| `secretAccessKey` | `string` | ❌ No | — | Secret key that goes with it |
| `tableName` | `string` | ✅ Yes | — | Name of the table |
| `operation` | `select` | ✅ Yes | `get` | What to do, see below |

> ⚠️ Always fill in the two keys. When they are empty, the node uses the AWS login of the server, if there is one.

### Operations

| Operation | What it does | Fields it uses |
|-----------|--------------|----------------|
| `get` | Read one item | `key` |
| `put` | Save an item. It replaces an item with the same key | `item`, `conditionExpression` |
| `update` | Change part of an item | `key`, `updateExpression`, `expressionAttributeValues`, `conditionExpression` |
| `delete` | Delete one item | `key`, `conditionExpression` |
| `scan` | Read the whole table | `filterExpression`, `expressionAttributeValues`, `limit`, `exclusiveStartKey` |
| `query` | Find items by key | `filterExpression`, `expressionAttributeValues`, `limit`, `exclusiveStartKey` |
| `create` | Create a table | `attributeDefinitions`, `keySchema`, `billingMode`, `readCapacity`, `writeCapacity`, `tags` |

### Fields for Items

| Parameter | Type | Description |
|-----------|------|-------------|
| `key` | `object` | Key of the item, e.g. `{"id": "42"}` |
| `item` | `object` | Item to save, e.g. `{"id": "42", "firstName": "Sara"}` |
| `updateExpression` | `string` | What to change, e.g. `SET city = :c` |
| `expressionAttributeValues` | `object` | Values used in the expressions, e.g. `{":c": "Paris"}` |
| `conditionExpression` | `string` | Only write if this is true, e.g. `attribute_not_exists(id)` |
| `filterExpression` | `string` | Only return items that match, e.g. `age > :min` |
| `limit` | `number` | Maximum number of items to read |
| `exclusiveStartKey` | `object` | `LastEvaluatedKey` of the last result, to get the next page |

### Fields for a New Table

| Parameter | Type | Description |
|-----------|------|-------------|
| `attributeDefinitions` | `array` | Type of each key field: `S` text, `N` number, `B` binary |
| `keySchema` | `array` | Key of the table: `HASH` for the main key, `RANGE` for the sort key |
| `billingMode` | `select` | `PAY_PER_REQUEST`: pay for each call. `PROVISIONED`: fixed capacity |
| `readCapacity` | `number` | Reads per second, for `PROVISIONED` |
| `writeCapacity` | `number` | Writes per second, for `PROVISIONED` |
| `tags` | `array` | Tags, e.g. `[{"Key": "env", "Value": "test"}]` |

### Limits of the Node

- **Reserved words:** words like `status` and `name` cannot be used directly in an expression. AWS asks for a [replacement name](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ExpressionAttributeNames.html) such as `#s`, but the node has no field to define it. Use other field names in your table.
- **`query`:** AWS needs a [key condition](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html), but the node has no field for it. This operation may fail. Use `get` or `scan`.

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
| `success` | `any` | The answer from DynamoDB |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Read One Item

```json
{
  "region": "eu-north-1",
  "tableName": "customers",
  "operation": "get",
  "key": {
    "id": "42"
  }
}
```

### Example 2: Save an Item

```json
{
  "region": "eu-north-1",
  "tableName": "customers",
  "operation": "put",
  "item": {
    "id": "42",
    "firstName": "Sara",
    "city": "Lyon"
  }
}
```

### Example 3: Change One Field

```json
{
  "region": "eu-north-1",
  "tableName": "customers",
  "operation": "update",
  "key": {
    "id": "42"
  },
  "updateExpression": "SET city = :c",
  "expressionAttributeValues": {
    ":c": "Paris"
  }
}
```

### Example 4: Create a Table

```json
{
  "region": "eu-north-1",
  "tableName": "customers",
  "operation": "create",
  "attributeDefinitions": [
    {
      "AttributeName": "id",
      "AttributeType": "S"
    }
  ],
  "keySchema": [
    {
      "AttributeName": "id",
      "KeyType": "HASH"
    }
  ],
  "billingMode": "PAY_PER_REQUEST"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read an item from DynamoDB
```

1. Open the **AWS DynamoDB** node and fill in `accessKeyId` and `secretAccessKey`.
2. Set `region`, `tableName` and `key` to match your table.
3. Save the workflow, start it and fire the **Manual Trigger**.

The **Log** node shows the item.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### AWS refuses the key

**Cause:** The access key is wrong, was deleted, or the user does not have the permission for this operation.

**Solution:** Check both keys, then check the permissions of the user in **IAM**.

#### The table is not found

**Cause:** `tableName` is wrong, or the table is in another region.

**Solution:** Check the name and the region in the AWS Console.

#### The key does not match the schema

**Cause:** `key` does not have the same fields or types as the key of the table.

**Solution:** Open the table in the AWS Console and copy the name of its key. A number key needs a number, not text.

#### An attribute name is a reserved keyword

**Cause:** The expression uses a word that AWS keeps for itself, such as `status`.

**Solution:** See [Limits of the Node](#limits-of-the-node).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS DynamoDB - New Item Trigger](/docs/aws-dynamo-db-trigger) - Start a workflow when an item is added
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
