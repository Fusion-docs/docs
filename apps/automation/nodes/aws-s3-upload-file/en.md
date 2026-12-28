---
node_id: "aws-s3-upload-file"
title: "AWS S3 Upload File node"
description: "The AWS S3 Upload File node uploads content to an Amazon Simple Storage Service (S3) bucket."
category: "Storage & Files"
subcategory: "S3 & Object Storage"
language: "en"
---

# AWS S3 Upload File node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The AWS S3 Upload File node uploads content to an Amazon Simple Storage Service (S3) bucket. S3 stores data as objects identified by a bucket and object key. The node exposes AWS credentials, region, object destination, content body or file path, and content type.

| Property | Value |
|---|---|
| Package | aws |
| Node ID | aws-s3-upload-file |
| Documentation status | Partially complete — AWS account access and live validation pending |

### Purpose

Store files or generated workflow content in a private S3 bucket for later retrieval or downstream processing. The underlying AWS upload permission for a general-purpose bucket is s3:PutObject. See the official [PutObject API reference](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html). The exact Fusion implementation and output are not confirmed.

### Use cases

- Upload generated reports or exported workflow data.
- Store files received from an upstream workflow step.
- Archive small test artifacts in a controlled storage prefix.

### Billing considerations

S3 charges according to storage usage, request type and applicable transfer or related services. An upload can incur a PUT charge and ongoing storage costs; reading or listing to verify the object can also incur requests. AWS free-tier credits or allowances may cover eligible usage, depending on the account. See [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/) and [S3 Free Tier](https://aws.amazon.com/free/storage/s3/). No cloud resource was created or charged while preparing this document.

### Access and testing limitation

An authorized AWS account, a private existing bucket and a credential source with the required permissions are needed for live validation. The example uses a tiny text payload to avoid dependencies on a file-generating node.

## 2. Configuration

The fields below are taken from the supplied Fusion Automation form. No values or defaults were displayed for the AWS parameters.

| Parameter | Required in UI | Description |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the upload task. |
| profile | No | Named AWS credential profile, if available to the execution runtime. |
| region | No | AWS region of the destination bucket. |
| accessKeyId | No | AWS access key identifier. |
| secretAccessKey | No | Corresponding AWS secret access key. |
| sessionToken | No | Session token required with temporary credentials. |
| bucketName | Yes | Name of the existing destination S3 bucket. |
| key | Yes | Object key, including optional prefix and filename. |
| body | No | Upload content supplied directly or by expression; accepted types unverified. |
| filePath | No | Path to a file accessible to the execution runtime; path semantics unverified. |
| contentType | No | MIME type of the object, e.g. text/plain. |

### Authentication

Prefer short-lived AWS credentials or an approved runtime credential profile if supported. When supplying temporary credentials, provide the matching access key ID, secret access key and session token together. See [AWS short-term credential guidance](https://docs.aws.amazon.com/sdkref/latest/guide/access-temp-idc.html). A profile configured on a local laptop may not exist in the Fusion cloud executor. Credential precedence and automatic refresh are unverified.

### Input selection

For the baseline example, populate body and leave filePath blank. For a file-path test, leave body blank and use a file already available to the execution runtime. A laptop path is not necessarily accessible from Fusion Automation. Support for text, binary data, base64 and precedence when both fields are populated must be validated.

### Destination and permissions

Use a dedicated test prefix in an existing private general-purpose bucket. Grant s3:PutObject only for that prefix. Separate verification or cleanup permissions, and KMS permissions for customer-managed encryption, may be required depending on the bucket configuration.

## 3. Example workflow

```fusion-workflow
src: example.workflow.json
```

### Prerequisites

- Authorized AWS account with approved billing or applicable Free Tier coverage.
- An existing private S3 bucket in a known AWS region and an unused test object key.
- Approved short-lived credentials with s3:PutObject for the test prefix.

### Workflow — upload a small text file

Objective: write a simple UTF-8 text object to the private test bucket and verify its content.

| Manual Trigger | AWS S3 Upload File |
|---|---|
| Start the workflow on demand. | Upload a text object to an S3 bucket. |

### Example configuration

| Field | Value |
|---|---|
| label | S3-Upload-Test |
| description | Upload a small Fusion Automation test file. |
| profile | Leave blank when supplying temporary credentials. |
| region | &lt;BUCKET_REGION&gt; |
| accessKeyId | Reference approved stored temporary access key ID. |
| secretAccessKey | Reference approved stored temporary secret key. |
| sessionToken | Reference matching stored session token. |
| bucketName | &lt;YOUR_PRIVATE_TEST_BUCKET&gt; |
| key | fusion-tests/hello-s3-001.txt (use an unused key) |
| body | Hello from Fusion Automation! |
| filePath | Leave blank. |
| contentType | text/plain |

Replace angle-bracket placeholders with your own authorized bucket and region. Use the platform’s secret reference selector for credentials; never paste real keys into documentation or exported workflow JSON.

### Alternative file-path example

If filePath input is supported, prepare a small file in the Fusion execution environment, leave body blank and set filePath to its accessible path. Change key to a different unused destination. This variant is documented but not tested.

## 4. Execution and validation

### Execution steps — after prerequisites are met

1. Connect Manual Trigger to AWS S3 Upload File. Enter the baseline configuration and confirm the bucket region and unused object key.
2. Execute once. Inspect the success or error branch; do not automatically repeat a failed upload until the cause is understood.
3. Use the authorized AWS console or an approved read method to verify that the object exists, has the expected content and MIME type. Record execution evidence.
4. Remove only the approved test object when finished; if versioning is enabled, check for retained versions and cleanup policy.

### Expected result

A successful AWS PutObject request creates a complete object and may return an ETag and, for a versioned bucket, a version ID. See the [AWS API response specification](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html). The exact node success output is unverified; independently verify stored bytes rather than relying on an assumed JSON schema.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid credentials, bucket and content | Object stored at the specified key. |
| Invalid or expired credentials | Authentication or expired-token error. |
| Insufficient S3 or KMS permission | Access denied. |
| Missing bucket or incorrect region | Bucket or region-related error. |
| Missing body and inaccessible filePath | Node or upload failure; verify actual behavior. |
| Duplicate object key | May replace existing content or create a new version. |

### Security and cost control

Use least privilege, temporary credentials and a private bucket with public access blocked. Avoid overwrite by choosing a unique test key. Use a tiny payload, check approved budget and Free Tier eligibility, and clean up test versions as authorized.

### Completion status

Done partiel — node fields and example workflow documented. Live execution is pending AWS account access, credentials and approved billing or eligible Free Tier usage. No upload, API response or charge was generated.
