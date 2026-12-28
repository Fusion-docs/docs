---
node_id: "s3-upload-file"
title: "S3 Upload File"
description: "Upload text or a worker-accessible file to S3-compatible storage."
category: "storage-files"
subcategory: "s3-object-storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
related_nodes:
  - s3-download-file
  - s3-bucket
---

<!-- SECTION: overview -->
# S3 Upload File

> **Category:** Storage & Files&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Upload text or a file to an S3-compatible bucket. Use **Body** for content supplied directly, or **File Path** for a file available to the workflow worker.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Field | Required | Description |
|---|---|---|
| Bucket Name | Yes | Existing destination bucket. |
| Key | Yes | Destination object key, including any prefix. |
| Body | One source | Content to upload directly. |
| File Path | One source | Path to a readable file on the workflow worker, not your local computer. For this mode, leave Body empty. |
| Content Type | No | Media type to store with the object, such as `text/plain`. |
| Endpoint, Region | Depends on provider | S3 endpoint URL and signing region. |
| Force Path Style | No | Enable if your provider or endpoint requires path-style bucket addressing. |
| Access Key ID, Secret Access Key | Depends on provider | Credentials with write access to the destination prefix. Use secret references. |
| Session Token, Profile | Depends on provider | Session token for temporary credentials, or the named profile available to the worker. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
|---|---|
| Input | Starts the upload when the preceding node emits an event. |
| Success | Returns the destination bucket and object key, with the provider's upload response. |
| Error | Returns the error when a request or upload fails. |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

**Once → S3 Upload File → S3 Download File → Log**

Once starts the workflow. S3 Upload File writes a text object, S3 Download File reads it back, and Log shows the object key and its Base64-encoded contents.

1. Import the workflow. Set **Bucket Name** to your test bucket and **Key** to the same unused object key on both S3 nodes, such as `examples/fusion-upload.txt`.
2. Set **Endpoint** and **Region** on both nodes. For Backblaze B2 EU Central (cluster 003), use `https://s3.eu-central-003.backblazeb2.com`, region `eu-central-003`, and enable **Force Path Style**.
3. In **Fusion Access → Secrets**, save your access key ID as `S3_TEST_ACCESS_KEY_ID` and your secret access key as `S3_TEST_SECRET_ACCESS_KEY`. In the workflow settings, import both secrets. On both S3 nodes set **Access Key ID** and **Secret Access Key** to the corresponding secret expressions. Grant the credentials write and read access only to the test prefix.
4. On **S3 Upload File**, set **Body** to `Fusion upload round trip.` as text and **Content Type** to `text/plain`. Leave **File Path** blank. On **S3 Download File**, leave **Save To Path** blank.
5. Start the unpublished draft. Log shows the key you chose and the encoded contents. Decoding them gives `Fusion upload round trip.` Stop the draft after the check.

```fusion-workflow
src: example.workflow.json
title: Upload and read back a text object
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

- **Access denied:** Check that both secrets are imported and the key permits the chosen bucket and object prefix.
- **Endpoint or signing error:** Check the provider’s endpoint and region pair.
- **File Path:** Check that the worker, not just your computer, can read the file at that path. A worker path may differ by deployment.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related Nodes

- [S3 Download File](/docs/s3-download-file)
- [S3 Compatible - Bucket](/docs/s3-bucket)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

- **1.0.0**: Initial documentation.

<!-- /SECTION: changelog -->
