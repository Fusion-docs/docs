---
node_id: "s3-list-buckets"
title: "S3 List Buckets"
description: "List all buckets of an Amazon S3 or S3-compatible account (MinIO, Wasabi, DigitalOcean Spaces…) with their creation date."
category: "integrations"
subcategory: "storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - s3
  - storage
  - aws
  - minio
related_nodes:
  - s3-search-buckets
  - s3-list-files
  - s3-get-all-folders
---

<!-- SECTION: overview -->
# S3 List Buckets

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

List **all buckets** of an **Amazon S3** account or of an **S3-compatible** service (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2…), with their creation date.

### Use Cases

- **Inventory:** Report the buckets of an account.
- **Checks:** Verify that a bucket exists before uploading to it.
- **Loops:** Run a backup or a clean-up on each bucket.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

Works with **Amazon S3** and **S3-compatible** services (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2, Backblaze B2…).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `region` | `string` | Yes* | Region, e.g. `eu-west-3`. *Set it always: without it (and without `AWS_REGION` on the server) the node fails. For MinIO any value works, e.g. `us-east-1`; for R2 use `auto`. |
| `accessKeyId` | `string` | No | Access key ID. |
| `secretAccessKey` | `string` | No | Secret key. |
| `sessionToken` | `string` | No | Only for temporary credentials (STS). |
| `profile` | `string` | No | Named profile from the AWS credentials file of the Fusion server, used when no access key is set. |
| `endpoint` | `string` | No | URL of an S3-compatible service, e.g. `https://s3.wasabisys.com`, `https://fra1.digitaloceanspaces.com`, `http://minio:9000`. Leave empty for Amazon S3. |
| `forcePathStyle` | `boolean` | No | Use `host/bucket/key` URLs. Needed for MinIO and most self-hosted services. |

Without access key or profile, the node uses the credentials of the Fusion server (environment variables, IAM role).

### Parameters

No other parameter: the node lists every bucket the credentials can see.

The key needs the `s3:ListAllMyBuckets` permission.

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
| `success` | `object` | `buckets`: list of `{ name, creationDate }`. |
| `error` | `Error` | The AWS SDK error, e.g. `AccessDenied`, `NoSuchBucket`, `Region is missing`. |

### Output Example

```json
{
  "buckets": [
    {
      "name": "my-company-files",
      "creationDate": "2026-03-11T09:20:15.000Z"
    },
    {
      "name": "fusion-backups",
      "creationDate": "2026-06-02T14:02:51.000Z"
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List S3 buckets
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 List Buckets Node:** Lists the buckets.
3. **Log Node:** Displays the result.

### Example Configurations

#### Amazon S3

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}"
}
```

#### MinIO

```json
{
  "endpoint": "http://minio:9000",
  "forcePathStyle": true,
  "region": "us-east-1",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Use an IAM user or key with **read-only** rights for these listing nodes.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Region is missing`
- **Cause:** `region` is empty and the server has no `AWS_REGION`.
- **Solution:** Set `region`.

#### `AccessDenied` / `InvalidAccessKeyId` / `SignatureDoesNotMatch`
- **Cause:** Wrong keys, or the IAM user / key lacks the permission.
- **Solution:** Check the keys and the policy (see the permission in the configuration section).

#### `getaddrinfo ENOTFOUND` / connection errors with MinIO
- **Cause:** Wrong `endpoint`, or virtual-host URLs not supported.
- **Solution:** Check the endpoint and set `forcePathStyle: true`.

#### `buckets` is empty
- **Cause:** The account has no bucket, or the key can only see some buckets (some services list only the buckets of the key).
- **Solution:** Check in the provider's console.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
