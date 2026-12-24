---
node_id: "s3-file"
title: "S3 Compatible - File"
description: "Upload, download, delete, list and copy files on Amazon S3 or S3-compatible storage (MinIO, Wasabi, DigitalOcean Spaces…)."
category: "integrations"
subcategory: "storage"
version: "1.1.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - integration
  - s3
  - file
  - minio
  - spaces
related_nodes:
  - s3-folder
  - s3-list-files
  - s3-list-buckets
---

<!-- SECTION: overview -->
# S3 Compatible - File

> **Category:** Storage Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **files** (objects) on **Amazon S3** or **S3-compatible** storage (MinIO, Wasabi, DigitalOcean Spaces, Cloudflare R2…): **upload**, **download**, **delete** several files at once, **list** files with pagination, and **copy** a file to another place or bucket.

### Use Cases

- **Reports:** Upload a generated PDF or CSV to a bucket.
- **Processing:** Download a file, process it in the workflow, and upload the result.
- **Archiving:** Copy files to an archive bucket, then delete the originals.
- **Monitoring:** List new files in a folder.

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

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | No | `upload` (default), `download`, `delete`, `list` or `copy`. |
| `bucketName` | `string` | upload, download, delete, list | Yes | Bucket name. |
| `key` | `string` | upload, download | Yes | Path of the file in the bucket, e.g. `reports/2026/sales.pdf`. |
| `filePath` | `string` | upload | One of `filePath` / `body` | Path of a file **on the Fusion server** to upload. |
| `body` | `any` | upload | One of `filePath` / `body` | Content to upload. A string made only of base64 characters is **decoded as base64** (see Troubleshooting). |
| `contentType` | `string` | upload | No | MIME type, e.g. `application/pdf`, `text/csv`. |
| `saveToPath` | `string` | download | No | Save the file to this path **on the Fusion server** instead of returning it. |
| `prefix` | `string` | list | No | Only files whose path starts with this, e.g. `reports/2026/`. |
| `maxKeys` | `number` | list | No | Files per page, up to 1000. |
| `continuationToken` | `string` | list | No | `nextContinuationToken` of the previous page. |
| `keys` | `array` | delete | Yes | Paths of the files to delete (up to 1000), e.g. `["reports/old.pdf"]`. |
| `sourceBucket` / `sourceKey` | `string` | copy | Yes | File to copy. |
| `destinationBucket` / `destinationKey` | `string` | copy | Yes | Where to copy it. |

Needed permissions: `s3:PutObject` (upload, copy destination), `s3:GetObject` (download, copy source), `s3:DeleteObject`, `s3:ListBucket`.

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
| `error` | `Error` | The AWS SDK error, e.g. `NoSuchKey`, `AccessDenied`, or `Either filePath or body must be provided for upload`. |

#### upload

```json
{
  "bucket": "my-company-files",
  "key": "reports/2026/sales.csv",
  "result": {
    "$metadata": {
      "httpStatusCode": 200
    },
    "ETag": "\"9b2cf535f27731c974343645a3985328\""
  }
}
```

#### download

Without `saveToPath`, the content is returned in base64:

```json
{
  "bucket": "my-company-files",
  "key": "reports/2026/sales.csv",
  "contentBase64": "bW9udGgsYW1vdW50CmphbnVhcnksMTIwMDAK"
}
```

With `saveToPath`:

```json
{
  "bucket": "my-company-files",
  "key": "reports/2026/sales.csv",
  "savedTo": "/data/sales.csv"
}
```

#### delete

```json
{
  "deleted": [
    {
      "Key": "reports/old.pdf"
    }
  ],
  "errors": []
}
```

#### list

```json
{
  "objects": [
    {
      "key": "reports/2026/january.pdf",
      "size": 284113,
      "lastModified": "2026-02-01T08:00:12.000Z",
      "eTag": "\"9b2cf535f27731c974343645a3985328\"",
      "storageClass": "STANDARD"
    }
  ],
  "isTruncated": false
}
```

#### copy

```json
{
  "sourceBucket": "my-company-files",
  "sourceKey": "reports/2026/sales.csv",
  "destinationBucket": "archive",
  "destinationKey": "2026/sales.csv",
  "result": {
    "$metadata": {
      "httpStatusCode": 200
    },
    "CopyObjectResult": {
      "ETag": "\"9b2cf535f27731c974343645a3985328\"",
      "LastModified": "2026-12-24T17:30:00.000Z"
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
title: List files in a bucket
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **S3 Compatible - File Node:** Lists the files of the bucket.
3. **Log Node:** Displays the result.

### Example Configurations

#### List files of a folder

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "operation": "list",
  "bucketName": "my-company-files",
  "prefix": "reports/2026/",
  "maxKeys": 100
}
```

#### Upload base64 content from a previous node

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "operation": "upload",
  "bucketName": "my-company-files",
  "key": "reports/2026/sales.pdf",
  "body": "{{ input.pdfBase64 }}",
  "contentType": "application/pdf"
}
```

#### Download a file

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "operation": "download",
  "bucketName": "my-company-files",
  "key": "reports/2026/sales.pdf"
}
```

#### Copy to an archive bucket

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "operation": "copy",
  "sourceBucket": "my-company-files",
  "sourceKey": "reports/2026/sales.pdf",
  "destinationBucket": "archive",
  "destinationKey": "2026/sales.pdf"
}
```

#### Delete files

```json
{
  "region": "eu-west-3",
  "accessKeyId": "{{ secrets.S3_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.S3_SECRET_ACCESS_KEY }}",
  "operation": "delete",
  "bucketName": "my-company-files",
  "keys": [
    "reports/old-1.pdf",
    "reports/old-2.pdf"
  ]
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
  "operation": "list",
  "bucketName": "uploads"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Give the key only the permissions the workflow needs, and limit it to the buckets it uses.
- `filePath` and `saveToPath` read and write files **on the Fusion server**: only use paths you control.
- `delete` cannot be undone unless versioning is enabled on the bucket.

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

#### An uploaded text file is unreadable
- **Cause:** `body` is a string made only of letters, digits, `+`, `/` and `=` (e.g. `hello` or `ID12345`), so the node decodes it as base64.
- **Solution:** Send text in base64 yourself (e.g. `aGVsbG8=` for `hello`), or upload from `filePath`.

#### `NoSuchKey` on download or copy
- **Cause:** Wrong `key` / `sourceKey` (paths are case-sensitive).
- **Solution:** Check the path with `list`.

#### Copy fails for files with spaces or special characters
- **Cause:** The source path is sent without URL encoding.
- **Solution:** Rename the file without special characters, or copy with a download + upload.

#### `delete` returns items in `errors`
- **Cause:** Missing `s3:DeleteObject` permission, or the object is locked.
- **Solution:** Read `Code` and `Message` in each error.

#### The workflow is slow or uses much memory on download
- **Cause:** Without `saveToPath`, the whole file is loaded and returned in base64.
- **Solution:** Use `saveToPath` for large files.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-12-24 | Rewritten: authentication, parameters per operation, output examples, security and troubleshooting, example workflow |
| 1.0.0 | 2026-03-11 | Initial documentation |

<!-- /SECTION: changelog -->
