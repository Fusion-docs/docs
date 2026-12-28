---
node_id: "s3-download-file"
title: "S3 Download File"
description: "Read an object from S3-compatible storage as Base64 or save it to a worker file."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - s3
  - storage
  - file
related_nodes:
  - s3-upload-file
  - s3-list-files
---

<!-- SECTION: header -->
# S3 Download File

> **Category:** Storage & Files | **Subcategory:** S3 & Object Storage | **Type:** Action Node

Download an object by its exact key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Without **Save To Path**, the node returns the file contents in Base64. With a writable **Save To Path**, it writes the bytes to the workflow worker and returns the path. It does not save files to the computer where you open the editor.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Description |
|---|---|---|
| Bucket Name | Yes | Existing bucket containing the object. |
| Key | Yes | Exact object key, including its prefix. |
| Save To Path | No | Writable file path on the workflow worker. Leave blank for Base64 output. |
| Endpoint, Region | Depends on provider | S3-compatible endpoint URL and its signing region. |
| Force Path Style | No | Enable when your endpoint requires path-style addressing. |
| Access Key ID, Secret Access Key | Depends on provider | Use scoped read credentials as secret references. |
| Session Token, Profile | Depends on provider | Session token for temporary credentials, or named profile available to the worker. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
|---|---|
| Input | Starts the download when the preceding node emits an event. |
| Success | Returns `bucket`, `key`, and either `contentBase64` or `savedTo`. |
| Error | Returns the storage or filesystem error. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

Leave **Save To Path** blank to send the encoded contents to another node. To pass the download to a file-based node in the same worker, set **Save To Path** to a supported writable path and use the returned `savedTo` value.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

**Once → S3 Download File → Log**

1. Put a small text file you can recognize in your own S3-compatible test bucket. Replace **Bucket Name** and **Key** with the bucket and the file’s exact key.
2. Set **Endpoint**, **Region**, and **Force Path Style** for your provider. For Backblaze B2 EU Central (cluster 003), use `https://s3.eu-central-003.backblazeb2.com` and `eu-central-003`, with **Force Path Style** enabled.
3. In **Fusion Access → Secrets**, save your scoped credentials as `S3_TEST_ACCESS_KEY_ID` and `S3_TEST_SECRET_ACCESS_KEY`. Import both names in the workflow’s **Secrets** settings and use their secret expressions in **Access Key ID** and **Secret Access Key**. The key needs read access to the object.
4. With **Save To Path** blank, start the unpublished draft. Log shows the requested key and the Base64 contents. Decode the value and compare it to your source file, then stop the draft.

```fusion-workflow
src: example.workflow.json
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

- **Key not found:** Check the exact key, including case and folder prefix.
- **Access denied:** Verify that the two secrets are imported and grant read access.
- **Cannot save the file:** Use an existing writable directory on the worker. Otherwise, leave **Save To Path** blank and use the Base64 output.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related Nodes

- [S3 Upload File](/docs/s3-upload-file)
- [S3 List Files](/docs/s3-list-files)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0**: Initial documentation.

<!-- /SECTION: changelog -->
