---
node_id: "aws-s3-delete-bucket"
title: "AWS S3 Delete Bucket"
description: "Delete an empty Amazon S3 bucket."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - s3
  - bucket
  - storage
related_nodes:
  - aws-s3-bucket
  - aws-s3-create-bucket
  - aws-s3-delete-folder
---

<!-- SECTION: header -->
# AWS S3 Delete Bucket

> **Category:** Storage & Files | **Type:** Action Node

Delete an [Amazon S3](https://aws.amazon.com/s3/) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS S3 Delete Bucket** node deletes a bucket (`DeleteBucket`). AWS only deletes empty buckets: delete the files first, for example with [AWS S3 Delete Folder](/docs/aws-s3-delete-folder).

### Key Features

- **One call:** delete the bucket by its name
- **Clear output:** `status` and the bucket name

### Use Cases

- Clean up temporary buckets after a test
- Remove the bucket of a closed project
- Delete a customer's bucket after an export

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessKeyId` | `string` | ❌ No | — | Access key ID of an IAM user |
| `secretAccessKey` | `string` | ❌ No | — | Secret key of the access key |
| `sessionToken` | `string` | ❌ No | — | Only for temporary credentials (STS) |
| `profile` | `string` | ❌ No | — | Named profile from the AWS credentials file on the Fusion server |
| `region` | `string` | ❌ No | — | AWS region, e.g. `eu-west-3` |
| `bucketName` | `string` | ✅ Yes | — | Name of the bucket to delete |

### Credentials

The node uses, in this order:

1. `accessKeyId` + `secretAccessKey` (and `sessionToken` for temporary credentials).
2. `profile`, a named profile of the AWS credentials file on the Fusion server.
3. The AWS credentials of the server itself (environment variables or IAM role).

To create an access key: AWS Console → **IAM** → **Users** → your user → **Security credentials** → **Create access key**.

### Permissions

The IAM user or role needs `s3:DeleteBucket` on the bucket.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Confirmation of the deletion |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "status": "deleted",
  "bucket": "my-test-bucket"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Delete a Test Bucket

```json
{
  "accessKeyId": "",
  "secretAccessKey": "",
  "region": "eu-west-3",
  "bucketName": "my-test-bucket"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete an S3 bucket
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **AWS S3 Delete Bucket** deletes the bucket `my-test-bucket`.
3. **Log** shows the confirmation.

Set the access key, the region and the name of an empty bucket, then run the workflow.

> **Warning:** The deletion cannot be undone.

### Common Patterns

- **Delete Folder → Delete Bucket**: empty the bucket, then delete it
- **List Buckets → Delete Bucket**: clean up buckets by name

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `BucketNotEmpty`

**Cause:** The bucket still holds files (or old versions, if versioning is on).

**Solution:** Delete the files first with [AWS S3 Delete Folder](/docs/aws-s3-delete-folder) or [AWS S3 Delete File](/docs/aws-s3-delete-objects). With versioning, empty the bucket in the AWS Console.

#### `AccessDenied`

**Cause:** The IAM user or role does not have the S3 permission needed.

**Solution:** Add the permission listed in **Configuration** to the IAM policy.

#### `The security token included in the request is invalid` / `SignatureDoesNotMatch`

**Cause:** Wrong access key, wrong secret, or expired temporary credentials.

**Solution:** Check the keys. With temporary credentials, get a new `sessionToken`.

#### `NoSuchBucket`

**Cause:** The bucket does not exist, or the name has a typo.

**Solution:** List your buckets with [AWS S3 List Buckets](/docs/aws-s3-list-buckets).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS S3 - Bucket](/docs/aws-s3-bucket) - Create, list, read and delete buckets
- [AWS S3 Create Bucket](/docs/aws-s3-create-bucket) - Create a bucket
- [AWS S3 List Buckets](/docs/aws-s3-list-buckets) - List the buckets of the account
- [AWS S3 Delete Folder](/docs/aws-s3-delete-folder) - Delete a folder and its files

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
