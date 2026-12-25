---
node_id: "aws-s3-download-file"
title: "AWS S3 Download File"
description: "Download a file from an Amazon S3 bucket and get its content in Base64."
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
  - download
  - base64
  - storage
related_nodes:
  - aws-s3-file
  - aws-s3-list-objects
  - aws-s3-delete-objects
---

<!-- SECTION: header -->
# AWS S3 Download File

> **Category:** Storage & Files | **Type:** Action Node

Download a file from an [Amazon S3](https://aws.amazon.com/s3/) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS S3 Download File** node reads a file (`GetObject`) and returns its full content as a Base64 string. Any file type works: PDF, image, CSV, ZIP…

### Key Features

- **Any file type**
- **Base64 output:** ready for nodes that take Base64 (email attachments, OCR, AI)

### Use Cases

- Attach a file from S3 to an email
- Send a PDF to an OCR node
- Read a CSV export before parsing it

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
| `key` | `string` | ✅ Yes | — | Path of the file, e.g. `reports/2026/sales.pdf` |

### Credentials

The node uses, in this order:

1. `accessKeyId` + `secretAccessKey` (and `sessionToken` for temporary credentials).
2. `profile`, a named profile of the AWS credentials file on the Fusion server.
3. The AWS credentials of the server itself (environment variables or IAM role).

To create an access key: AWS Console → **IAM** → **Users** → your user → **Security credentials** → **Create access key**.

### Permissions

The IAM user or role needs `s3:GetObject` on the bucket.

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
| `success` | `object` | The bucket, the key and the content in Base64 |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "bucket": "my-company-files",
  "key": "reports/2026/sales.csv",
  "contentBase64": "bW9udGgsdG90YWwKMjAyNi0xMSwxMjUwMAo="
}
```

The whole file is loaded in memory. Prefer files of a few MB.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Download a Report

```json
{
  "accessKeyId": "",
  "secretAccessKey": "",
  "region": "eu-west-3",
  "bucketName": "my-company-files",
  "key": "reports/2026/sales.pdf"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Download a file from S3
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **AWS S3 Download File** downloads `reports/2026/sales.csv`.
3. **Log** shows the bucket, the key and the Base64 content.

Set the access key, the region, the bucket and the key of an existing file, then run the workflow.

### Common Patterns

- **List Objects → Download File**: pick a file, then read it
- **Download File → Mistral Document AI**: extract the text of a PDF

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `NoSuchKey`

**Cause:** No file has this key. Keys are case-sensitive and never start with `/`.

**Solution:** Copy the key from [AWS S3 List Objects](/docs/aws-s3-list-objects).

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
- [AWS S3 List Objects](/docs/aws-s3-list-objects) - List the files of a bucket
- [AWS S3 Delete File](/docs/aws-s3-delete-objects) - Delete one or more files
- [AWS S3 Copy File](/docs/aws-s3-copy-object) - Copy a file

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
