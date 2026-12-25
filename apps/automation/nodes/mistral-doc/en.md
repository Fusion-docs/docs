---
node_id: "mistral-doc"
title: "Mistral Document AI"
description: "OCR, table extraction and document Q&A for PDFs and images with Mistral."
category: "ai"
subcategory: "Mistral AI"
version: "1.2.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - ocr
  - document-ai
  - mistral
  - tables
  - pdf
related_nodes:
  - mistral-llm
  - aws-textract
  - azure-document-intelligence
---

<!-- SECTION: header -->
# Mistral Document AI

> **Category:** AI | **Type:** Action Node

Extract text and tables from PDFs and images, or ask a question about a document, with [Mistral AI](https://mistral.ai/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Mistral Document AI** node has two operations:

- `ocr`: reads a PDF or image with Mistral OCR (`/v1/ocr`). It returns the text of all pages as Markdown, the tables as rows of cells, a confidence score and the page count.
- `document_qna`: sends an image and a question to a Mistral vision model (`/v1/chat/completions`) and returns the answer.

The document is given by a public URL or as Base64.

### Key Features

- **OCR in Markdown** for every page
- **Tables as rows:** each table is a list of rows of cells
- **Confidence score** between 0 and 1 when Mistral provides it
- **Questions in plain language** about an image

### Use Cases

- Extract the text and lines of invoices
- Turn the tables of a PDF report into data
- Ask what a receipt's total is

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | Mistral API key |
| `operation` | `enum` | ✅ Yes | `ocr` | `ocr` or `document_qna` |
| `inputType` | `enum` | ✅ Yes | `url` | `url` or `base64` |
| `documentUrl` | `string` | ✅ Yes* | — | Public URL of the file (`inputType: url`) |
| `documentFormat` | `enum` | ✅ Yes* | — | `pdf`, `png`, `jpeg` or `webp` (`inputType: base64`) |
| `documentBase64` | `string` | ✅ Yes* | — | Base64 content, without the `data:` prefix (`inputType: base64`). Spaces and line breaks are removed |
| `ocrModel` | `string` | ❌ No | `mistral-ocr-latest` | `ocr`: OCR model |
| `includeImageBase64` | `boolean` | ❌ No | `false` | `ocr`: include the images found in the pages, in Base64, in `raw` |
| `tableFormat` | `enum` | ❌ No | `markdown` | `ocr`: `markdown` or `html`, how Mistral writes the tables |
| `confidenceGranularity` | `enum` | ❌ No | `page` | `ocr`: `page` or `word` |
| `qnaModel` | `string` | ❌ No | `pixtral-12b-2409` | `document_qna`: Mistral vision model |
| `question` | `string` | ✅ Yes* | — | `document_qna`: the question |

\* Depends on `inputType` or `operation`.

### Get Your API Key

1. Sign in to [console.mistral.ai](https://console.mistral.ai/).
2. Open **API Keys** → **Create new key**.
3. Copy the key: it is shown once.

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
| `success` | `object` | OCR result or answer |
| `error` | `object` | `OCR Failed (<status>): …` or `QnA Failed (<status>): …` |

### Output Example (`ocr`)

```json
{
  "text": "# Invoice 2026-118\n\n| Item | Qty | Price |\n|---|---|---|\n| Paper | 2 | 12.00 |",
  "tables": [
    { "rows": [["Item", "Qty", "Price"], ["Paper", "2", "12.00"]] }
  ],
  "confidence": 0.97,
  "pages": 1,
  "raw": { "pages": ["…"], "model": "mistral-ocr-latest", "usage_info": { "pages_processed": 1 } }
}
```

`confidence` is `null` when Mistral returns no score.

### Output Example (`document_qna`)

```json
{
  "answer": "The total is 24.00 EUR.",
  "full_response": { "choices": ["…"] }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: OCR of a PDF by URL

```json
{
  "apiKey": "",
  "operation": "ocr",
  "inputType": "url",
  "documentUrl": "https://arxiv.org/pdf/2201.04234",
  "tableFormat": "markdown"
}
```

### Example: Question About an Image

```json
{
  "apiKey": "",
  "operation": "document_qna",
  "inputType": "url",
  "documentUrl": "https://example.com/receipt.png",
  "question": "What is the total amount?"
}
```

### Example: OCR of a Base64 Image

```json
{
  "apiKey": "",
  "operation": "ocr",
  "inputType": "base64",
  "documentFormat": "png",
  "documentBase64": "iVBORw0KGgoAAAANSUhEUgAA…"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Mistral OCR of a PDF
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Mistral Document AI** reads the PDF with Mistral OCR.
3. **Log** shows the text, the tables, the confidence and the page count.

Set your Mistral API key, then run the workflow.

### Common Patterns

- **AWS S3 Download File → Mistral Document AI**: OCR a file stored in S3 (Base64)
- **Mistral Document AI → LLM**: summarize or classify the extracted text

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `OCR Failed (401)` / `QnA Failed (401)`

**Cause:** Missing or wrong API key.

**Solution:** Create a new key in the Mistral console.

#### `OCR Failed (400)` with a URL

**Cause:** Mistral cannot download the file: the URL is private or needs a login.

**Solution:** Use a public link, or send the file as Base64.

#### `tables` is empty

**Cause:** The document has no table, or Mistral wrote the tables in the other format.

**Solution:** Look at `text`, then try the other `tableFormat`.

#### `confidence` is `null`

**Cause:** Mistral returned no score for this document.

**Solution:** Nothing to do: `text` and `tables` are not affected.

#### `QnA Failed (400)`

**Cause:** `document_qna` works with images. The model may also be retired.

**Solution:** Use a PNG, JPEG or WebP image, and set `qnaModel` to a current Mistral vision model.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Mistral LLM](/docs/mistral-llm) - Chat with Mistral models
- [AWS Textract](/docs/aws-textract) - OCR and tables with AWS
- [Azure Document Intelligence](/docs/azure-document-intelligence) - OCR and tables with Azure

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | — | Initial implementation (raw passthrough) |
| 1.1.0 | 2026-07-03 | Added `tableFormat` / `confidenceGranularity` and normalized `text` / `tables` / `confidence` output for `ocr` |
| 1.2.0 | 2026-12-25 | Documented `documentUrl` / `documentFormat` / `documentBase64`; added example workflow |

<!-- /SECTION: changelog -->
