---
node_id: "jina-segmenter"
title: "Jina AI Segmenter"
description: "Count tokens and split long text into chunks with Jina AI Segmenter, to prepare documents for embeddings and RAG."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - jina-ai
  - tokenizer
  - chunking
  - rag
  - ai
related_nodes:
  - jina-classifier
  - jina-deep-search
  - jina-embeddings
---

<!-- SECTION: overview -->
# Jina AI Segmenter

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

**Count the tokens** of a text and **split it into chunks**. Use it before sending long documents to an LLM or to an embedding model, to stay within their limits and to build RAG chunks.

### Use Cases

- **RAG:** Split documents into chunks, then embed them with **Jina AI Embeddings**.
- **Cost control:** Count the tokens of a prompt before calling an LLM.
- **Trimming:** Keep only the first or last N tokens of a text.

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
| `content` | `string` | Yes | — | Text to process. |
| `tokenizer` | `enum` | No | `cl100k_base` | `cl100k_base`, `o200k_base`, `p50k_base`, `r50k_base`, `p50k_edit`, `gpt2`. |
| `returnChunks` | `boolean` | No | `false` | **Set to `true` to get the chunks.** |
| `maxChunkLength` | `number` | No | `1000` | Maximum characters per chunk. |
| `returnTokens` | `boolean` | No | `false` | Also return the tokens. |
| `head` / `tail` | `number` | No | — | Keep only the first / last N tokens. |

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
| `success` | `object` | The Jina answer: `num_tokens`, `tokenizer`, and with `returnChunks: true` also `num_chunks`, `chunk_positions` and `chunks`; with `returnTokens: true`, `tokens`. |
| `error` | `Error` | `Jina Segmenter API error: <details>`, with the error returned by Jina (e.g. code `401`, `402`, `422`, `429`). |

### Output Example

With `returnChunks: true` and `maxChunkLength: 60`:

```json
{
  "num_tokens": 32,
  "tokenizer": "cl100k_base",
  "usage": {
    "tokens": 0
  },
  "num_chunks": 3,
  "chunk_positions": [
    [
      0,
      47
    ],
    [
      47,
      101
    ],
    [
      101,
      142
    ]
  ],
  "chunks": [
    "Fusion is an automation platform by ABA. ",
    "Workflows are built by connecting nodes on a canvas. ",
    "Each node does one step of the automation."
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
title: Split a text into chunks
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jina AI Segmenter Node:** Counts tokens and splits the text.
3. **Log Node:** Displays the result.

### Example Configurations

#### Chunks for RAG

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "content": "{{ input.text }}",
  "returnChunks": true,
  "maxChunkLength": 1000
}
```

#### Count tokens only

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "content": "{{ input.prompt }}",
  "tokenizer": "o200k_base"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The text is sent to Jina AI for processing. Do not send personal or confidential data unless your company allows it.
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

#### No `chunks` in the output
- **Cause:** `returnChunks` is `false` (default).
- **Solution:** Set `returnChunks: true`.

#### The token count differs from my LLM
- **Cause:** Another tokenizer is used.
- **Solution:** Pick the tokenizer of your model, e.g. `o200k_base` for recent OpenAI models.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
