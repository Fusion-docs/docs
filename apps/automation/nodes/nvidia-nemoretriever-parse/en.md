---
node_id: "nvidia-nemoretriever-parse"
title: "NVIDIA NeMo Retriever: Parse"
description: "Extract the text of a document image for search and RAG pipelines."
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
  - rag
  - retriever
related_nodes:
  - nvidia-nemotron-parse
  - nvidia-text-embed
  - qdrant
---

<!-- SECTION: header -->
# NVIDIA NeMo Retriever: Parse

> **Category:** Databases & Memory | **Subcategory:** Vector Stores & RAG | **Type:** Action Node

Extract the text of a document image for search and RAG pipelines.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node is the first step of a document pipeline: image in, text out. The text is then cut into parts, embedded with **NVIDIA: Text Embed**, and stored in a vector store.

It is close to **Nemotron Parse**, with fewer options: there is no choice of output mode, only the text.

### Use Cases

- Index scanned documents for semantic search
- Read a contract or a report before asking questions about it
- Build a knowledge base from PDF pages

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `nvidia/nemoretriever-parse` | NeMo Retriever parse model id |
| `document` | `string` | Yes | — | The image in base64, or a full `data:` URI |
| `imageType` | `enum` | Yes | `png` | `png` or `jpeg`. Ignored when you send a `data:` URI |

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
  "imageType": "png"
}
```

### Cut the Text Into Parts

Add a **Function** node after this one:

```javascript
return input.text.split(/\n\s*\n/).filter(part => part.trim().length > 40);
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Extract the text of a document image
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### Only part of the page comes back

One call reads one image. Send each page separately and join the results.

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

- [NVIDIA Nemotron: Parse](/docs/nvidia-nemotron-parse) - More output modes, including boxes
- [NVIDIA: Text Embed](/docs/nvidia-text-embed) - Turn the extracted text into vectors
- [Qdrant](/docs/qdrant) - Store the vectors and search them

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
