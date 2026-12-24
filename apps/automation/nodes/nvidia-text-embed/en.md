---
node_id: "nvidia-text-embed"
title: "NVIDIA: Text Embed"
description: "Turn a text into a vector with a NVIDIA embedding model, for search and RAG."
category: "Databases & Memory"
subcategory: "Vector Stores & RAG"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - embeddings
  - rag
  - search
  - vector
related_nodes:
  - nvidia-code-embed
  - nvidia-rerank
  - qdrant
---

<!-- SECTION: header -->
# NVIDIA: Text Embed

> **Category:** Databases & Memory | **Subcategory:** Vector Stores & RAG | **Type:** Action Node

Turn a text into a vector with a NVIDIA embedding model, for search and RAG.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

An embedding is a list of numbers that represents the meaning of a text. Two texts with a close meaning give two close vectors, which is how semantic search works.

A document and a question must be embedded with the **same model**, but not with the same `inputType`: use `passage` for the documents you store, and `query` for the question you search with. Mixing them gives poor results.

### Use Cases

- Index documents in a vector store
- Turn a user question into a vector before searching
- Group or compare texts by meaning

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `nvidia/nv-embedqa-e5-v5` | Embedding model id |
| `input` | `string` | Yes | — | The text to embed |
| `inputType` | `enum` | Yes | `query` | `query` for a question, `passage` for a document |
| `truncate` | `enum` | Yes | `NONE` | Text that is too long: `NONE` fails, `START` or `END` cuts that side |

NVIDIA embedding models require `inputType`, unlike most other providers. Keep the same model for the whole index: vectors from two different models cannot be compared.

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
| `success` | `object` | The vector and its details |
| `error` | `Error` | The request was refused or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `embedding` | `array` | The vector, a list of numbers |
| `dimensions` | `number` | Length of the vector |
| `model` | `string` | Model that produced it |
| `usage` | `object` | Token counts |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Embed a Question

```json
{
  "model": "nvidia/nv-embedqa-e5-v5",
  "input": "How do I reset my password?",
  "inputType": "query",
  "truncate": "END"
}
```

### Embed a Document

```json
{
  "model": "nvidia/nv-embedqa-e5-v5",
  "input": "{{input.text}}",
  "inputType": "passage",
  "truncate": "END"
}
```

### Keep Only the Vector

Add a **Function** node after this one:

```javascript
return input.embedding;
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Embed a question with NVIDIA
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The search returns results that have nothing to do with the question

Check that the documents were embedded with `passage` and the question with `query`, and that both used the same model.

#### `400 Bad Request` on a long text

With `truncate` set to `NONE`, a text longer than the model limit is refused. Use `END`, or cut the text into smaller parts first.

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

- [NVIDIA: Code Embed](/docs/nvidia-code-embed) - The same for source code
- [NVIDIA: Rerank](/docs/nvidia-rerank) - Reorder the results of a search
- [Qdrant](/docs/qdrant) - Store the vectors and search them

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
