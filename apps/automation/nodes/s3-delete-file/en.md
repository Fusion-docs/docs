---
node_id: "s3-delete-file"
title: "S3 Delete Files"
description: "Delete one or more files from a bucket of Amazon S3 or S3-compatible storage (MinIO, Wasabi, DigitalOcean Spaces…)."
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
  - s3-list-files
  - s3-delete-bucket
  - s3-copy-file
---

<!-- SECTION: overview -->
# S3 Delete Files

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Delete **one or more files** (objects) from a bucket of **Amazon S3** or an **S3-compatible** service (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2…), in one request.

### Use Cases

- **Clean-up:** delete old exports or temporary files.
- **Move:** delete the source after [S3 Copy File](/docs/s3-copy-file).
- **Before deleting a bucket:** empty it, then use [S3 Delete Bucket](/docs/s3-delete-bucket).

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
| `bucketName` | `string` | Yes | Bucket of the files. |
| `keys` | `string[]` | Yes | Paths of the files to delete, e.g. `["reports/old.pdf", "tmp/data.csv"]`. At least one, at most 1,000. |

Write each full path, without a leading `/`. A folder path such as `reports/` deletes only the folder marker, not the files inside.

The key needs the `s3:DeleteObject` permission.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `deleted`: list of `{ Key }` deleted. `errors`: list of `{ Key, Code, Message }` for the files S3 could not delete. |
| `error` | `Error` | The AWS SDK error when the whole request fails, e.g. `NoSuchBucket`, `AccessDenied`. |

> A file that fails alone (e.g. no permission on it) does not trigger `error`: it is listed in `errors` on the `success` output. Check `errors` after the node.

S3 also lists in `deleted` a path that did not exist: the request is idempotent.

### Output Example

```json
{
  "deleted": [
    { "Key": "reports/old.pdf" },
    { "Key": "tmp/data.csv" }
  ],
  "errors": []
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Delete files from S3
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 Delete Files Node:** Deletes `reports/old.pdf` and `tmp/data.csv` from `my-company-files`.
3. **Log Node:** Displays `deleted` and `errors`.

### Common Patterns

- **List Files → Delete Files**: delete the files found under a prefix
- **Copy File → Delete Files**: move a file

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Deleted files cannot be recovered, unless versioning is on for the bucket. Check the paths before running.

- Store the keys in Fusion's **Secrets** vault.
- Give `s3:DeleteObject` only on the buckets or prefixes that need it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `errors` is not empty
- **Cause:** S3 refused some files, e.g. `AccessDenied` on one prefix.
- **Solution:** Read `Code` and `Message` for each file.

#### The files are still there
- **Cause:** Wrong path (case matters), or a folder path was given.
- **Solution:** Get the exact paths with [S3 List Files](/docs/s3-list-files).

#### `NoSuchBucket` / `AccessDenied`
- **Cause:** Wrong bucket name, or the key lacks the permission.
- **Solution:** Check the name and the key's policy.

#### `MalformedXML`
- **Cause:** More than 1,000 paths in `keys`.
- **Solution:** Split the list into several runs.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [S3 List Files](/docs/s3-list-files) - List the files of a bucket
- [S3 Copy File](/docs/s3-copy-file) - Copy a file
- [S3 Delete Bucket](/docs/s3-delete-bucket) - Delete an empty bucket

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial documentation |

<!-- /SECTION: changelog -->
