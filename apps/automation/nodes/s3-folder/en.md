---
node_id: "s3-folder"
title: "S3 Compatible - Folder"
description: "List, create and delete folders (prefixes) on Amazon S3 or S3-compatible storage (MinIO, Wasabi, DigitalOcean Spaces…)."
category: "integrations"
subcategory: "storage"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - s3
  - folder
  - prefix
  - minio
related_nodes:
  - s3-file
  - s3-get-all-folders
  - s3-list-files
---

<!-- SECTION: overview -->
# S3 Compatible - Folder

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **folders** on **Amazon S3** or **S3-compatible** storage. S3 has no real folders: a folder is the common start of file paths (a *prefix*, e.g. `reports/2026/`). The node can **list** the sub-folders of a path, **create** an empty folder, and **delete** a folder with **all its files**.

### Use Cases

- **Organisation:** Create a folder per customer or per month.
- **Navigation:** List the sub-folders of a path.
- **Clean-up:** Delete an old folder and everything in it.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

Works with **Amazon S3** and **S3-compatible** services (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2, Backblaze B2…).

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `region` | `string` | No | `AWS_REGION` of the server, else `us-east-1` | Region, e.g. `eu-west-3`. For MinIO any value works; for R2 use `auto`. |
| `accessKeyId` | `string` | No | — | Access key ID. |
| `secretAccessKey` | `string` | No | — | Secret key. |
| `sessionToken` | `string` | No | — | Only for temporary credentials (STS). |
| `profile` | `string` | No | — | Named profile from the AWS credentials file of the Fusion server, used when no access key is set. |
| `endpoint` | `string` | No | — | URL of an S3-compatible service, e.g. `https://s3.wasabisys.com`, `https://fra1.digitaloceanspaces.com`, `http://minio:9000`. Empty for Amazon S3. |
| `forcePathStyle` | `boolean` | No | — | Use `host/bucket/key` URLs. Needed for MinIO and most self-hosted services. |

Without access key or profile, the node uses the credentials of the Fusion server (environment variables, IAM role).

### Parameters

| Parameter | Type | Operation | Required | Default | Description |
|-----------|------|-----------|----------|---------|-------------|
| `operation` | `enum` | all | No | `list` | `list`, `create` or `delete`. |
| `bucketName` | `string` | all | Yes | — | Bucket name. |
| `folderPath` | `string` | all | Yes for create, delete | — | Folder path, e.g. `reports/2026/` (a final `/` is added if missing). For `list`, empty = top level. |
| `delimiter` | `string` | list | No | `/` | Folder separator. |
| `maxKeys` | `number` | list | No | `1000` | Maximum entries per page. |
| `continuationToken` | `string` | list | No | — | `nextContinuationToken` of the previous page. |
| `batchSize` | `number` | delete | No | `1000` | Files deleted per request (max 1000). |

- `list` returns only the **direct** sub-folders (one level).
- `create` adds an empty marker object `folderPath/` so the folder shows in S3 consoles.
- `delete` removes **every file** whose path starts with `folderPath/`, page by page.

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
| `success` | `object` | The result of the operation (see below). |
| `error` | `Error` | The AWS SDK error, or `folderPath is required for create operation` / `... delete operation`. |

#### list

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

#### create

```json
{
  "bucket": "my-company-files",
  "folder": "customers/acme/",
  "result": {
    "$metadata": {
      "httpStatusCode": 200
    },
    "ETag": "\"9b2cf535f27731c974343645a3985328\""
  }
}
```

#### delete

`deleted` is the number of files deleted:

```json
{
  "deleted": 42,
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
title: List folders in a bucket
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 Compatible - Folder Node:** Lists the folders of the bucket.
3. **Log Node:** Displays the result.

### Example Configurations

#### List sub-folders

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "operation": "list",
  "bucketName": "my-company-files",
  "folderPath": "reports/"
}
```

#### Create a folder per customer

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "operation": "create",
  "bucketName": "my-company-files",
  "folderPath": "customers/{{ input.customerId }}/"
}
```

#### Delete a folder and its content

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "operation": "delete",
  "bucketName": "my-company-files",
  "folderPath": "tmp/2025/"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- `delete` removes **all files under the folder** and cannot be undone unless versioning is enabled: double-check `folderPath` (an empty or too short path could match many files).
- Give the key only the permissions the workflow needs (`s3:ListBucket`, `s3:PutObject`, `s3:DeleteObject`).

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `AccessDenied` / `InvalidAccessKeyId` / `SignatureDoesNotMatch`
- **Cause:** Wrong keys, wrong region, or missing permission.
- **Solution:** Check the keys, `region`, and the IAM policy.

#### `NoSuchBucket`
- **Cause:** Wrong bucket name, or the bucket is in another region / service.
- **Solution:** Check `bucketName`, `region` and `endpoint`.

#### `getaddrinfo ENOTFOUND` / connection errors with MinIO
- **Cause:** Wrong `endpoint`, or virtual-host URLs not supported.
- **Solution:** Check the endpoint and set `forcePathStyle: true`.

#### `folders` is empty
- **Cause:** The path has only files, or `folderPath` is wrong (case-sensitive).
- **Solution:** Check the path with **S3 Compatible - File** (`list`).

#### `deleted` is `0`
- **Cause:** No file starts with `folderPath/`.
- **Solution:** Check the path; note that a final `/` is always added.

#### Some files are listed in `errors` after `delete`
- **Cause:** Missing `s3:DeleteObject` permission, or locked objects.
- **Solution:** Read `Code` and `Message` of each error.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-24 | Rewritten: authentication, parameters per operation, output examples, security and troubleshooting, example workflow |
| 1.0.0 | 2026-03-11 | Initial documentation |

<!-- /SECTION: changelog -->
