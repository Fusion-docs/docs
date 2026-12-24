---
node_id: "s3-list-files"
title: "S3 List Files"
description: "List the files (objects) of a bucket on Amazon S3 or an S3-compatible service, with an optional path prefix and pagination."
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
  - s3-get-all-folders
  - s3-list-buckets
  - s3-search-buckets
---

<!-- SECTION: overview -->
# S3 List Files

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

List the **files** (objects) of a **bucket** on **Amazon S3** or an **S3-compatible** service, with their size and last change date. Filter by **path prefix** and read large buckets **page by page**.

### Use Cases

- **Processing:** Find new files in a folder and download or process each one.
- **Reports:** Count files or total size in a folder.
- **Clean-up:** Find old files to delete.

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

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `bucketName` | `string` | Yes | Bucket name. |
| `prefix` | `string` | No | Only files whose path starts with this, e.g. `reports/2026/`. |
| `maxKeys` | `number` | No | Files per page, up to 1000 (default 1000). |
| `continuationToken` | `string` | No | `nextContinuationToken` of the previous page, to read the next page. |

Files in sub-folders are included. The key needs `s3:ListBucket` on the bucket.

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
| `success` | `object` | `objects` (list of `{ key, size, lastModified, eTag }`), `isTruncated` (`true` if more pages exist) and `nextContinuationToken`. |
| `error` | `Error` | The AWS SDK error, e.g. `AccessDenied`, `NoSuchBucket`, `Region is missing`. |

### Output Example

```json
{
  "objects": [
    {
      "key": "reports/2026/january.pdf",
      "size": 284113,
      "lastModified": "2026-02-01T08:00:12.000Z",
      "eTag": "\"9b2cf535f27731c974343645a3985328\""
    },
    {
      "key": "reports/2026/february.pdf",
      "size": 301442,
      "lastModified": "2026-03-01T08:00:09.000Z",
      "eTag": "\"5d41402abc4b2a76b9719d911017c592\""
    }
  ],
  "isTruncated": false
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List files in a bucket
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 List Files Node:** Lists the files.
3. **Log Node:** Displays the result.

### Example Configurations

#### Files of a folder

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "bucketName": "my-company-files",
  "prefix": "reports/2026/",
  "maxKeys": 100
}
```

#### Next page

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "bucketName": "my-company-files",
  "continuationToken": "{{ input.nextContinuationToken }}"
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

#### `NoSuchBucket`
- **Cause:** Wrong bucket name, or the bucket is in another region / service.
- **Solution:** Check the name, `region` and `endpoint`.

#### Only 1000 files are returned
- **Cause:** Results are paginated.
- **Solution:** When `isTruncated` is `true`, run again with `continuationToken` = `nextContinuationToken`.

#### Folder names appear as files ending with `/`
- **Cause:** Empty "folders" created in the console are stored as zero-size objects.
- **Solution:** Filter out keys ending with `/`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
