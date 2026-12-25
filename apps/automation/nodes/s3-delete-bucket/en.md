---
node_id: "s3-delete-bucket"
title: "S3 Delete Bucket"
description: "Delete an empty bucket from Amazon S3 or S3-compatible storage (MinIO, Wasabi, DigitalOcean Spaces…)."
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
  - s3-create-bucket
  - s3-delete-file
  - s3-list-buckets
---

<!-- SECTION: overview -->
# S3 Delete Bucket

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Delete a **bucket** from **Amazon S3** or an **S3-compatible** service (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2…).

The bucket must be **empty**: delete its files first with [S3 Delete Files](/docs/s3-delete-file).

### Use Cases

- **Clean-up:** remove the bucket of a closed project.
- **Tests:** delete a temporary bucket made by [S3 Create Bucket](/docs/s3-create-bucket).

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
| `bucketName` | `string` | Yes | Name of the bucket to delete, e.g. `my-company-files`. |

The key needs the `s3:DeleteBucket` permission. On Amazon S3, the region must be the bucket's region.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.bucket }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `bucket` (the name) and `result`, the S3 answer (request metadata only). |
| `error` | `Error` | The AWS SDK error, e.g. `BucketNotEmpty`, `NoSuchBucket`, `AccessDenied`. |

### Output Example

```json
{
  "bucket": "my-company-files",
  "result": {
    "$metadata": {
      "httpStatusCode": 204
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
title: Delete an S3 bucket
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 Delete Bucket Node:** Deletes the empty bucket `my-test-bucket`.
3. **Log Node:** Displays the result.

### Common Patterns

- **List Files → Delete Files → Delete Bucket**: empty the bucket, then delete it

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Deleting a bucket cannot be undone. Test on a test bucket first.

- Store the keys in Fusion's **Secrets** vault.
- Give `s3:DeleteBucket` only to the keys that need it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `BucketNotEmpty`
- **Cause:** The bucket still has files (or old versions, if versioning is on).
- **Solution:** Delete them with [S3 Delete Files](/docs/s3-delete-file), then run again.

#### `NoSuchBucket`
- **Cause:** Wrong name, or the bucket is already deleted.
- **Solution:** Check with [S3 List Buckets](/docs/s3-list-buckets).

#### `AccessDenied`
- **Cause:** The key lacks `s3:DeleteBucket`, or the bucket belongs to another account.
- **Solution:** Check the key's policy.

#### `Region is missing` / `PermanentRedirect`
- **Cause:** `region` is empty, or not the bucket's region.
- **Solution:** Set the bucket's region.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [S3 Create Bucket](/docs/s3-create-bucket) - Create a bucket
- [S3 Delete Files](/docs/s3-delete-file) - Delete files from a bucket
- [S3 List Buckets](/docs/s3-list-buckets) - List the buckets of an account

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
