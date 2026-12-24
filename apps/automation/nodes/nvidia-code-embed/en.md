---
node_id: "nvidia-code-embed"
title: "NVIDIA: Code Embed"
description: "Turn a code snippet into a vector with a NVIDIA code embedding model."
category: "Databases & Memory"
subcategory: "Vector Stores & RAG"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - embeddings
  - code
  - rag
  - vector
related_nodes:
  - nvidia-text-embed
  - nvidia-rerank
  - chroma-db
---

<!-- SECTION: header -->
# NVIDIA: Code Embed

> **Category:** Databases & Memory | **Subcategory:** Vector Stores & RAG | **Type:** Action Node

Turn a code snippet into a vector with a NVIDIA code embedding model.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node works like **NVIDIA: Text Embed**, but the model is trained on source code. It is the right choice to search a code base, where a question in English has to match a function written in Python or TypeScript.

Index your files with `passage`, and search with `query`.

### Use Cases

- Search a repository by meaning instead of by keyword
- Find similar or duplicated functions
- Give a coding assistant the right files to read

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `nvidia/nv-embedcode-7b-v1` | Code embedding model id |
| `input` | `string` | Yes | — | The code snippet or the question |
| `inputType` | `enum` | Yes | `query` | `query` for a search, `passage` for indexed code |
| `truncate` | `enum` | Yes | `NONE` | Text that is too long: `NONE` fails, `START` or `END` cuts that side |

Send one function or one file at a time. A whole repository in a single call is cut by the model and gives a vector that matches nothing precisely.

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

### Index a Function

```json
{
  "model": "nvidia/nv-embedcode-7b-v1",
  "input": "def add(a, b):\n    return a + b",
  "inputType": "passage",
  "truncate": "END"
}
```

### Search the Index

```json
{
  "model": "nvidia/nv-embedcode-7b-v1",
  "input": "function that adds two numbers",
  "inputType": "query",
  "truncate": "END"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Embed a code snippet with NVIDIA
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### A question in English does not find the right function

Index the code with `passage` and search with `query`, and keep the same model on both sides.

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

- [NVIDIA: Text Embed](/docs/nvidia-text-embed) - The same for plain text
- [NVIDIA: Rerank](/docs/nvidia-rerank) - Reorder the results of a search
- [Chroma DB](/docs/chroma-db) - Store the vectors and search them

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
