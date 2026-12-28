---
node_id: "aws-textract"
title: "AWS Textract"
description: "Extract text, tables, forms, and expense data from documents using AWS Textract, with normalized text, table, and confidence extraction."
category: "integrations"
subcategory: "aws"
version: "1.1.0"
language: "en"
last_updated: "2026-07-03"
author: "Fusion Team"
tags:
  - ocr
  - document-ai
  - aws
  - textract
  - tables
  - confidence
  - no-code
related_nodes:
  - mistral-doc
  - azure-document-intelligence
  - google-document-ai
---

# AWS Textract

> **Category:** Integrations&nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Extract text, tables, forms, and expense data from scanned documents using AWS Textract.

### Use Cases

- Extract line-by-line text from scanned forms or receipts.
- Reconstruct tables from a document into structured rows/columns.
- Pull vendor/total/line-item data out of receipts and invoices.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `region` | `string` | ❌ No | `us-east-1` | AWS region, e.g. `us-east-1`. |
| `accessKeyId` | `string` | ✅ Yes | — | AWS Access Key ID. |
| `secretAccessKey` | `string` | ✅ Yes | — | AWS Secret Access Key. |
| `sessionToken` | `string` | ❌ No | — | AWS Session Token, for temporary credentials. |

### Basic Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `enum` | ❌ No | `detectText` | `detectText`, `analyzeDocument`, or `analyzeExpense`. |
| `s3Bucket` / `s3Key` | `string` | ❌ No | — | S3 location of the document (alternative to `documentBytes`). |
| `documentBytes` | `string` | ❌ No | — | Base64-encoded document bytes (alternative to S3). |
| `featureTypes` | `string` | ❌ No | `TABLES,FORMS` | Comma-separated Textract features for `analyzeDocument` (`TABLES`, `FORMS`, `QUERIES`, `SIGNATURES`). Tables are only returned when `TABLES` is included. |

Provide **either** `s3Bucket`+`s3Key` **or** `documentBytes` — one of the two is required.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node; the incoming data is not used directly. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Emitted with the extraction result. |
| `error` | `Error` | Emitted when the request fails. |

### Output Schema (`success`)

```ts
{
  text: string;                    // full document text (LINE blocks joined; SummaryFields for analyzeExpense)
  tables: { rows: string[][] }[];  // one entry per detected table (or per LineItemGroup for analyzeExpense)
  confidence: number | null;       // average block/field confidence, 0-1
  pages: number | null;            // not tracked by Textract responses, always null
  raw: unknown;                    // untouched Textract response
}
```

`detectText` never returns tables (`tables: []`). `analyzeDocument` returns tables only when `featureTypes` includes `TABLES`. `analyzeExpense` returns one "table" per detected line-item group, where each row is a line item's fields.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Extract text and tables from an S3 document

**Configuration:**
```json
{
  "region": "us-east-1",
  "accessKeyId": "{{credentials.aws.accessKeyId}}",
  "secretAccessKey": "{{credentials.aws.secretAccessKey}}",
  "operation": "analyzeDocument",
  "s3Bucket": "my-documents",
  "s3Key": "invoices/invoice-1042.pdf",
  "featureTypes": "TABLES,FORMS"
}
```

**Output (success):**
```json
{
  "text": "Invoice #1042\nBill To: Acme Corp\n...",
  "tables": [
    { "rows": [["Item", "Qty", "Price"], ["Widget", "3", "$9.00"]] }
  ],
  "confidence": 0.97,
  "pages": null,
  "raw": { "Blocks": ["..."] }
}
```

### Example 2: Extract expense fields from a receipt

**Configuration:**
```json
{
  "region": "us-east-1",
  "accessKeyId": "{{credentials.aws.accessKeyId}}",
  "secretAccessKey": "{{credentials.aws.secretAccessKey}}",
  "operation": "analyzeExpense",
  "documentBytes": "{{$node.upload.data.base64}}"
}
```

