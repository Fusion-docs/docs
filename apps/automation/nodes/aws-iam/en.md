---
node_id: "aws-iam"
title: "AWS IAM"
description: "Manage the users, groups, policies and access keys of an AWS account."
category: "Security & Networking"
subcategory: "Identity & Access"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - aws
  - iam
  - users
  - permissions
  - security
related_nodes:
  - aws-lambda
  - aws-s3-bucket
  - if-else
  - function
---

<!-- SECTION: header -->
# AWS IAM

> **Category:** Security & Networking | **Subcategory:** Identity & Access | **Type:** Action Node

Manage who can use your AWS account with [AWS IAM](https://aws.amazon.com/iam/), the access control of AWS.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

In IAM, a person or a program is a user. A user receives permissions from policies, directly or from a group. An access key lets a program sign in as this user.

### Key Features

- **Users:** Create, list and delete
- **Groups:** Add and remove users
- **Policies:** Give and take back permissions
- **Access keys:** Create and delete

### Use Cases

- Create an AWS user when someone joins the team
- Remove the access of a person who leaves
- List the users for a security check

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **AWS IAM** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **AWS IAM** node and type your access key. Keep the operation `listUsers`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the users.

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listUsers` | List the users | None |
| `createUser` | Create a user, without any permission | **User Name** |
| `deleteUser` | Delete a user | **User Name** |
| `listGroups` | List the groups | None |
| `addUserToGroup` | Add a user to a group that exists | **User Name**, **Group Name** |
| `removeUserFromGroup` | Remove a user from a group | **User Name**, **Group Name** |
| `listPolicies` | List the policies made in your account. The ones made by AWS are not listed | None |
| `attachUserPolicy` | Give a policy to a user | **User Name**, **Policy ARN** |
| `detachUserPolicy` | Take back a policy | **User Name**, **Policy ARN** |
| `createAccessKey` | Create an access key for a user | **User Name** |
| `deleteAccessKey` | Delete an access key | **User Name**, **Access Key ID To Delete** |

### Get Your Access Key

1. Sign in to the [AWS console](https://console.aws.amazon.com) and open **IAM**.
2. Open **Users**, create a user, and give it the permissions below.
3. Open the user, then **Security credentials**, and click **Create access key**.
4. Copy the **Access key ID** and the **Secret access key**. AWS shows the secret only once.

Do not use the key of the root account.

### Permissions

Give only the permissions of the operations that you use. Each one has the name of its operation: `iam:ListUsers` for `listUsers`, `iam:CreateUser` for `createUser`, and so on. For a test, the AWS policy `IAMReadOnlyAccess` is enough for the three lists.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `listUsers` | What to do: see the table above |
| Access Key ID | `accessKeyId` | `string` | ✅ Yes | — | The ID of your access key |
| Secret Access Key | `secretAccessKey` | `string` | ✅ Yes | — | The secret of the access key |
| Region | `region` | `string` | ❌ No | `us-east-1` | Keep the default. IAM is the same in every region |
| User Name | `userName` | `string` | See the table above | — | The name of the user, without spaces, such as `sara` |
| Group Name | `groupName` | `string` | For the two group operations | — | The name of a group that exists |
| Policy ARN | `policyArn` | `string` | For the two policy operations | — | The full name of the policy: see below |
| Access Key ID To Delete | `accessKeyIdToDelete` | `string` | For `deleteAccessKey` | — | The ID of the key to delete. It is not the key that signs in |

### Policy ARN

An ARN is the full name of something in AWS. To find the one of a policy, open **IAM**, then **Policies**, and open the policy. For your own policies, `listPolicies` returns it in `Arn`.

| Policy | ARN |
|--------|-----|
| Made by AWS | `arn:aws:iam::aws:policy/ReadOnlyAccess` |
| Made by you | `arn:aws:iam::123456789012:policy/ReadReports` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of AWS |
| `error` | `Error` | AWS refused the operation |

### Output Structure

**`createUser`:**

```json
{
  "raw": "<CreateUserResponse>…</CreateUserResponse>",
  "parsed": {
    "Path": "/",
    "UserName": "sara",
    "UserId": "AIDAEXAMPLE",
    "Arn": "arn:aws:iam::123456789012:user/sara",
    "CreateDate": "2026-12-23T10:15:00Z",
    "RequestId": "nDkGxnYg…"
  }
}
```

**`listUsers`, `listGroups` and `listPolicies`:** the list is in `items`.

```json
{
  "raw": "<ListUsersResponse>…</ListUsersResponse>",
  "parsed": { "IsTruncated": "false" },
  "items": [
    { "UserName": "sara", "Arn": "arn:aws:iam::123456789012:user/sara", "CreateDate": "2026-12-23T10:15:00Z" },
    { "UserName": "omar", "Arn": "arn:aws:iam::123456789012:user/omar", "CreateDate": "2026-12-20T09:00:00Z" }
  ]
}
```

| Field | Description |
|-------|-------------|
| `items` | For the lists: one object for each user, group or policy |
| `parsed` | The values of the answer. After `createAccessKey`, it has `AccessKeyId` and `SecretAccessKey` |
| `parsed.IsTruncated` | For the lists: `"true"` when there are more than the 100 results returned |
| `raw` | The original answer of AWS, in XML |

The operations that delete, add or remove return only `RequestId` in `parsed`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a User and Give Access

1. Add an **AWS IAM** node with `createUser` and `sara` in **User Name**.
2. Add a second **AWS IAM** node with `attachUserPolicy`.
3. Click **Expression** next to **User Name**, open the first node, then `success`, then `parsed`, and choose `UserName`.
4. Type `arn:aws:iam::aws:policy/ReadOnlyAccess` in **Policy ARN**.

Sara can now read everything in the account, and change nothing.

---

### Example: Get the Names of the Users

1. Choose `listUsers`.
2. Add a **Function** node with this code:

```javascript
return input.items.map((user) => user.UserName);
```

Result:

```json
["sara", "omar"]
```

---

### Example: Create an Access Key

Choose `createAccessKey` and type the **User Name**. The key is in `parsed.AccessKeyId` and its secret in `parsed.SecretAccessKey`.

AWS gives the secret only once. Save it immediately in a safe place, and do not connect this node to a **Log** node, which would show the secret.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the users of an AWS account
```

Start the workflow, then click the **Manual Trigger**. The users appear in the **Log** node. Type your own access key first.

### Common Patterns

- **New colleague:** Webhook Trigger → AWS IAM (create user) → AWS IAM (add to group)
- **Security check:** AWS IAM (list users) → Function → send an email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A user cannot be deleted

**Cause:** The user still has access keys, policies or groups.

**Solution:** Remove them first with `deleteAccessKey`, `detachUserPolicy` and `removeUserFromGroup`. If the user has a console password, delete it in the AWS console.

#### A new access key does not work immediately

**Cause:** AWS needs a few seconds to share the change.

**Solution:** Add a **Delay** node of 10 seconds before you use the key.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `AWS IAM error: …InvalidClientTokenId…` | **Access Key ID** is wrong or was deleted | Copy the key again, or create a new one |
| `AWS IAM error: …SignatureDoesNotMatch…` | **Secret Access Key** is wrong | Copy the secret again, without spaces |
| `AWS IAM error: …AccessDenied…` | Your user does not have this permission | Add the permission of the operation |
| `AWS IAM error: …EntityAlreadyExists…` | This user already exists | Choose another name |
| `AWS IAM error: …NoSuchEntity…` | The user, group, policy or key does not exist | Check the name with one of the lists |
| `AWS IAM error: …DeleteConflict…` | The user still has keys, policies or groups | Remove them first |
| `AWS IAM error: …ValidationError…` | A field of the operation is empty or not correct | Check the table **Operations** |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS Lambda](/docs/aws-lambda) - Run the functions of your account
- [AWS S3 - Bucket](/docs/aws-s3-bucket) - Manage the buckets
- [If-Else](/docs/if-else) - Continue only when a condition is true
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
