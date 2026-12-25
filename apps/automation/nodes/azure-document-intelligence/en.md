---
node_id: "azure-document-intelligence"
title: "Azure Document Intelligence"
description: "Extract text, tables and confidence from PDFs and images with Azure AI Document Intelligence."
category: "integrations"
subcategory: "azure"
version: "1.1.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - ocr
  - document-ai
  - tables
  - pdf
related_nodes:
  - mistral-doc
  - aws-textract
  - google-document-ai
---

<!-- SECTION: header -->
# Azure Document Intelligence

> **Category:** Integrations | **Type:** Action Node

Extract text and tables from PDFs and images with [Azure AI Document Intelligence](https://azure.microsoft.com/products/ai-services/ai-document-intelligence).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Azure Document Intelligence** node sends a document to the `analyze` API (version `2024-11-30`), waits for the result (up to 60 seconds), and returns the full text, the tables as rows of cells, an average confidence score and the page count.

### Key Features

- **URL or Base64** input
- **Any model:** `prebuilt-layout` by default, or `prebuilt-invoice`, `prebuilt-receipt`, `prebuilt-read`, or your own model
- **Tables as rows** of cells
- **Confidence** from 0 to 1, averaged over the words

### Use Cases

- Read scanned invoices and contracts
- Turn the tables of a PDF report into data
- Index the text of documents for search

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `endpoint` | `string` | ✅ Yes | — | Endpoint of the resource, e.g. `https://my-docintel.cognitiveservices.azure.com` |
| `apiKey` | `string` | ✅ Yes | — | Key of the resource |
| `inputType` | `enum` | ❌ No | `url` | `url` or `base64` |
| `document` | `string` | ✅ Yes | — | Public URL, or Base64 content (a `data:` prefix is removed) |
| `modelId` | `string` | ❌ No | `prebuilt-layout` | Model to use |

### Get Your Endpoint and Key

1. Azure portal → **Create a resource** → **Document Intelligence**.
2. Open the resource → **Keys and Endpoint**.
3. Copy **KEY 1** and the **Endpoint**.

The free tier (F0) analyzes the first 2 pages of each document.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is not used. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Text, tables, confidence and pages |
| `error` | `object` | Request, analysis or timeout error |

### Output Example

```json
{
  "text": "Invoice 2026-118\nItem Qty Price\nPaper 2 12.00",
  "tables": [
    { "rows": [["Item", "Qty", "Price"], ["Paper", "2", "12.00"]] }
  ],
  "confidence": 0.991,
  "pages": 1,
  "raw": { "status": "succeeded", "analyzeResult": { "modelId": "prebuilt-layout", "pages": ["…"] } }
}
```

`confidence` is `null` when no word has a score. With `prebuilt-invoice` or `prebuilt-receipt`, the extracted fields are in `raw.analyzeResult.documents`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Layout of a PDF by URL

```json
{
  "endpoint": "https://my-docintel.cognitiveservices.azure.com",
  "apiKey": "",
  "inputType": "url",
  "document": "https://raw.githubusercontent.com/Azure-Samples/cognitive-services-REST-api-samples/master/curl/form-recognizer/sample-layout.pdf",
  "modelId": "prebuilt-layout"
}
```

### Example: Invoice Fields from Base64

```json
{
  "endpoint": "https://my-docintel.cognitiveservices.azure.com",
  "apiKey": "",
  "inputType": "base64",
  "document": "JVBERi0xLjcKJeLjz9MK…",
  "modelId": "prebuilt-invoice"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Azure Document Intelligence layout
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Azure Document Intelligence** analyzes the sample PDF with `prebuilt-layout`.
3. **Log** shows the text, the tables, the confidence and the page count.

Set your endpoint and key, then run the workflow.

### Common Patterns

- **AWS S3 Download File → Document Intelligence**: analyze a file stored in S3 (Base64)
- **Document Intelligence → LLM**: summarize or classify the text

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `request failed (401)`

**Cause:** Wrong key, or the key belongs to another resource.

**Solution:** Copy KEY 1 and the endpoint from the same resource.

#### `request failed (404)`

**Cause:** Wrong endpoint or unknown `modelId`.

**Solution:** Use the endpoint from **Keys and Endpoint**, and a model such as `prebuilt-layout`.

#### `analysis failed` with `InvalidContent` or `InvalidRequest`

**Cause:** Azure cannot download the URL, or the file is damaged or of an unsupported type.

**Solution:** Use a public link, or send the file as Base64.

#### `analysis timed out while polling for a result`

**Cause:** The analysis took more than 60 seconds (long documents).

**Solution:** Split the document, or use a smaller one.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Mistral Document AI](/docs/mistral-doc) - OCR and tables with Mistral
- [AWS Textract](/docs/aws-textract) - OCR and tables with AWS
- [Google Document AI](/docs/google-document-ai) - OCR and tables with Google Cloud

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-03 | Initial release |
| 1.1.0 | 2026-12-25 | Full documentation and example workflow |

<!-- /SECTION: changelog -->