**Output (success):**
```json
{
  "text": "VENDOR_NAME: Coffee Shop\nTOTAL: $12.50",
  "tables": [
    { "rows": [["ITEM: Latte", "PRICE: $5.00"], ["ITEM: Muffin", "PRICE: $7.50"]] }
  ],
  "confidence": 0.95,
  "pages": null,
  "raw": { "ExpenseDocuments": ["..."] }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## AWS Textract example workflow

Fusion Automation | Example workflow and configuration guide

### 1. Overview

AWS Textract extracts text and structured information from scanned documents. This example demonstrates optical character recognition (OCR) on one synthetic document using the AWS Textract node in Fusion Automation.

| Property | Value |
|---|---|
| Package | aws |
| Node ID | aws-textract |
| Assigned scope | Example workflow |
| Status | Partially complete — AWS access and live validation pending |

#### Supported operations

| Operation | Purpose |
|---|---|
| detectText | Detect and return lines and words in a document. |
| analyzeDocument | Extract text and selected structural features such as forms and tables. |
| analyzeExpense | Extract receipt or invoice summary fields and line-item data. |

See the AWS APIs: [DetectDocumentText](https://docs.aws.amazon.com/textract/latest/APIReference/API_DetectDocumentText.html), [AnalyzeDocument](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeDocument.html) and [AnalyzeExpense](https://docs.aws.amazon.com/textract/latest/APIReference/API_AnalyzeExpense.html).

#### Example scenario

An automation workflow retrieves a one-page test image from a private Amazon S3 bucket, extracts its text using Textract, and makes the result available for downstream validation.

#### Billing and access

Textract Core is billed per processed page; pricing depends on operation and selected features. AWS advertises limited Free Tier allowances for eligible new customers. S3 requests, storage and associated services may also incur charges. Verify account eligibility and current prices before running. See [AWS Textract pricing](https://aws.amazon.com/textract/pricing/).

#### Validation limitation

The workflow is prepared but is not executed. No AWS account, credential or S3 object was provided for live validation. No document was uploaded or processed, and no charge was generated.

### 2. Configuration and prerequisites

The following fields are taken from the supplied form with detectText selected. Additional operation-specific fields, if any, have not been inspected.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the extraction task. |
| operation | Selector | detectText (default), analyzeDocument, analyzeExpense. |
| region | Yes | Textract AWS region. Default: us-east-1. |
| accessKeyId | Yes | Authorized AWS access key identifier. |
| secretAccessKey | Yes | Matching AWS secret access key. |
| sessionToken | No | Matching security token for temporary credentials. |
| s3Bucket | No | Name of S3 bucket containing the document. |
| s3Key | No | Exact object key, including any prefix. |
| documentBytes | No | Document bytes; accepted node encoding and input type unverified. |
| featureTypes | No | Features to extract for analyzeDocument, e.g. FORMS or TABLES. Input list syntax unverified. |

#### Prerequisites

- Authorized AWS account with approved billing or eligible Free Tier coverage.
- Use a private S3 bucket and a one-page PNG/JPEG test image with clear text. The bucket and Textract region must match.
- Scoped AWS credentials permitting textract:DetectDocumentText and access to the input S3 object (s3:GetObject); KMS permissions may be needed for encrypted objects.

#### Input and credential selection

Use the S3 bucket/key pair for the example; leave documentBytes blank. With direct bytes, leave S3 fields blank and confirm exact encoding with the node. The provider supports these alternatives; see [S3Object](https://docs.aws.amazon.com/textract/latest/APIReference/API_S3Object.html) and the [Textract document limits](https://docs.aws.amazon.com/textract/latest/dg/limits-document.html). Use short-lived credentials with their matching session token, stored securely.

### 3. Example workflow — OCR

```fusion-workflow
src: example.workflow.json
```

#### Step 1 — prepare the input

Create a small PNG image containing the following synthetic text in clear large print, then upload it to an approved private test bucket using the key fusion-tests/textract-sample.png. Do not use a .txt file renamed to .png.

| Synthetic test document |
|---|
| FUSION AUTOMATION TEST<br>Document ID: TEST-001<br>Status: Ready for OCR |

#### Step 2 — connect the workflow

| Manual Trigger | AWS Textract — Detect Text |
|---|---|
| Start execution on demand. | Extract lines and words from the test image in S3. |

#### Step 3 — node configuration

| Field | Value |
|---|---|
| label | Textract-Detect-Text-Test |
| description | Extract text from a synthetic one-page document. |
| operation | detectText |
| region | us-east-1 (match the bucket region) |
| accessKeyId / secretAccessKey | Reference approved stored temporary credential pair. |
| sessionToken | Reference matching stored temporary session token. |
| s3Bucket | &lt;AUTHORIZED_PRIVATE_TEST_BUCKET&gt; |
| s3Key | fusion-tests/textract-sample.png |
| documentBytes | Leave blank for S3 input. |
| featureTypes | Leave blank for detectText. |

Replace the bucket placeholder with an existing authorized bucket and set its actual region. Verify the object exists at the exact key. Execute only once, then inspect the success or error output.

#### Alternative operation

For analyzeDocument, use a synthetic form/table image and select permitted features such as FORMS or TABLES after checking the list input syntax. For analyzeExpense, use a synthetic receipt and leave featureTypes blank. Each operation can generate a separate page charge; execute only when approved.

### 4. Validation and expected result

#### Expected output — provider level

A successful DetectDocumentText request returns a Blocks array containing PAGE, LINE and WORD blocks, with recognized text and related metadata, including confidence values where available. See the [AWS response specification](https://docs.aws.amazon.com/textract/latest/APIReference/API_DetectDocumentText.html). The Fusion node’s exact output wrapper and field paths must be obtained from the actual execution.

#### Validation steps

1. Verify that the operation succeeds and that the page count corresponds to one page.
2. Identify LINE blocks and compare their text to the three expected lines in the synthetic document. Review any OCR differences or low-confidence results.
3. If testing analyzeDocument, inspect relevant structural blocks; for analyzeExpense, inspect ExpenseDocuments, summary fields and line items. Capture the actual result only after execution.

#### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Clear supported image and valid access | Detected text matches the synthetic document. |
| Wrong bucket, key or region | S3 object or region-related error. |
| Invalid/expired credential or missing permission | Authentication or access failure. |
| Corrupt or unsupported file | Document validation or unsupported format error. |
| Unclear or rotated text | Reduced recognition quality; inspect results. |
| Quota exceeded | Provider throttles or rejects the request. |

#### Security and billing

Use only non-sensitive test data and keep the input bucket private. Use explicit least-privilege access and avoid unnecessary retries or processing many pages. Clean up the approved test object as applicable. Never share keys or document content in logs or screenshots.

#### Completion status

Done partiel — example workflow and configuration documented. Live execution requires authorized AWS Textract credentials, accessible test input and approved billing or eligible Free Tier coverage. No OCR output has been captured.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Either S3 bucket/key or document bytes must be provided`

**Cause:** Neither `s3Bucket`/`s3Key` nor `documentBytes` was set.

**Solution:** Provide one of the two document sources.

#### `tables` is an empty array with `analyzeDocument`

**Cause:** `featureTypes` didn't include `TABLES`.

**Solution:** Set `featureTypes` to include `TABLES` (the default already does).

#### `AWS Textract API Error: 403 ...`

**Cause:** The IAM credentials don't have `textract:*` permissions, or the region is wrong.

**Solution:** Verify the IAM policy and that `region` matches where you intend to call Textract.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Mistral Document AI](/docs/mistral-doc) – Alternative OCR/table extraction via Mistral
- [Azure Document Intelligence](/docs/azure-document-intelligence) – Alternative OCR/table extraction via Azure
- [Google Document AI](/docs/google-document-ai) – Alternative OCR/table extraction via Google Cloud

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-07-03 | Normalized `text`/`tables`/`confidence` output for `detectText`, `analyzeDocument`, and `analyzeExpense`. |
| 1.0.0 | — | Initial implementation (raw passthrough). |

<!-- /SECTION: changelog -->
