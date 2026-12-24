---
node_id: "aws-s3-create-bucket"
title: "AWS S3 Create Bucket"
description: "Create a bucket, the main folder that holds files in Amazon S3."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - aws
  - s3
  - bucket
  - storage
related_nodes:
  - aws-s3-bucket
  - aws-s3-copy-object
  - aws-s3-file
---

<!-- SECTION: header -->
# AWS S3 Create Bucket

> **Category:** Storage & Files | **Subcategory:** S3 & Object Storage | **Type:** Action Node

Create a new bucket in [Amazon S3](https://aws.amazon.com/s3/), the file storage of AWS.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

In S3, each file is inside a bucket. A bucket has a unique name and is stored in one region of the world. A new bucket is private.

### Key Features

- **Any region:** Choose where the files are stored
- **Three ways to sign in:** An access key, a profile or the account of the server

### Use Cases

- Prepare a bucket for a new customer or project
- Create a bucket for the backups

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **AWS S3 Create Bucket** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **AWS S3 Create Bucket** node. Type a name in **Bucket Name**, a **Region** and your access key.
3. Save, start the workflow, then click the **Manual Trigger**.

### Get Your Access Key

1. Sign in to the [AWS console](https://console.aws.amazon.com) and open **IAM**.
2. Open **Users**, create a user, and give it the permissions below.
3. Open the user, then **Security credentials**, and click **Create access key**.
4. Copy the **Access key ID** and the **Secret access key**. AWS shows the secret only once.

Do not use the key of the root account.

### Permissions

The user needs `s3:CreateBucket`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Bucket Name | `bucketName` | `string` | ✅ Yes | — | The name of the new bucket: see the rules below |
| Region | `region` | `string` | ❌ No | `us-east-1` | Where the bucket is stored, such as `eu-west-3` for Paris. It cannot be changed later |
| Profile | `profile` | `string` | ❌ No | — | The name of a profile in the AWS credentials file of the Fusion server. Used only when there is no access key |
| Access Key ID | `accessKeyId` | `string` | ❌ No | — | The ID of your access key. Leave it empty to use **Profile** or the AWS account set on the Fusion server |
| Secret Access Key | `secretAccessKey` | `string` | With an access key | — | The secret of the access key |
| Session Token | `sessionToken` | `string` | ❌ No | — | Only for a temporary key, whose ID starts with `ASIA` |

### Rules for the Name

- from 3 to 63 characters
- only small letters, numbers, hyphens and points
- starts and ends with a letter or a number
- not used by anyone else in the world: `my-company-files-2026` is safer than `files`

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
| `success` | `object` | The bucket was created |
| `error` | `Error` | AWS refused the bucket |

### Output Structure

```json
{
  "status": "created",
  "bucket": "my-company-files-2026",
  "result": {
    "Location": "http://my-company-files-2026.s3.amazonaws.com/",
    "$metadata": { "httpStatusCode": 200, "requestId": "eNdcwAxM…", "attempts": 1 }
  }
}
```

| Field | Description |
|-------|-------------|
| `bucket` | The name, to use in the next nodes |
| `result.Location` | The address of the bucket in S3 |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Bucket in Paris

| Field | Value |
|-------|-------|
| Bucket Name | `my-company-files-2026` |
| Region | `eu-west-3` |

---

### Example: One Bucket for Each Customer

The previous step returns `{ "customer": "Atlas Media" }`.

1. Add a **Function** node. It changes the name to small letters and hyphens:

```javascript
const name = input.customer.toLowerCase().replace(/[^a-z0-9]+/g, "-");
return { bucket: `my-company-${name}` };
```

2. In **AWS S3 Create Bucket**, click **Expression** next to **Bucket Name**, open **Function**, then `success`, and choose `bucket`.

The bucket is named `my-company-atlas-media`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create an S3 bucket
```

Start the workflow, then click the **Manual Trigger**. The name of the bucket appears in the **Log** node. Type your own access key and bucket name first.

### Common Patterns

- **New customer:** Webhook Trigger → AWS S3 Create Bucket → AWS S3 - File (upload a first file)
- **Copy of a file:** AWS S3 Create Bucket → AWS S3 Copy File

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The name is refused but you do not have this bucket

**Cause:** Another AWS customer already uses this name.

**Solution:** Add the name of your company or a number.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `bucketName is required` | **Bucket Name** is empty | Type a name |
| `The requested bucket name is not available. …` | The name is used by someone else | Choose another name |
| `Your previous request to create the named bucket succeeded and you already own it.` | You already have this bucket | Use it, or choose another name |
| `The specified bucket is not valid.` | The name does not follow the rules | Check **Rules for the Name** |
| `The specified location-constraint is not valid` | **Region** does not exist | Use a code such as `eu-west-3` |
| `Access Denied` | The user cannot create buckets | Add the `s3:CreateBucket` permission |
| `The AWS Access Key Id you provided does not exist in our records.` | **Access Key ID** is wrong or was deleted | Copy the key again, or create a new one |
| `The request signature we calculated does not match the signature you provided. …` | **Secret Access Key** is wrong | Copy the secret again, without spaces |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS S3 - Bucket](/docs/aws-s3-bucket) - List, read and delete buckets too
- [AWS S3 Copy File](/docs/aws-s3-copy-object) - Copy a file to another bucket
- [AWS S3 - File](/docs/aws-s3-file) - Upload and download files

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
