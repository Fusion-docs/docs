---
node_id: "google-cloud-storage"
title: "Google Cloud Storage"
description: "Manage the buckets and objects of Google Cloud Storage."
category: "Storage & Files"
subcategory: "Files & Documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google
  - cloud-storage
  - gcs
  - buckets
  - files
related_nodes:
  - aws-s3-upload-file
  - dropbox
  - schedule-trigger
---

<!-- SECTION: header -->
# Google Cloud Storage

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Manage the buckets and objects of Google Cloud Storage.

> ⚠️ **This node was not tested.** A new bucket needs a Google Cloud project with billing enabled, which we did not have. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Cloud Storage** node manages **buckets** (containers) and **objects** (files) in Google Cloud Storage.

### Use Cases

- Store documents and backups
- Move files between workflow steps and the cloud
- List the buckets of a project

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clientId` | `string` | ✅ Yes | — | OAuth 2.0 client ID |
| `clientSecret` | `string` | ✅ Yes | — | OAuth 2.0 client secret |
| `redirectUri` | `string` | ❌ No | `http://localhost` | Redirect address saved in your OAuth client |
| `refreshToken` | `string` | ⚠️ Depends | — | Token used to get new access tokens |
| `accessToken` | `string` | ⚠️ Depends | — | Token used to call the API |

Fill in `refreshToken` or `accessToken`. To get them, follow [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2/web-server) with an account that has the needed permissions.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ❌ No | `listBuckets` | What to do. See the list below |
| `project` | `string` | ⚠️ Depends | — | Google Cloud project ID. Needed to list the buckets |

### Available Operations

| Operation | What it does |
|---|---|
| `listBuckets` | Lists the buckets of a project |
| `getBucket` | Reads one bucket |
| `createBucket` | Creates a bucket |
| `updateBucket` | Changes the settings of a bucket |
| `deleteBucket` | Deletes a bucket |
| `listObjects` | Lists the objects of a bucket |
| `getObject` | Reads the metadata of an object |
| `uploadObject` | Uploads data as an object |
| `downloadObject` | Reads the content of an object |
| `deleteObject` | Deletes an object |
| `copyObject` | Copies an object |
| `updateObjectMetadata` | Changes the metadata of an object |

Other operations show more fields. They are not listed here because they were not checked.

See the [Cloud Storage pricing examples](https://cloud.google.com/storage/pricing-examples) before you create resources.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer from Cloud Storage |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked. Use the **Log** node to see it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List Buckets

```json
{
  "operation": "listBuckets",
  "project": "your-project-id"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the buckets of a project
```

1. Open the node and fill in `clientId`, `clientSecret` and `refreshToken` or `accessToken`.
2. Put your project ID in `project`.
3. Save, start the workflow and fire the **Manual Trigger**.
4. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The request is refused for authentication

**Cause:** A token is missing, expired or revoked, or the account lacks a permission.

**Solution:** Create a new token and check the roles of the account.

#### Access is denied when listing buckets

**Cause:** The account does not have `storage.buckets.list`.

**Solution:** Add this permission. See [listing buckets](https://docs.cloud.google.com/storage/docs/listing-buckets).

#### A bucket cannot be created

**Cause:** Billing is not enabled on the project.

**Solution:** Enable billing, or use an existing bucket.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS S3 Upload File](/docs/aws-s3-upload-file) - Upload a file to Amazon S3
- [Dropbox](/docs/dropbox) - Work with files in Dropbox
- [Schedule Trigger](/docs/schedule-trigger) - Run the workflow at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
