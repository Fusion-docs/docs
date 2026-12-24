---
node_id: "nvidia-rerank"
title: "NVIDIA: Rerank"
description: "Reorder a list of passages by how well they answer a query."
category: "Databases & Memory"
subcategory: "Vector Stores & RAG"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - rerank
  - rag
  - search
  - ranking
related_nodes:
  - nvidia-text-embed
  - nvidia-code-embed
  - qdrant
---

<!-- SECTION: header -->
# NVIDIA: Rerank

> **Category:** Databases & Memory | **Subcategory:** Vector Stores & RAG | **Type:** Action Node

Reorder a list of passages by how well they answer a query.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A vector search is fast but approximate. A reranker reads the query and each passage together and gives a better order, so the second step of a RAG pipeline is usually: search a vector store, take the first 20 passages, rerank them, and keep the best 3 for the model.

### Use Cases

- Improve the answers of a RAG pipeline
- Pick the best few documents to send to an LLM
- Sort support articles by how well they match a question

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://ai.api.nvidia.com/v1/retrieval/nvidia/reranking` | Full reranking endpoint of the chosen model |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `nvidia/nv-rerankqa-mistral-4b-v3` | Reranking model id |
| `query` | `string` | Yes | — | The question the passages are ranked against |
| `passages` | `string` | Yes | — | The passages: one per line, or a JSON array |
| `truncate` | `enum` | Yes | `END` | `END` cuts text that is too long, `NONE` fails instead |

`baseUrl` here is the complete endpoint, not the `/v1` base used by the other NVIDIA nodes. Change it only if the model page gives another URL.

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
| `success` | `object` | The passages in their new order |
| `error` | `Error` | The request was refused or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `rankings` | `array` | One entry per passage, with its index and its score, best first |
| `model` | `string` | Model that ranked them |
| `raw` | `object` | Full answer of the API |

The score says how well a passage answers the query. It is only meaningful inside one call: do not compare scores from two different queries.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Rank Three Passages

```json
{
  "query": "What is the capital of Morocco?",
  "passages": "Rabat is the capital of Morocco.\nCasablanca is the largest city in Morocco.\nParis is the capital of France."
}
```

### Keep the Best Passage

Add a **Function** node after this one:

```javascript
const passages = input.passages || [];
const best = input.rankings[0];
return passages[best.index];
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Rerank passages with NVIDIA
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### Everything comes back in the same order

Check that `passages` really contains several entries: one per line, or a JSON array. A single block of text is treated as one passage.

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

- [NVIDIA: Text Embed](/docs/nvidia-text-embed) - Produce the vectors for the first search
- [NVIDIA: Code Embed](/docs/nvidia-code-embed) - The same for source code
- [Qdrant](/docs/qdrant) - Vector store that returns the first list of passages

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
