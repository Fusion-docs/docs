---
node_id: "aws-s3-bucket"
title: "AWS S3 - Bucket"
description: "List, create, read and delete the buckets of Amazon S3."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - aws
  - s3
  - bucket
  - storage
related_nodes:
  - aws-s3-create-bucket
  - aws-s3-file
  - aws-s3-folder
---

<!-- SECTION: header -->
# AWS S3 - Bucket

> **Category:** Storage & Files | **Subcategory:** S3 & Object Storage | **Type:** Action Node

Manage the buckets of [Amazon S3](https://aws.amazon.com/s3/), the file storage of AWS.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

In S3, each file is inside a bucket. A bucket has a unique name and is stored in one region of the world. This node works on the buckets, not on the files.

### Key Features

- **Four operations:** List, create, read and delete
- **Check a bucket:** Know if it exists and in which region it is

### Use Cases

- List all the buckets of an account
- Create a bucket for a new project
- Delete a bucket that is not used

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **AWS S3 - Bucket** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **AWS S3 - Bucket** node and type your access key.
3. Choose an **Operation**. `list` needs nothing else.
4. Save, start the workflow, then click the **Manual Trigger**.

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `list` | Return all the buckets of the account | None |
| `create` | Create a private bucket | **Bucket**, **Region** |
| `get` | Check that the bucket exists and return its region | **Bucket**, **Region** |
| `delete` | Delete a bucket. It must be empty | **Bucket**, **Region** |

### Get Your Access Key

1. Sign in to the [AWS console](https://console.aws.amazon.com) and open **IAM**.
2. Open **Users**, create a user, and give it the permissions below.
3. Open the user, then **Security credentials**, and click **Create access key**.
4. Copy the **Access key ID** and the **Secret access key**. AWS shows the secret only once.

Do not use the key of the root account.

### Permissions

| Operation | Permission |
|-----------|------------|
| `list` | `s3:ListAllMyBuckets` |
| `create` | `s3:CreateBucket`, and `s3:PutBucketAcl` if you use **ACL** |
| `get` | `s3:ListBucket` and `s3:GetBucketLocation` |
| `delete` | `s3:DeleteBucket` |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Access Key ID | `accessKeyId` | `string` | ❌ No | — | The ID of your access key. Leave it empty to use the AWS account set on the Fusion server |
| Secret Access Key | `secretAccessKey` | `string` | With an access key | — | The secret of the access key |
| Session Token | `sessionToken` | `string` | ❌ No | — | Only for a temporary key, whose ID starts with `ASIA` |
| Region | `region` | `string` | ❌ No | `us-east-1` | The region of the bucket, such as `eu-west-3` for Paris |
| Operation | `operation` | `string` | ✅ Yes | `list` | `list`, `create`, `delete` or `get` |
| Bucket | `bucket` | `string` | For create, get and delete | — | The name of the bucket |
| ACL | `acl` | `string` | ❌ No | — | For `create`. An access rule in one word, such as `private`. Leave it empty: a new bucket is private |

### Rules for the Name

- from 3 to 63 characters
- only small letters, numbers, hyphens and points
- starts and ends with a letter or a number
- not used by anyone else in the world: `my-company-files-2026` is safer than `files`

### Public Buckets

AWS blocks public access on new buckets, so `create` refuses an **ACL** such as `public-read`. To share files, change the access of the bucket in the AWS console after its creation.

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
| `success` | `object` or `list` | The result of the operation |
| `error` | `Error` | AWS refused the operation |

### Output Structure

**`list`:** a list with all the buckets.

```json
[
  { "Name": "my-company-files-2026", "CreationDate": "2026-12-23T10:15:00.000Z" }
]
```

**`create`:**

```json
{
  "Location": "http://my-company-files-2026.s3.amazonaws.com/",
  "$metadata": { "httpStatusCode": 200, "requestId": "TI5Gz600…", "attempts": 1 }
}
```

**`get`:**

```json
{ "bucket": "my-company-files-2026", "location": "eu-west-3" }
```

**`delete`:**

```json
{ "ok": true }
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Bucket in Paris

| Field | Value |
|-------|-------|
| Operation | `create` |
| Bucket | `my-company-files-2026` |
| Region | `eu-west-3` |

---

### Example: Find the Buckets of a Project

1. Choose `list`.
2. Add a **Function** node with this code. It keeps the buckets whose name starts with `my-company-`:

```javascript
return input.filter((bucket) => bucket.Name.startsWith("my-company-"));
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your S3 buckets
```

Start the workflow, then click the **Manual Trigger**. The list appears in the **Log** node. Type your own access key first.

### Common Patterns

- **List of the buckets:** Manual Trigger → AWS S3 - Bucket (list) → Function (filter)
- **Check before a copy:** AWS S3 - Bucket (get) → AWS S3 Copy File

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The bucket is in another region

**Cause:** **Region** is not the one of the bucket.

**Solution:** Type the region shown next to the bucket in the AWS console.

#### The bucket cannot be deleted

**Cause:** It still has files.

**Solution:** Delete its files first, with **AWS S3 - File** or in the AWS console.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Bucket is required for create` | **Bucket** is empty. The same message exists for `get` and `delete` | Type the name of the bucket |
| `AWS S3 bucket.get failed: The specified bucket does not exist` | No bucket has this name | Check the name with `list` |
| `AWS S3 bucket.get failed: The bucket is in another region` | **Region** is wrong | Use the region of the bucket |
| `AWS S3 bucket.get failed: Access denied` | The bucket belongs to someone else, or a permission is missing | Check the name and the permissions |
| `AWS S3 bucket.delete failed: The bucket you tried to delete is not empty` | The bucket has files | Delete the files first |
| `AWS S3 bucket.create failed: Bucket cannot have public ACLs set with BlockPublicAccess enabled` | **ACL** is public | Leave **ACL** empty |
| `AWS S3 bucket.list failed: The AWS Access Key Id you provided does not exist in our records.` | **Access Key ID** is wrong or was deleted | Copy the key again, or create a new one |
| `AWS S3 bucket.list failed: The request signature we calculated does not match the signature you provided. …` | **Secret Access Key** is wrong | Copy the secret again, without spaces |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS S3 Create Bucket](/docs/aws-s3-create-bucket) - Only create a bucket
- [AWS S3 - File](/docs/aws-s3-file) - Upload and download files
- [AWS S3 - Folder](/docs/aws-s3-folder) - Manage the folders of a bucket

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
