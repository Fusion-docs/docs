---
node_id: "aws-s3-copy-object"
title: "AWS S3 Copy File"
description: "Copy a file to another place in Amazon S3, in the same bucket or in another one."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - aws
  - s3
  - copy
  - file
  - storage
related_nodes:
  - aws-s3-file
  - aws-s3-bucket
  - aws-s3-trigger
---

<!-- SECTION: header -->
# AWS S3 Copy File

> **Category:** Storage & Files | **Subcategory:** S3 & Object Storage | **Type:** Action Node

Copy a file inside [Amazon S3](https://aws.amazon.com/s3/), the file storage of AWS.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

AWS makes the copy directly: the file does not pass through Fusion, so a big file is copied quickly. The first file is not changed.

### Key Features

- **Same bucket or another one:** Choose the place of the copy
- **Fast:** The file stays inside AWS
- **All names:** Spaces, accents and other alphabets are accepted

### Use Cases

- Keep a copy before a change
- Move the finished files to an archive
- Use a template to create a new document

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **AWS S3 Copy File** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **AWS S3 Copy File** node. Type your access key and the region.
3. Fill in the place of the file and the place of the copy.
4. Save, start the workflow, then click the **Manual Trigger**.

### Get Your Access Key

1. Sign in to the [AWS console](https://console.aws.amazon.com) and open **IAM**.
2. Open **Users**, create a user, and give it the permissions below.
3. Open the user, then **Security credentials**, and click **Create access key**.
4. Copy the **Access key ID** and the **Secret access key**. AWS shows the secret only once.

Do not use the key of the root account.

### Permissions

| Permission | On |
|------------|----|
| `s3:GetObject` and `s3:ListBucket` | The source bucket |
| `s3:PutObject` | The destination bucket |

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Profile | `profile` | `string` | ❌ No | — | The name of a profile in the AWS credentials file of the Fusion server. Used only when there is no access key |
| Region | `region` | `string` | ❌ No | `us-east-1` | The region of the **destination** bucket, such as `eu-west-3` for Paris |
| Access Key ID | `accessKeyId` | `string` | ❌ No | — | The ID of your access key. Leave it empty to use **Profile** or the AWS account set on the Fusion server |
| Secret Access Key | `secretAccessKey` | `string` | With an access key | — | The secret of the access key |
| Session Token | `sessionToken` | `string` | ❌ No | — | Only for a temporary key, whose ID starts with `ASIA` |
| Source Bucket | `sourceBucket` | `string` | ✅ Yes | — | The bucket of the file to copy |
| Source Key | `sourceKey` | `string` | ✅ Yes | — | The path of the file in this bucket, without `/` at the start: `reports/may.pdf` |
| Destination Bucket | `destinationBucket` | `string` | ✅ Yes | — | The bucket of the copy. It can be the same |
| Destination Key | `destinationKey` | `string` | ✅ Yes | — | The complete path of the copy, with the file name: `archive/may.pdf` |

### Good to Know

- If a file already exists at the destination, it is replaced.
- The folders of the path do not need to exist.
- The maximum size of a file is 5 GB.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The file was copied |
| `error` | `Error` | The file does not exist, or AWS refused the copy |

### Output Structure

```json
{
  "status": "copied",
  "result": {
    "CopyObjectResult": {
      "ETag": "\"5c6de26dd0e79058fedaa12c58d74a3f\"",
      "LastModified": "2026-12-23T10:15:00.000Z"
    },
    "$metadata": { "httpStatusCode": 200, "requestId": "uGWAwtAL…", "attempts": 1 }
  }
}
```

| Field | Description |
|-------|-------------|
| `status` | `copied` when the copy is done |
| `result.CopyObjectResult.LastModified` | The date of the copy |
| `result.CopyObjectResult.ETag` | The print of the content. It changes when the content changes |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Copy a Report to an Archive

| Field | Value |
|-------|-------|
| Region | `eu-west-3` |
| Source Bucket | `my-company-files-2026` |
| Source Key | `reports/may.pdf` |
| Destination Bucket | `my-company-archive` |
| Destination Key | `2026/may.pdf` |

---

### Example: Add the Date to the Name

1. Add a **Function** node before **AWS S3 Copy File** with this code:

```javascript
const day = new Date().toISOString().slice(0, 10);
return { copy: `archive/may-${day}.pdf` };
```

2. In **AWS S3 Copy File**, click **Expression** next to **Destination Key**, open **Function**, then `success`, and choose `copy`.

The copy is named `archive/may-2026-12-23.pdf`.

---

### Example: Move a File

1. Copy the file with this node.
2. Add an **AWS S3 - File** node, choose `delete` and type the source bucket and key.

The first file is deleted only when the copy is done.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Copy a file in S3
```

Start the workflow, then click the **Manual Trigger**. The result appears in the **Log** node. Type your own access key, buckets and paths first.

### Common Patterns

- **Archive:** AWS S3 Trigger → AWS S3 Copy File
- **Move:** AWS S3 Copy File → AWS S3 - File (delete)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The file is not found but it exists

**Cause:** The path starts with `/`, or a capital letter is different.

**Solution:** Copy the **Key** from the page of the file in the AWS console.

#### AWS asks for another endpoint

**Cause:** **Region** is not the one of the destination bucket.

**Solution:** Type the region of the destination bucket.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `sourceBucket: String is required` | A required field is empty. The same message exists for the other three | Fill in the field |
| `The specified key does not exist.` | No file has this path in the source bucket | Check **Source Key** |
| `The specified bucket does not exist` | One of the two buckets does not exist | Check the names with **AWS S3 - Bucket** |
| `Access Denied` | A permission is missing on one of the two buckets | Check the permissions above |
| `The AWS Access Key Id you provided does not exist in our records.` | **Access Key ID** is wrong or was deleted | Copy the key again, or create a new one |
| `The request signature we calculated does not match the signature you provided. …` | **Secret Access Key** is wrong | Copy the secret again, without spaces |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS S3 - File](/docs/aws-s3-file) - Upload, download and delete files
- [AWS S3 - Bucket](/docs/aws-s3-bucket) - Manage the buckets
- [AWS S3 Trigger](/docs/aws-s3-trigger) - Start when a file arrives

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
