---
node_id: "aws-s3-delete-objects"
title: "AWS S3 Delete File"
description: "Delete one or more files from an Amazon S3 bucket in one request."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - s3
  - file
  - delete
  - storage
related_nodes:
  - aws-s3-file
  - aws-s3-delete-folder
  - aws-s3-list-objects
---

<!-- SECTION: header -->
# AWS S3 Delete File

> **Category:** Storage & Files | **Type:** Action Node

Delete one or more files from an [Amazon S3](https://aws.amazon.com/s3/) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS S3 Delete File** node deletes a list of files in one request (`DeleteObjects`). It returns the keys that were deleted and the keys that failed.

### Key Features

- **Several files at once:** up to 1000 keys per run
- **Report:** `deleted` and `errors` lists

### Use Cases

- Remove files after they are processed
- Delete old exports
- Clean up files listed by another node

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
| `keys` | `string[]` | ✅ Yes | — | Paths of the files to delete, e.g. `["reports/old.pdf"]`. At least one, up to 1000 |

### Credentials

The node uses, in this order:

1. `accessKeyId` + `secretAccessKey` (and `sessionToken` for temporary credentials).
2. `profile`, a named profile of the AWS credentials file on the Fusion server.
3. The AWS credentials of the server itself (environment variables or IAM role).

To create an access key: AWS Console → **IAM** → **Users** → your user → **Security credentials** → **Create access key**.

### Permissions

The IAM user or role needs `s3:DeleteObject` on the bucket.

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
    { "Key": "exports/2026-11.csv" },
    { "Key": "exports/2026-10.csv" }
  ],
  "errors": []
}
```

S3 reports a key as deleted even if the file did not exist.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Delete Two Files

```json
{
  "accessKeyId": "",
  "secretAccessKey": "",
  "region": "eu-west-3",
  "bucketName": "my-company-files",
  "keys": ["exports/2026-11.csv", "exports/2026-10.csv"]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete S3 files
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **AWS S3 Delete File** deletes the two files of `keys`.
3. **Log** shows the deleted keys and the errors.

Set the access key, the region, the bucket and the keys, then run the workflow.

> **Warning:** The deletion cannot be undone (unless versioning is on).

### Common Patterns

- **List Objects → Delete File**: delete the files of a listing
- **Download File → Delete File**: move a file out of S3

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A deleted file is still there

**Cause:** The key does not match exactly (case, leading `/`, spaces). S3 still reports it as deleted.

**Solution:** Copy the key from [AWS S3 List Objects](/docs/aws-s3-list-objects). Keys never start with `/`.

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

- [AWS S3 - File](/docs/aws-s3-file) - Upload, read, list and delete files
- [AWS S3 Delete Folder](/docs/aws-s3-delete-folder) - Delete a folder and its files
- [AWS S3 List Objects](/docs/aws-s3-list-objects) - List the files of a bucket
- [AWS S3 Download File](/docs/aws-s3-download-file) - Get the content of a file in Base64

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
