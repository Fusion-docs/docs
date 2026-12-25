---
node_id: "s3-copy-file"
title: "S3 Copy File"
description: "Copy a file to another path or bucket in Amazon S3 or S3-compatible storage (MinIO, Wasabi, DigitalOcean Spaces…)."
category: "integrations"
subcategory: "storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - s3
  - storage
  - aws
  - minio
related_nodes:
  - s3-upload-file
  - s3-delete-file
  - s3-list-files
---

<!-- SECTION: overview -->
# S3 Copy File

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Copy a file (object) to another path, in the same bucket or in another bucket, on **Amazon S3** or an **S3-compatible** service (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2…). The source file is kept.

### Use Cases

- **Archive:** copy a file to an `archive/` folder before changing it.
- **Publish:** copy a file from a private bucket to a public bucket.
- **Move:** copy, then delete the source with [S3 Delete File](/docs/s3-delete-file).

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `region` | `string` | Yes* | Region, e.g. `eu-west-3`. *Set it always: without it (and without `AWS_REGION` on the server) the node fails. For MinIO any value works, e.g. `us-east-1`; for R2 use `auto`. |
| `accessKeyId` | `string` | No | Access key ID. |
| `secretAccessKey` | `string` | No | Secret key. |
| `sessionToken` | `string` | No | Only for temporary credentials (STS). |
| `profile` | `string` | No | Named profile from the AWS credentials file of the Fusion server, used when no access key is set. |
| `endpoint` | `string` | No | URL of an S3-compatible service, e.g. `https://s3.wasabisys.com`, `http://minio:9000`. Leave empty for Amazon S3. |
| `forcePathStyle` | `boolean` | No | Use `host/bucket/key` URLs. Needed for MinIO and most self-hosted services. |

Without access key or profile, the node uses the credentials of the Fusion server (environment variables, IAM role).

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sourceBucket` | `string` | Yes | Bucket of the file to copy. |
| `sourceKey` | `string` | Yes | Path of the file to copy, e.g. `reports/2026/sales.pdf`. |
| `destinationBucket` | `string` | Yes | Bucket to copy into. Can be the same as `sourceBucket`. |
| `destinationKey` | `string` | Yes | Path of the copy, e.g. `archive/sales.pdf`. A file already at this path is replaced. |

Both buckets must be on the same service and reachable with the same credentials. The key needs `s3:GetObject` on the source and `s3:PutObject` on the destination.

> Write keys without a leading `/`. Avoid spaces and special characters in `sourceKey`: the node does not encode it, and the copy can fail.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.key }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The four paths and `result`, the S3 answer (`CopyObjectResult` with `ETag` and `LastModified`). |
| `error` | `Error` | The AWS SDK error, e.g. `NoSuchKey`, `NoSuchBucket`, `AccessDenied`. |

### Output Example

```json
{
  "sourceBucket": "my-company-files",
  "sourceKey": "reports/2026/sales.pdf",
  "destinationBucket": "my-company-files",
  "destinationKey": "archive/sales.pdf",
  "result": {
    "CopyObjectResult": {
      "ETag": "\"9b2cf535f27731c974343645a3985328\"",
      "LastModified": "2026-12-25T10:12:03.000Z"
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Copy a file in S3
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 Copy File Node:** Copies `reports/2026/sales.pdf` to `archive/sales.pdf`.
3. **Log Node:** Displays the result.

Set the region, the keys and the bucket names, then run the workflow.

### Example Configuration

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "sourceBucket": "my-company-files",
  "sourceKey": "reports/2026/sales.pdf",
  "destinationBucket": "my-company-files",
  "destinationKey": "archive/sales.pdf"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Give the key access only to the buckets it needs.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Region is missing`
- **Cause:** `region` is empty and the server has no `AWS_REGION`.
- **Solution:** Set `region`.

#### `NoSuchKey`
- **Cause:** No file at `sourceKey`, or the key has special characters.
- **Solution:** Check the path with [S3 List Files](/docs/s3-list-files) (case matters).

#### `NoSuchBucket`
- **Cause:** One of the buckets does not exist.
- **Solution:** Check the names with [S3 List Buckets](/docs/s3-list-buckets).

#### `AccessDenied`
- **Cause:** The key cannot read the source or write the destination.
- **Solution:** Add `s3:GetObject` and `s3:PutObject` to its policy.

#### Connection errors with MinIO
- **Cause:** Wrong `endpoint`, or virtual-host URLs not supported.
- **Solution:** Check the endpoint and set `forcePathStyle: true`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
