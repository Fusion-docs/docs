---
node_id: "aws-cognito"
title: "AWS Cognito"
description: "List, read, create and delete the users of an AWS Cognito user pool."
category: "Security & Networking"
subcategory: "Identity & Access"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - cognito
  - users
  - identity
related_nodes:
  - if-else
---

<!-- SECTION: header -->
# AWS Cognito

> **Category:** Security & Networking | **Subcategory:** Identity & Access | **Type:** Action Node

List, read, create and delete the users of an AWS Cognito user pool.

> ⚠️ **AWS is a paid service.** This page describes the settings of the node, but the node was not tested with a real AWS account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Cognito is the AWS service that manages the accounts of an app. The accounts are kept in a **user pool**. The **AWS Cognito** node works with the users of one pool.

### Use Cases

- Create an account for a new customer
- List the users of your app
- Delete an account that is no longer needed

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Access Key

1. Sign in to the [AWS Console](https://console.aws.amazon.com) and open **IAM**.
2. Create a user for Fusion, and give it only the permissions it needs:

   | Operation | Permission |
   |-----------|------------|
   | `listUsers` | `cognito-idp:ListUsers` |
   | `getUser` | `cognito-idp:AdminGetUser` |
   | `createUser` | `cognito-idp:AdminCreateUser` |
   | `deleteUser` | `cognito-idp:AdminDeleteUser` |
   | `listGroups` | `cognito-idp:ListGroups` |

3. Open the user, then **Security credentials → Create access key**.
4. Put the two values in `accessKeyId` and `secretAccessKey`.

> ⚠️ Keep the keys private. Remove them before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessKeyId` | `string` | ✅ Yes | — | Access key ID of an AWS user |
| `secretAccessKey` | `string` | ✅ Yes | — | Secret key that goes with it |
| `region` | `string` | ❌ No | `us-east-1` | AWS region of your resources, e.g. `eu-west-3` |
| `operation` | `select` | ✅ Yes | `listUsers` | What to do, see below |
| `userPoolId` | `string` | ❌ No | — | ID of the user pool, e.g. `eu-west-3_AbC123`. All operations need it |
| `username` | `string` | ❌ No | — | Name of the user |
| `email` | `string` | ❌ No | — | Email of the new user |
| `password` | `string` | ❌ No | — | Temporary password of the new user |
| `groupName` | `string` | ❌ No | — | Name of a group |

### Operations

| Operation | What it does | Fields it uses |
|-----------|--------------|----------------|
| `listUsers` | List the users | `userPoolId` |
| `getUser` | Read one user | `userPoolId`, `username` |
| `createUser` | Create a user | `userPoolId`, `username`, `email`, `password` |
| `deleteUser` | Delete a user | `userPoolId`, `username` |
| `listGroups` | List the groups | `userPoolId` |

> ⚠️ `deleteUser` deletes the account. Read the user first with `getUser` to check that it is the right one.

> ⚠️ By default, AWS sends a [welcome message](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_AdminCreateUser.html) to a new user. The user must choose a new password at the first sign-in.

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
| `success` | `any` | The answer from Cognito |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: List the Users

```json
{
  "region": "us-east-1",
  "operation": "listUsers",
  "userPoolId": "us-east-1_EXAMPLE"
}
```

### Example 2: Create a User

```json
{
  "region": "us-east-1",
  "operation": "createUser",
  "userPoolId": "us-east-1_EXAMPLE",
  "username": "sara",
  "email": "sara@example.com",
  "password": "YOUR_TEMPORARY_PASSWORD"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the users of a Cognito pool
```

1. Open the **AWS Cognito** node and fill in `accessKeyId` and `secretAccessKey`.
2. Set `region` and `userPoolId` to match your pool.
3. Save the workflow, start it and fire the **Manual Trigger**.

The **Log** node shows the users. This example only reads.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### AWS refuses the key

**Cause:** The access key is wrong, was deleted, or the user does not have the permission for this operation.

**Solution:** Check both keys, then check the permissions of the user in **IAM**.

#### The user pool is not found

**Cause:** `userPoolId` is wrong, or `region` is another region.

**Solution:** Copy the ID from the page of your pool. It starts with the region, e.g. `eu-west-3_`.

#### The password is refused

**Cause:** `password` does not follow the rules of the pool.

**Solution:** Check the password rules in the settings of your user pool.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
