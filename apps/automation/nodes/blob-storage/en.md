---
node_id: "blob-storage"
title: "Azure Blob Storage"
description: "Upload, download, list, copy, move and delete files in Azure Blob Storage, and manage containers."
category: "Storage & Files"
subcategory: "Files & Documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - azure
  - blob
  - storage
  - files
  - sas
related_nodes:
  - azure-stack
  - cosmos-query
  - aws-s3-file
---

<!-- SECTION: header -->
# Azure Blob Storage

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Work with files (*blobs*) and containers in an Azure storage account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

One node covers all the common Blob Storage actions. Choose an `operation`, then fill in the fields it needs.

### Use Cases

- Store a generated report
- Share a file with a link that expires
- Archive files by moving them to another container

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | Yes | `upload` | Action to run. See *Operations* |
| `connectionString` | `string` | Yes | — | Connection string of the storage account |
| `containerName` | `string` | Yes | — | Name of the container |
| `blobName` | `string` | Conditional | — | Path of the blob, e.g. `reports/2026/sales.pdf` |
| `contentType` | `string` | No | `application/octet-stream` | MIME type of the uploaded blob |
| `sourceBlobName` | `string` | Conditional | — | Blob to copy or move |
| `destinationBlobName` | `string` | Conditional | — | New path of the blob |
| `destinationContainerName` | `string` | No | — | Container to copy or move into. Leave empty for the same container |
| `metadata` | `object` | Conditional | — | Key and value pairs to set on the blob |
| `tags` | `object` | Conditional | — | Index tags to set, e.g. `project: alpha` |
| `sasExpiryHours` | `number` | No | `24` | How long the link works, from `1` to `8760` hours |
| `sasPermissions` | `string` | No | `r` | What the link allows, e.g. `r` (read) or `rw` (read and write) |
| `containerPublicAccess` | `enum` | No | `None` | `None`, `Blob` or `Container` |

### Operations

| Operation | What it does | Main fields |
|-----------|--------------|-------------|
| `upload` | Upload the incoming data | `blobName`, `contentType` |
| `download` | Read a blob | `blobName` |
| `list` | List the blobs of a container | — |
| `delete` | Delete a blob | `blobName` |
| `copy`, `move` | Copy or move a blob | `sourceBlobName`, `destinationBlobName` |
| `getProperties` | Read the details of a blob | `blobName` |
| `setMetadata` | Set metadata on a blob | `blobName`, `metadata` |
| `setTags` | Set index tags on a blob | `blobName`, `tags` |
| `generateSasUrl` | Create a temporary link | `blobName`, `sasExpiryHours`, `sasPermissions` |
| `listContainers` | List the containers | — |
| `createContainer` | Create a container | `containerPublicAccess` |
| `deleteContainer` | Delete a container and its blobs | — |
| `getContainerProperties` | Read the details of a container | — |

### Connection String

In the Azure portal, open the storage account and go to **Access keys**. Copy a connection string and store it as a secret.

> A connection string gives full access to the storage account. Never commit it in a workflow file.

### Public Access

| Value | Meaning |
|-------|---------|
| `None` | Private |
| `Blob` | Anyone with the link can read a blob |
| `Container` | Anyone can also list the blobs |

Keep `None` unless the files are meant to be public.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Data to upload with `upload`. Starts the node for the other operations |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | Result of the operation |
| `error` | `Error` | The request failed |

The result depends on the operation. Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Upload a File

```json
{
  "operation": "upload",
  "connectionString": "{{secrets.azureStorageConnection}}",
  "containerName": "reports",
  "blobName": "2026/sales.pdf",
  "contentType": "application/pdf"
}
```

### Create a Link Valid for One Hour

```json
{
  "operation": "generateSasUrl",
  "connectionString": "{{secrets.azureStorageConnection}}",
  "containerName": "reports",
  "blobName": "2026/sales.pdf",
  "sasExpiryHours": 1,
  "sasPermissions": "r"
}
```

### Move a File to an Archive

```json
{
  "operation": "move",
  "connectionString": "{{secrets.azureStorageConnection}}",
  "containerName": "reports",
  "sourceBlobName": "2025/sales.pdf",
  "destinationContainerName": "archive",
  "destinationBlobName": "2025/sales.pdf"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the blobs of a container
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### Authentication fails

Copy the connection string again from **Access keys**. It changes when the key is renewed.

#### The container or blob is not found

Check the names. Blob names are case-sensitive and include the folders, e.g. `2026/sales.pdf`.

#### The container cannot be created

Container names use 3 to 63 lowercase letters, numbers and hyphens. Public access can also be blocked in the storage account settings.

#### The link does not work

It may have expired, or `sasPermissions` does not allow the action.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS S3 - File](/docs/aws-s3-file) - Do the same with Amazon S3
- [Cosmos Query](/docs/cosmos-query) - Read data from Azure Cosmos DB
- [Azure Blob Storage documentation](https://learn.microsoft.com/azure/storage/blobs/) - Official reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
