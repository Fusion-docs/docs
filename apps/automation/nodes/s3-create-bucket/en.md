---
node_id: "s3-create-bucket"
title: "S3 Create Bucket"
description: "Create a bucket on Amazon S3 or S3-compatible storage (MinIO, Wasabi, DigitalOcean Spaces…)."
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
  - s3-delete-bucket
  - s3-list-buckets
  - s3-create-folder
---

<!-- SECTION: overview -->
# S3 Create Bucket

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create a **bucket**, the top container that holds files, on **Amazon S3** or an **S3-compatible** service (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2…).

### Use Cases

- **Setup:** create the bucket of a new project or customer.
- **Tests:** create a temporary bucket, then delete it with [S3 Delete Bucket](/docs/s3-delete-bucket).
- **MinIO:** prepare buckets on a local server.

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
| `bucketName` | `string` | Yes | Name of the bucket, e.g. `my-company-files`. |

Bucket names: 3 to 63 characters, lowercase letters, digits, `-` and `.`. On Amazon S3 the name must be unique in the whole world, not only in your account.

The key needs the `s3:CreateBucket` permission.

> **Amazon S3 and regions:** the node does not send a location. On Amazon S3 it works as is in `us-east-1`. In other regions, AWS can answer `IllegalLocationConstraintException`: create the bucket in the AWS console, or with [AWS S3 Create Bucket](/docs/aws-s3-create-bucket). MinIO and most S3-compatible services are not affected.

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
| `success` | `object` | `bucket` (the name) and `result`, the S3 answer (`Location`). |
| `error` | `Error` | The AWS SDK error, e.g. `BucketAlreadyExists`, `InvalidBucketName`, `AccessDenied`. |

### Output Example

```json
{
  "bucket": "my-company-files",
  "result": {
    "Location": "/my-company-files"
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
title: Create an S3 bucket
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 Create Bucket Node:** Creates the bucket `my-company-files`.
3. **Log Node:** Displays the result.

Set the region, the keys and a free bucket name, then run the workflow.

### Example Configurations

#### Amazon S3 (`us-east-1`)

```json
{
  "region": "us-east-1",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "bucketName": "my-company-files"
}
```

#### MinIO

```json
{
  "endpoint": "http://minio:9000",
  "forcePathStyle": true,
  "region": "us-east-1",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "bucketName": "my-company-files"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- New buckets on Amazon S3 are private by default. Keep them private unless you need public access.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Region is missing`
- **Cause:** `region` is empty and the server has no `AWS_REGION`.
- **Solution:** Set `region`.

#### `IllegalLocationConstraintException`
- **Cause:** Amazon S3 outside `us-east-1`: the node sends no location.
- **Solution:** See the note in the configuration section.

#### `BucketAlreadyExists` / `BucketAlreadyOwnedByYou`
- **Cause:** The name is taken, by another account or by you.
- **Solution:** Choose another name, or use the bucket you already have.

#### `InvalidBucketName`
- **Cause:** Uppercase letters, `_`, spaces, or wrong length.
- **Solution:** Follow the naming rules above.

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
