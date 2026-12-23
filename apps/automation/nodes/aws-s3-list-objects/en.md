---
node_id: "aws-s3-list-objects"
title: "AWS S3 List Files"
description: "List the files of an Amazon S3 bucket, with an optional prefix and pagination."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - aws
  - s3
  - storage
  - files
  - list
related_nodes:
  - aws-s3-get-folder
  - aws-s3-file
  - aws-s3-trigger
---

<!-- SECTION: header -->
# AWS S3 List Files

> **Category:** Storage & Files | **Subcategory:** S3 & Object Storage | **Type:** Action Node

List the files stored in an Amazon S3 bucket.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node lists the files of a bucket, and can keep only those whose path starts with a given prefix. It returns information about the files, not their content.

### Use Cases

- Find the files to process in a bucket
- Check that an upload arrived
- Create an inventory of stored files

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `bucketName` | `string` | Yes | — | Name of the bucket, e.g. `my-company-files` |
| `prefix` | `string` | No | — | Only list files whose path starts with this, e.g. `reports/2026/` |
| `maxKeys` | `number` | No | — | Maximum number of files to return, up to `1000` |
| `continuationToken` | `string` | No | — | `nextContinuationToken` from the previous result, to get the next page |
| `region` | `string` | No | — | AWS region, e.g. `eu-west-3` |
| `accessKeyId` | `string` | No | — | AWS access key ID of an IAM user |
| `secretAccessKey` | `string` | No | — | Secret key of the access key |
| `sessionToken` | `string` | No | — | Only for temporary credentials |
| `profile` | `string` | No | — | Named AWS profile on the Fusion server, used when no access key is set |

### Read More Than 1000 Files

One request returns up to 1000 files. When there are more, the result contains `nextContinuationToken`. Copy it into `continuationToken` to get the next page, and repeat until it is no longer returned.

### Credentials

Fill in `accessKeyId` and `secretAccessKey`, or leave them empty to use `profile` or the server's own AWS credentials. The AWS user needs the `s3:ListBucket` permission on the bucket.

> Store the keys as secrets. Never commit them in a workflow file.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The files and, when there are more, `nextContinuationToken` |
| `error` | `Error` | The request failed |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### List a Bucket

```json
{
  "bucketName": "my-company-files",
  "maxKeys": 100
}
```

### List the Files of One Folder

```json
{
  "bucketName": "my-company-files",
  "prefix": "reports/2026/"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the files of an S3 bucket
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### No file is returned

Check `prefix`. It is case-sensitive and must not start with `/`.

#### Some files are missing

Only one page is returned. Use `continuationToken` to read the next one.

#### The bucket is not found

Check the bucket name and set the region where it was created.

#### Access denied

The AWS user does not have the `s3:ListBucket` permission. Ask your AWS administrator to add it.

#### Invalid credentials

Check the access key and the secret key. Temporary credentials also need `sessionToken`, and they expire.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS S3 - File](/docs/aws-s3-file) - Work with files
- [AWS S3 - Folder](/docs/aws-s3-folder) - Manage folders
- [AWS S3 - New Object Trigger](/docs/aws-s3-trigger) - Start a workflow when a file arrives
- [Amazon S3 documentation](https://docs.aws.amazon.com/s3/) - Official reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
