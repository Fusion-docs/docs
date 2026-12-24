---
node_id: "aws-s3-search-buckets"
title: "AWS S3 Search Buckets"
description: "Find Amazon S3 buckets by exact name or by the start of their name."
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
  - bucket
  - search
related_nodes:
  - aws-s3-list-buckets
  - aws-s3-bucket
  - aws-s3-list-objects
---

<!-- SECTION: header -->
# AWS S3 Search Buckets

> **Category:** Storage & Files | **Subcategory:** S3 & Object Storage | **Type:** Action Node

Find Amazon S3 buckets by exact name, or by the start of their name.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Use this node when an account has many buckets and you need only some of them.

### Use Cases

- Check that a bucket exists before using it
- Find all the buckets of a project from a common prefix

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `bucketName` | `string` | No | — | Exact name of the bucket to find |
| `prefix` | `string` | No | — | Find buckets whose name starts with this |
| `region` | `string` | No | — | AWS region, e.g. `eu-west-3` |
| `accessKeyId` | `string` | No | — | AWS access key ID of an IAM user |
| `secretAccessKey` | `string` | No | — | Secret key of the access key |
| `sessionToken` | `string` | No | — | Only for temporary credentials |
| `profile` | `string` | No | — | Named AWS profile on the Fusion server, used when no access key is set |

Fill in `bucketName` to find one bucket, or `prefix` to find several.

### Credentials

Fill in `accessKeyId` and `secretAccessKey`, or leave them empty to use `profile` or the server's own AWS credentials. The AWS user needs the `s3:ListAllMyBuckets` permission.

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
| `success` | `object` | The matching buckets |
| `error` | `Error` | The request failed |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Find One Bucket

```json
{
  "bucketName": "my-company-files"
}
```

### Find the Buckets of a Project

```json
{
  "prefix": "my-company-"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search S3 buckets by name
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### No bucket is found

Check the spelling. Bucket names are always in lowercase, and `prefix` only matches the start of the name.

#### Access denied

The AWS user does not have the `s3:ListAllMyBuckets` permission. Ask your AWS administrator to add it.

#### Invalid credentials

Check the access key and the secret key. Temporary credentials also need `sessionToken`, and they expire.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS S3 - Bucket](/docs/aws-s3-bucket) - Manage buckets
- [AWS S3 - File](/docs/aws-s3-file) - Work with files
- [Amazon S3 documentation](https://docs.aws.amazon.com/s3/) - Official reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
