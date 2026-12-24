---
node_id: "nvidia-nemotron-parse"
title: "NVIDIA Nemotron: Parse"
description: "Read the text and the structure of a document image with Nemotron Parse."
category: "Databases & Memory"
subcategory: "Vector Stores & RAG"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - ocr
  - document
  - parsing
  - nemotron
related_nodes:
  - nvidia-nemoretriever-parse
  - aws-textract
  - azure-document-intelligence
---

<!-- SECTION: header -->
# NVIDIA Nemotron: Parse

> **Category:** Databases & Memory | **Subcategory:** Vector Stores & RAG | **Type:** Action Node

Read the text and the structure of a document image with Nemotron Parse.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node turns a picture of a document, such as a scanned invoice or a form, into Markdown. It keeps the structure, so titles stay titles and tables stay tables, which plain OCR usually loses.

`tool` decides what comes back: clean text, text with the position of each block, or only the positions.

### Use Cases

- Turn scanned documents into text for a workflow
- Keep the tables of a report readable
- Prepare pages before indexing them for search

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `nvidia/nemotron-parse` | Nemotron parse model id |
| `document` | `string` | Yes | — | The image in base64, or a full `data:` URI |
| `imageType` | `enum` | Yes | `png` | `png` or `jpeg`. Ignored when you send a `data:` URI |
| `tool` | `enum` | Yes | `markdown_no_bbox` | `markdown_no_bbox` for clean text, `markdown_bbox` for text and boxes, `detection_only` for boxes only |

The node takes an **image**, not a PDF. Convert each page to PNG or JPEG first, then send it as a full data URI (`data:image/png;base64,...`) or as raw base64. With raw base64, set `imageType` to the right format: base64 that starts with `/9j/` is a JPEG.

### API Key

Create a key at [build.nvidia.com](https://build.nvidia.com): sign in, open any model page and click **Get API Key**. The key starts with `nvapi-`. The developer tier is free and rate limited, and is meant for development and testing.

> Store the key as a workflow secret. Never write it directly in a workflow file and never commit it to a repository.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the parameters, which accept expressions |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The text read from the image |
| `error` | `Error` | The request was refused or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `text` | `string` | The text of the document, in Markdown |
| `model` | `string` | Model that answered |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Read a Page

```json
{
  "document": "data:image/png;base64,iVBORw0KGgo...",
  "tool": "markdown_no_bbox"
}
```

### Keep the Position of Each Block

```json
{
  "document": "{{input.imageBase64}}",
  "imageType": "jpeg",
  "tool": "markdown_bbox"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read a document image with Nemotron Parse
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `400 Bad Request` with a valid image

The `document` field may hold a PDF or a file path. Send an image, as base64 or as a `data:` URI.

#### The text comes back scrambled

The page is probably rotated or low resolution. Straighten the image and scan it at a higher resolution before sending it.

#### `401 Unauthorized`

The key is missing, misspelled or no longer valid. Create a new one at [build.nvidia.com](https://build.nvidia.com).

#### `429 Too Many Requests`

The free tier limits how many requests you can send per minute. Wait, then send fewer requests.

#### `404 Not Found`

The model id does not exist or is not available on this endpoint. Copy the id from the model page at [build.nvidia.com](https://build.nvidia.com).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [NVIDIA NeMo Retriever: Parse](/docs/nvidia-nemoretriever-parse) - The same job, tuned for RAG
- [AWS Textract](/docs/aws-textract) - Document reading on AWS
- [Azure Document Intelligence](/docs/azure-document-intelligence) - Document reading on Azure

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
