---
node_id: "s3-get-all-folders"
title: "S3 Get Folders"
description: "List the folders (prefixes) directly under a path in a bucket on Amazon S3 or an S3-compatible service."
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
  - s3-list-files
  - s3-list-buckets
  - s3-folder
---

<!-- SECTION: overview -->
# S3 Get Folders

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

List the **folders** directly under a path in a **bucket** on **Amazon S3** or an **S3-compatible** service. S3 has no real folders: the node groups object keys by the `/` separator, like a file explorer, and returns one level at a time.

### Use Cases

- **Navigation:** Show the sub-folders of a path, e.g. one folder per customer.
- **Loops:** Run a step for each folder, e.g. one report per month folder.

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

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `bucketName` | `string` | Yes | — | Bucket name. |
| `folderPath` | `string` | No | — | Parent folder, e.g. `reports/` (a final `/` is added if missing). Empty = top level of the bucket. |
| `delimiter` | `string` | No | `/` | Folder separator. |
| `maxKeys` | `number` | No | `1000` | Maximum entries per page. |
| `continuationToken` | `string` | No | — | `nextContinuationToken` of the previous page. |

Only **direct** sub-folders are returned (one level). The key needs `s3:ListBucket` on the bucket.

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
| `success` | `object` | `folders` (list of `{ prefix }`), `isTruncated` and `nextContinuationToken`. |
| `error` | `Error` | The AWS SDK error, e.g. `AccessDenied`, `NoSuchBucket`, `Region is missing`. |

### Output Example

```json
{
  "folders": [
    {
      "prefix": "reports/2025/"
    },
    {
      "prefix": "reports/2026/"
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
title: List folders in a bucket
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 Get Folders Node:** Lists the folders.
3. **Log Node:** Displays the result.

### Example Configurations

#### Sub-folders of reports/

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "bucketName": "my-company-files",
  "folderPath": "reports/"
}
```

#### Top-level folders

```json
{
  "region": "eu-west-3",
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

#### `folders` is empty
- **Cause:** The path has only files (no sub-folders), or `folderPath` is wrong (it is case-sensitive).
- **Solution:** Check the path with **S3 List Files**.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
