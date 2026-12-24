---
node_id: "jina-reranker"
title: "Jina AI Reranker"
description: "Sort a list of documents by how well they answer a question, with Jina AI reranker models, to improve search and RAG results."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - jina-ai
  - reranker
  - search
  - rag
  - ai
related_nodes:
  - jina-classifier
  - jina-deep-search
  - jina-embeddings
---

<!-- SECTION: overview -->
# Jina AI Reranker

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Give a **question** and a list of **documents**; the node sorts the documents by **relevance** with a Jina AI reranker and gives each a score. Rerankers are more precise than vector search, so they are used as a second step to keep only the best results.

### Use Cases

- **RAG:** Rerank the chunks found by vector search before sending the top ones to an LLM.
- **Search:** Reorder web or database search results.
- **Matching:** Find which FAQ answers or products fit a user's question best.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Jina AI API key, sent as `Authorization: Bearer <key>`. |

Get a key at **jina.ai** (a free key comes with free tokens). The same key works for every Jina AI node; usage is counted in tokens from one shared balance.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `enum` | Yes | `jina-reranker-v3` | `jina-reranker-v3`, `jina-reranker-m0` (text and images), `jina-reranker-v2-base-multilingual`, `jina-colbert-v2`. |
| `query` | `string` | Yes | — | Question to rank against. |
| `documents` | `array` | Yes | — | Documents to sort (strings; images as objects with `jina-reranker-m0`). |
| `topN` | `number` | No | all | Return only the best N. |
| `returnDocuments` | `boolean` | No | `true` | Include the document text in each result. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.text }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Jina answer: `results` sorted from best to worst, each with `index` (position in `documents`), `relevance_score` and `document` (if `returnDocuments`); `usage.total_tokens`. |
| `error` | `Error` | `Jina Reranker API error: <details>`, with the error returned by Jina (e.g. code `401`, `402`, `422`, `429`). |

### Output Example

Three documents, `topN: 2`:

```json
{
  "model": "jina-reranker-v3",
  "usage": {
    "total_tokens": 58
  },
  "results": [
    {
      "index": 2,
      "document": {
        "text": "Fusion workflows are built by connecting nodes."
      },
      "relevance_score": 0.91
    },
    {
      "index": 0,
      "document": {
        "text": "A node is one step of an automation."
      },
      "relevance_score": 0.64
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Rerank documents
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jina AI Reranker Node:** Sorts the documents.
3. **Log Node:** Displays the result.

### Example Configurations

#### Keep the 3 best chunks

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "model": "jina-reranker-v3",
  "query": "{{ input.question }}",
  "documents": "{{ input.chunks }}",
  "topN": 3
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The question and documents are sent to Jina AI for processing. Do not send personal or confidential data unless your company allows it.
<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `... API error: {"code":401, ...}`
- **Cause:** Missing, wrong or revoked API key.
- **Solution:** Copy the key again from jina.ai.

#### `... API error: {"code":402, ...}` / insufficient balance
- **Cause:** The token balance of the key is used up.
- **Solution:** Top up the key on jina.ai, or use another key.

#### `... API error: {"code":429, ...}`
- **Cause:** Rate limit of the key reached.
- **Solution:** Slow down the workflow, e.g. with a Delay node in loops.

#### `API error` with code `422`
- **Cause:** `documents` is not a list, or an image was sent to a text-only model.
- **Solution:** Pass an array of strings; use `jina-reranker-m0` for images.

#### All scores are low
- **Cause:** None of the documents answers the question.
- **Solution:** Improve the first search step, or tell the LLM when the best score is below a threshold.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
