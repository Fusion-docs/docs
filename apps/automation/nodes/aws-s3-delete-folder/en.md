---
node_id: "aws-s3-delete-folder"
title: "AWS S3 Delete Folder"
description: "Delete a folder and all the files inside it from an Amazon S3 bucket."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - s3
  - folder
  - delete
  - storage
related_nodes:
  - aws-s3-folder
  - aws-s3-create-folder
  - aws-s3-delete-objects
---

<!-- SECTION: header -->
# AWS S3 Delete Folder

> **Category:** Storage & Files | **Type:** Action Node

Delete a folder, with all its files and subfolders, from an [Amazon S3](https://aws.amazon.com/s3/) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS S3 Delete Folder** node lists every object whose key starts with the folder path (`ListObjectsV2`), then deletes them in batches (`DeleteObjects`). It goes on page by page until the folder is empty.

### Key Features

- **Recursive:** files and subfolders are deleted
- **Batches:** up to 1000 files per request
- **Report:** list of deleted keys and of errors

### Use Cases

- Remove the files of a finished job
- Empty a bucket before deleting it
- Clean up a customer folder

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
| `bucketName` | `string` | ✅ Yes | — | Name of the bucket |
| `folderPath` | `string` | ✅ Yes | — | Folder to delete, e.g. `tmp/2026-12/`. A final `/` is added if missing |
| `batchSize` | `number` | ❌ No | `1000` | Files deleted per request, up to 1000 |

### Credentials

The node uses, in this order:

1. `accessKeyId` + `secretAccessKey` (and `sessionToken` for temporary credentials).
2. `profile`, a named profile of the AWS credentials file on the Fusion server.
3. The AWS credentials of the server itself (environment variables or IAM role).

To create an access key: AWS Console → **IAM** → **Users** → your user → **Security credentials** → **Create access key**.

### Permissions

The IAM user or role needs `s3:ListBucket` and `s3:DeleteObject` on the bucket.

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
| `success` | `object` | `deleted` and `errors` lists |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "deleted": [
    { "Key": "tmp/2026-12/" },
    { "Key": "tmp/2026-12/report.pdf" }
  ],
  "errors": []
}
```

An empty folder gives `{ "deleted": [], "errors": [] }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Delete a Temporary Folder

```json
{
  "accessKeyId": "",
  "secretAccessKey": "",
  "region": "eu-west-3",
  "bucketName": "my-company-files",
  "folderPath": "tmp/2026-12/"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete an S3 folder
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **AWS S3 Delete Folder** deletes `tmp/2026-12/` and everything inside it.
3. **Log** shows the deleted keys and the errors.

Set the access key, the region, the bucket and the folder, then run the workflow.

> **Warning:** The deletion cannot be undone.

### Common Patterns

- **Get Folder → Delete Folder**: check the content before deleting
- **Delete Folder → Delete Bucket**: empty a bucket, then delete it

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `deleted` is empty

**Cause:** No file starts with this path. The path is case-sensitive.

**Solution:** Check `folderPath` with [AWS S3 Get Folder](/docs/aws-s3-get-folder).

#### Some keys are in `errors`

**Cause:** S3 refused to delete these files, usually `AccessDenied`.

**Solution:** Read the `Code` and `Message` of each error.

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

- [AWS S3 - Folder](/docs/aws-s3-folder) - Create, list and delete folders
- [AWS S3 Create Folder](/docs/aws-s3-create-folder) - Create a folder
- [AWS S3 Get Folder](/docs/aws-s3-get-folder) - List the content of a folder
- [AWS S3 Delete File](/docs/aws-s3-delete-objects) - Delete one or more files
- [AWS S3 Delete Bucket](/docs/aws-s3-delete-bucket) - Delete an empty bucket

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
