---
node_id: "s3-delete-folder"
title: "S3 Delete Folder"
description: "Delete objects under a folder prefix in an S3-compatible bucket."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - s3
  - storage
  - folder
  - delete
related_nodes:
  - s3-list-files
  - s3-download-file
---

<!-- SECTION: header -->
# S3 Delete Folder

> **Category:** Storage & Files | **Subcategory:** S3 & Object Storage | **Type:** Action Node

Delete the current objects under a folder prefix in S3-compatible storage.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

S3 folders are key prefixes, not separate directories. The node lists objects under the configured prefix and sends batched delete requests. Nested keys under that prefix are included. A versioned provider can create delete markers rather than erase previous versions.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Description |
|---|---|---|
| Bucket Name | Yes | Name of the existing destination bucket. |
| Folder Path | Yes | The disposable key prefix to delete. Include the trailing slash, for example `examples/cleanup/`. |
| Batch Size | No | Number of objects per delete request. The default shown in Fusion is 1000; the test example uses 1. |
| Endpoint, Region | Depends on provider | S3-compatible endpoint URL and corresponding signing region. |
| Force Path Style | No | Path-style addressing for providers that require it. |
| Access Key ID, Secret Access Key | Depends on provider | Credentials with list and delete permissions on the test prefix. |
| Profile, Session Token | Depends on provider | Named worker profile or temporary-credential session token, when applicable. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
|---|---|
| Input | Starts the deletion when the preceding node emits an event. |
| Success | The delete result, including the deleted keys. An already empty prefix returns an empty list. |
| Error | The error returned by the node or storage provider. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

A prefix `examples/cleanup/` can include `examples/cleanup/first.txt` and `examples/cleanup/nested/second.txt`. Neither is in the sibling prefix `examples/cleanup-keep/`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

**Once → S3 Delete Folder → Log**

1. Use your own disposable test bucket. Add two sample objects under a dedicated prefix and one under a sibling prefix. Record their exact keys.
2. Set **Bucket Name** to your test bucket and **Folder Path** to the dedicated prefix, including its final slash. Confirm the prefix before starting. Never use a whole-bucket or production prefix.
3. Set **Endpoint**, **Region**, and **Force Path Style** for your provider. For Backblaze B2 EU Central (cluster 003), use `https://s3.eu-central-003.backblazeb2.com` and `eu-central-003`, with **Force Path Style** enabled. Set **Batch Size** to `1` for this example.
4. In **Fusion Access → Secrets**, save scoped credentials as `S3_TEST_ACCESS_KEY_ID` and `S3_TEST_SECRET_ACCESS_KEY`. Import both names into the workflow and use their secret expressions in **Access Key ID** and **Secret Access Key**. The key must allow listing and deletion under the chosen test prefix.
5. Run the unpublished draft. Log should report the two target keys. Verify both keys are no longer readable and the sibling key still is. Stop the draft.

```fusion-workflow
src: example.workflow.json
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

- **Nothing deleted:** Confirm the bucket, path and trailing slash, and check the object keys.
- **Access denied:** The key must allow listing as well as deletion on the chosen prefix.
- **Versions still visible:** Check whether your provider placed a delete marker. This operation is not a version purge.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related Nodes

- [S3 list files](/docs/s3-list-files)
- [S3 Download File](/docs/s3-download-file)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0**: Initial documentation.

<!-- /SECTION: changelog -->
