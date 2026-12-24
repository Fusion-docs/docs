---
node_id: "jina-embeddings"
title: "Jina AI Embeddings"
description: "Turn texts, images or code into vectors with Jina AI embedding models, for semantic search, RAG, clustering or deduplication."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - jina-ai
  - embeddings
  - vectors
  - rag
  - ai
related_nodes:
  - jina-classifier
  - jina-deep-search
  - jina-reader
---

<!-- SECTION: overview -->
# Jina AI Embeddings

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Turn **texts, images or code** into **vectors** (lists of numbers) with Jina AI embedding models. Similar content gives similar vectors, which is the base of **semantic search**, **RAG**, clustering and deduplication.

### Use Cases

- **RAG:** Embed document chunks before storing them in a vector database.
- **Semantic search:** Embed a question and compare it with stored vectors.
- **Images:** Embed pictures and texts in the same space (`jina-clip-v2`, `jina-embeddings-v4`).
- **Code search:** Embed code snippets with the code models.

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
| `model` | `enum` | Yes | `jina-embeddings-v4` | `jina-embeddings-v4`, `jina-embeddings-v3`, `jina-clip-v2`, `jina-code-embeddings-0.5b`, `jina-code-embeddings-1.5b`. |
| `input` | `array` | Yes | — | Items to embed: strings, or objects such as `{ "text": "..." }` / `{ "image": "<URL or base64>" }` for multimodal models. |
| `task` | `string` | No | — | What the vectors are for, e.g. `retrieval.query`, `retrieval.passage`, `text-matching`, `classification`, `separation`. |
| `dimensions` | `number` | No | model default | Vector size, e.g. `256` to save space (supported models only). |
| `embeddingType` | `enum` | No | `float` | `float`, `base64`, `binary` or `ubinary`. |
| `normalized` | `boolean` | No | `false` | Scale vectors to length 1. |
| `lateChunking` | `boolean` | No | `false` | Embed the inputs as parts of one long text, keeping context across them. |
| `truncate` | `boolean` | No | `false` | Cut texts that are too long instead of failing. |
| `returnMultivector` | `boolean` | No | `false` | Return one vector per token (`jina-embeddings-v4`). |

For search, embed documents with `task: retrieval.passage` and questions with `task: retrieval.query`.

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
| `success` | `object` | The Jina answer: `data` has one item per input with `index` and `embedding` (the vector); `usage.total_tokens` gives the tokens used. |
| `error` | `Error` | `Jina Embeddings API error: <details>`, with the error returned by Jina (e.g. code `401`, `402`, `422`, `429`). |

### Output Example

Two texts with `dimensions: 4` (real vectors are longer):

```json
{
  "model": "jina-embeddings-v4",
  "object": "list",
  "usage": {
    "total_tokens": 14,
    "prompt_tokens": 14
  },
  "data": [
    {
      "object": "embedding",
      "index": 0,
      "embedding": [
        0.0123,
        -0.0456,
        0.0789,
        -0.0321
      ]
    },
    {
      "object": "embedding",
      "index": 1,
      "embedding": [
        0.0111,
        -0.0402,
        0.0815,
        -0.0298
      ]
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
title: Embed texts
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jina AI Embeddings Node:** Creates the vectors.
3. **Log Node:** Displays the result.

### Example Configurations

#### Embed document chunks

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "model": "jina-embeddings-v4",
  "input": [
    "Fusion is an automation platform.",
    "Workflows are made of nodes."
  ],
  "task": "retrieval.passage",
  "normalized": true
}
```

#### Embed a search question

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "model": "jina-embeddings-v4",
  "input": [
    "{{ input.question }}"
  ],
  "task": "retrieval.query",
  "normalized": true
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Texts and images are sent to Jina AI for processing. Do not send personal or confidential data unless your company allows it.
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
- **Cause:** Wrong value for the model, e.g. a `task` the model does not support, an image with a text-only model, or `dimensions` not supported.
- **Solution:** Check the model options on jina.ai.

#### Input too long
- **Cause:** A text is longer than the model limit.
- **Solution:** Set `truncate: true`, or split the text first with **Jina AI Segmenter**.

#### Search results are poor
- **Cause:** Documents and questions were embedded with different models or tasks.
- **Solution:** Use the same model, with `retrieval.passage` for documents and `retrieval.query` for questions.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
