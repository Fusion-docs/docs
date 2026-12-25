---
node_id: "s3-create-folder"
title: "S3 Create Folder"
description: "Create a folder in a bucket of Amazon S3 or S3-compatible storage (MinIO, Wasabi, DigitalOcean Spaces…)."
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
  - s3-delete-folder
  - s3-get-all-folders
  - s3-upload-file
---

<!-- SECTION: overview -->
# S3 Create Folder

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Create a **folder** in a bucket of **Amazon S3** or an **S3-compatible** service (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2…).

S3 has no real folders: the node creates an empty object whose name ends with `/`, e.g. `reports/2026/`. Consoles and tools show it as a folder.

### Use Cases

- **Structure:** prepare `incoming/`, `processed/` and `archive/` folders.
- **Per customer:** create a folder for each new customer.
- **Per period:** create the folder of the month before an export.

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
| `bucketName` | `string` | Yes | Bucket where the folder is created. It must exist. |
| `folderPath` | `string` | Yes | Folder path, e.g. `reports/2026/`. The final `/` is added if missing. |

Write the path without a leading `/`: `/reports/` would create a folder with an empty name first. Parent folders do not need to exist.

The key needs the `s3:PutObject` permission on the bucket.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.customerId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `bucket` and `folder` (the path created, with the final `/`). |
| `error` | `Error` | The AWS SDK error, e.g. `NoSuchBucket`, `AccessDenied`. |

### Output Example

```json
{
  "bucket": "my-company-files",
  "folder": "reports/2026/"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a folder in S3
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 Create Folder Node:** Creates `reports/2026/` in `my-company-files`.
3. **Log Node:** Displays the result.

Set the region, the keys and the bucket name, then run the workflow.

### Example Configuration

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "bucketName": "my-company-files",
  "folderPath": "reports/2026"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Give the key write access only to the buckets it needs.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Region is missing`
- **Cause:** `region` is empty and the server has no `AWS_REGION`.
- **Solution:** Set `region`.

#### `NoSuchBucket`
- **Cause:** The bucket does not exist.
- **Solution:** Create it with [S3 Create Bucket](/docs/s3-create-bucket).

#### `AccessDenied`
- **Cause:** The key cannot write in the bucket.
- **Solution:** Add `s3:PutObject` to its policy.

#### The folder does not show in the console
- **Cause:** The path started with `/`, or the console view was not refreshed.
- **Solution:** Remove the leading `/` and refresh the view.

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
