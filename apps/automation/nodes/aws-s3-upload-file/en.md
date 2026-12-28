---
node_id: "aws-s3-upload-file"
title: "AWS S3 Upload File"
description: "Upload a file or a text to an Amazon S3 bucket."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - aws
  - s3
  - upload
  - files
  - storage
related_nodes:
  - google-cloud-storage
  - aws-textract
---

<!-- SECTION: header -->
# AWS S3 Upload File

> **Category:** Storage & Files | **Subcategory:** S3 & Object Storage | **Type:** Action Node

Upload a file or a text to an Amazon S3 bucket.

> ⚠️ **This node was not tested.** We had no AWS account for this test. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS S3 Upload File** node stores a content as an **object** in an S3 **bucket**. The object is identified by the bucket name and its `key` (path and file name).

### Use Cases

- Save a report made by a workflow
- Keep the files received by a workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `profile` | `string` | ❌ No | — | Named AWS profile, if the server has one |
| `region` | `string` | ❌ No | — | Region of the bucket |
| `accessKeyId` | `string` | ❌ No | — | AWS access key ID |
| `secretAccessKey` | `string` | ❌ No | — | AWS secret access key |
| `sessionToken` | `string` | ❌ No | — | Token of temporary credentials |

The user or role needs the `s3:PutObject` permission.

> ⚠️ Keep your keys private. Never use the keys of the root account, and remove them before you export or share the workflow.

### File

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `bucketName` | `string` | ✅ Yes | — | Existing bucket |
| `key` | `string` | ✅ Yes | — | Path and name of the object |
| `body` | `string` | ⚠️ Depends | — | Content to upload |
| `filePath` | `string` | ⚠️ Depends | — | Path of a file that the Fusion server can read, not a file of your computer |
| `contentType` | `string` | ❌ No | — | Type of the content, e.g. `text/plain` |

Fill in `body` or `filePath`.

> ⚠️ If an object with the same `key` exists, it can be replaced.

See [PutObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html) and [S3 pricing](https://aws.amazon.com/s3/pricing/).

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
| `success` | `object` | The result of the upload |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked in Fusion. Use the **Log** node to see it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Upload a Text

```json
{
  "region": "us-east-1",
  "bucketName": "your-test-bucket",
  "key": "fusion-tests/hello.txt",
  "body": "Hello from Fusion Automation!",
  "contentType": "text/plain"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Upload a text file to S3
```

1. Open the node and fill in your keys, `region` and `bucketName`.
2. Choose a `key` that is not used yet.
3. Save, start the workflow and fire the **Manual Trigger**.
4. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Access is denied

**Cause:** The keys are wrong or expired, or a permission is missing.

**Solution:** Check the keys and the IAM policy.

#### The resource is not found

**Cause:** The name or the region is wrong.

**Solution:** Use the region of the resource.

#### Nothing to upload

**Cause:** `body` is empty and `filePath` cannot be read.

**Solution:** Fill in `body`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Cloud Storage](/docs/google-cloud-storage) - Store files in Google Cloud
- [AWS Textract](/docs/aws-textract) - Read the text of a document stored in S3

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
