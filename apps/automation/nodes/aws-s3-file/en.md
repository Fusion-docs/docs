---
node_id: "aws-s3-file"
title: "AWS S3 - File"
description: "Upload, check, list and delete files in an Amazon S3 bucket with one node."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.1.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - s3
  - file
  - upload
  - storage
related_nodes:
  - aws-s3-download-file
  - aws-s3-delete-objects
  - aws-s3-folder
  - aws-s3-bucket
---

<!-- SECTION: header -->
# AWS S3 - File

> **Category:** Storage & Files | **Type:** Action Node

Run file operations on an [Amazon S3](https://aws.amazon.com/s3/) bucket: `upload`, `download`, `delete`, `get` and `list`.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS S3 - File** node groups the common file operations in one node. Choose the `operation`; the form shows only the fields it needs.

### Key Features

- **upload:** write text or JSON to a key (`PutObject`)
- **get:** read the details of a file: size, type, date, ETag (`HeadObject`)
- **list:** list the files of a bucket, with an optional prefix (`ListObjectsV2`)
- **delete:** delete one file (`DeleteObject`)
- **download:** check that a file can be read (`GetObject`)

### Use Cases

- Save a JSON result of a workflow to S3
- Check the size or date of a file before using it
- List the files of a folder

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
| `region` | `string` | ❌ No | `us-east-1` | AWS region, e.g. `eu-west-3` |
| `operation` | `enum` | ✅ Yes | `upload` | `upload`, `download`, `delete`, `get` or `list` |
| `bucket` | `string` | ✅ Yes | — | Name of the bucket |
| `key` | `string` | ❌ No | — | Path of the file. Needed for `upload`, `download`, `delete`, `get` |
| `body` | `any` | ❌ No | — | Content to upload (`upload`) |
| `returnBody` | `boolean` | ❌ No | `false` | `download` / `get` only |
| `prefix` | `string` | ❌ No | — | `list` only: keep keys that start with this, e.g. `reports/2026/` |
| `maxKeys` | `number` | ❌ No | 1000 (S3 default) | `list` only: maximum number of files, up to 1000 |

### Credentials

The node uses `accessKeyId` + `secretAccessKey` when set. Otherwise it uses the AWS credentials of the Fusion server (environment variables or IAM role).

### Operations

| Operation | AWS call | Output |
|-----------|----------|--------|
| `upload` | `PutObject` | AWS response: `ETag`, `$metadata`… |
| `download` | `GetObject` | `{ "ok": true }` |
| `delete` | `DeleteObject` | `{ "ok": true }` |
| `get` | `HeadObject` | Details of the file: `ContentLength`, `ContentType`, `LastModified`, `ETag`… |
| `list` | `ListObjectsV2` | Array of files: `Key`, `Size`, `LastModified`, `ETag`… |

To get the content of a file, use [AWS S3 Download File](/docs/aws-s3-download-file).

### Permissions

`s3:PutObject`, `s3:GetObject`, `s3:DeleteObject` and `s3:ListBucket`, depending on the operations used.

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
| `success` | `object | array` | Result of the operation |
| `error` | `object` | Emitted when the AWS call fails: `AWS S3 file.<operation> failed: <message>` |

### Output Example (`list`)

```json
[
  {
    "Key": "reports/2026/sales.csv",
    "LastModified": "2026-12-20T09:14:02.000Z",
    "ETag": "\"9b2cf535f27731c974343645a3985328\"",
    "Size": 2048,
    "StorageClass": "STANDARD"
  }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Upload a JSON File

```json
{
  "accessKeyId": "",
  "secretAccessKey": "",
  "region": "eu-west-3",
  "operation": "upload",
  "bucket": "my-company-files",
  "key": "exports/users.json",
  "body": "{\"users\":[{\"id\":1}]}"
}
```

### Example: Read the Details of a File

```json
{
  "accessKeyId": "",
  "secretAccessKey": "",
  "region": "eu-west-3",
  "operation": "get",
  "bucket": "my-company-files",
  "key": "exports/users.json"
}
```

### Example: List a Folder

```json
{
  "accessKeyId": "",
  "secretAccessKey": "",
  "region": "eu-west-3",
  "operation": "list",
  "bucket": "my-company-files",
  "prefix": "exports/",
  "maxKeys": 100
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List S3 files
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **AWS S3 - File** lists up to 100 files under `exports/`.
3. **Log** shows the list of files.

Set the access key, the region and the bucket, then run the workflow. Change `operation` to try the other operations.

### Common Patterns

- **File (upload) → File (get)**: save a result, then check its size
- **File (list) → Download File**: list, then read one file
- **File (list) → Delete File**: clean up a folder

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `AWS S3 file.get failed: NotFound`

**Cause:** No file has this key.

**Solution:** Check the key with `list`. Keys are case-sensitive and never start with `/`.

#### Error on a bucket in another region

**Cause:** `region` is empty, so `us-east-1` is used.

**Solution:** Set the region of the bucket.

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

- [AWS S3 Download File](/docs/aws-s3-download-file) - Get the content of a file in Base64
- [AWS S3 Delete File](/docs/aws-s3-delete-objects) - Delete one or more files
- [AWS S3 List Objects](/docs/aws-s3-list-objects) - List the files of a bucket
- [AWS S3 - Folder](/docs/aws-s3-folder) - Create, list and delete folders
- [AWS S3 - Bucket](/docs/aws-s3-bucket) - Create, list, read and delete buckets
- [AWS S3 Trigger](/docs/aws-s3-trigger) - Start a workflow on new files

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-03-11 | Initial release |
| 1.1.0 | 2026-12-25 | Full documentation and example workflow |

<!-- /SECTION: changelog -->
