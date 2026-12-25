---
node_id: "aws-s3-create-folder"
title: "AWS S3 Create Folder"
description: "Create a folder in an Amazon S3 bucket."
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
  - storage
related_nodes:
  - aws-s3-folder
  - aws-s3-delete-folder
  - aws-s3-get-folder
---

<!-- SECTION: header -->
# AWS S3 Create Folder

> **Category:** Storage & Files | **Type:** Action Node

Create a folder in an [Amazon S3](https://aws.amazon.com/s3/) bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

S3 has no real folders: a folder is an empty object whose key ends with `/`. The **AWS S3 Create Folder** node creates this object (`PutObject`). The folder then appears in the AWS Console, and files whose key starts with this path are shown inside it.

### Key Features

- **Adds the final `/`** when it is missing
- **Nested paths:** `reports/2026/` creates the full path in one call
- **Simple output:** the bucket and the folder key

### Use Cases

- Prepare one folder per customer or per month
- Create the target folder before uploading files
- Build a folder tree for a new project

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
| `bucketName` | `string` | ✅ Yes | — | Name of the bucket, e.g. `my-company-files` |
| `folderPath` | `string` | ✅ Yes | — | Folder to create, e.g. `reports/2026/` |

### Credentials

The node uses, in this order:

1. `accessKeyId` + `secretAccessKey` (and `sessionToken` for temporary credentials).
2. `profile`, a named profile of the AWS credentials file on the Fusion server.
3. The AWS credentials of the server itself (environment variables or IAM role).

To create an access key: AWS Console → **IAM** → **Users** → your user → **Security credentials** → **Create access key**.

### Permissions

The IAM user or role needs `s3:PutObject` on the bucket.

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
| `success` | `object` | The bucket and the created folder |
| `error` | `object` | Emitted when the request fails |

### Output Example

```json
{
  "bucket": "my-company-files",
  "folder": "reports/2026/"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Folder for a Year

```json
{
  "accessKeyId": "",
  "secretAccessKey": "",
  "region": "eu-west-3",
  "bucketName": "my-company-files",
  "folderPath": "reports/2026"
}
```

The node creates `reports/2026/`.

### Example: Folder for Each Customer

Use a value from the previous node in `folderPath`, for example `customers/{{customerId}}/`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create an S3 folder
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **AWS S3 Create Folder** creates the folder `reports/2026/` in the bucket.
3. **Log** shows the bucket and the folder key.

Set the access key, the region and the bucket name, then run the workflow.

### Common Patterns

- **Create Folder → Upload File**: prepare the target folder, then upload into it
- **Create Folder → Get Folder**: check the folder exists

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The folder is not visible

**Cause:** The Console is open on another bucket or region.

**Solution:** Refresh the bucket page and check `bucketName`.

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
- [AWS S3 Delete Folder](/docs/aws-s3-delete-folder) - Delete a folder and its files
- [AWS S3 Get Folder](/docs/aws-s3-get-folder) - List the content of a folder
- [AWS S3 - File](/docs/aws-s3-file) - Upload, read, list and delete files

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
