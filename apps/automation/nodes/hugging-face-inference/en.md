---
node_id: "hugging-face-inference"
title: "Hugging Face: Model Inference"
description: "Run a Hugging Face Hub model (summarization, classification, embeddings and other tasks) through the HF Inference provider of Hugging Face Inference Providers."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - hugging-face
  - inference
  - machine-learning
  - nlp
  - embeddings
related_nodes:
  - jina-embeddings
  - openai-llm
  - http-request
---

<!-- SECTION: overview -->
# Hugging Face: Model Inference

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send an input to a model hosted on the **Hugging Face Hub** and get its prediction back. The model runs on **HF Inference**, the Hugging Face provider of **Inference Providers** (previously called the serverless Inference API). You choose the model by its ID; the task (summarization, classification, embeddings...) is the one of the model.

HF Inference focuses mostly on **CPU** tasks: embeddings, text classification, zero-shot classification, summarization, fill-mask, token classification and smaller historical models (BERT, GPT-2...). Not every Hub model is served: check the model's page.

### Use Cases

- **Summaries:** Summarize articles, tickets or emails before storing or sending them.
- **Classification:** Tag the sentiment or the topic of a message, or route it with zero-shot labels.
- **Embeddings:** Turn text into vectors for a vector database (search, RAG, deduplication).
- **Entity extraction:** Find names, places and organisations in a text.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Hugging Face **user access token** (starts with `hf_`), sent as `Authorization: Bearer <token>`. |

Create the token on **huggingface.co → Settings → Access Tokens → Create new token**. A **fine-grained** token needs the permission **Make calls to Inference Providers**. Usage is billed to your Hugging Face account (free accounts get a small monthly credit).

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `modelId` | `string` | Yes | Model ID on the Hub, `<owner>/<name>`, e.g. `facebook/bart-large-cnn`. |
| `inputs` | `any` | Yes | The model input: usually a text string; some tasks take an object or an array (see **Tasks**). |
| `parameters` | `object` | No | Task settings, e.g. `{"max_length": 100}` for summarization or `{"candidate_labels": [...]}` for zero-shot classification. |

The request body is `{ "inputs": <inputs>, "parameters": <parameters> }`.

### Finding a model

On **huggingface.co/models**, filter by **Inference Providers → HF Inference** and by task. On a model page, the **Inference Providers** box shows whether **HF Inference** serves it.

### Tasks

| Task | Example model | `inputs` | Useful `parameters` |
|------|---------------|----------|---------------------|
| Summarization | `facebook/bart-large-cnn` | Text | `max_length`, `min_length` |
| Text classification (e.g. sentiment) | `distilbert/distilbert-base-uncased-finetuned-sst-2-english` | Text | `top_k` |
| Zero-shot classification | `facebook/bart-large-mnli` | Text | `candidate_labels` (required), `multi_label` |
| Feature extraction (embeddings) | `sentence-transformers/all-MiniLM-L6-v2` | Text or array of texts | `normalize` |
| Token classification (entities) | `dslim/bert-base-NER` | Text | `aggregation_strategy` (e.g. `simple`) |
| Fill mask | `google-bert/bert-base-uncased` | Text with `[MASK]` | `top_k` |

The format of the answer depends on the task (see the examples below and the task pages of the Hugging Face docs).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use an upstream value in `inputs` through an expression, e.g. `{{ input.text }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `array` / `object` | The model's answer as returned by Hugging Face. |
| `error` | `Error` | `Hugging Face API error (Status: <code>): <message>` when Hugging Face refuses the request. |

### Output Examples

#### Summarization

```json
[
  {
    "summary_text": "The Eiffel Tower is 324 metres tall, about the same height as an 81-storey building. It was the first structure to reach a height of 300 metres."
  }
]
```

#### Zero-shot classification

```json
[
  {
    "label": "billing",
    "score": 0.912
  },
  {
    "label": "technical issue",
    "score": 0.061
  },
  {
    "label": "feedback",
    "score": 0.027
  }
]
```

#### Text classification

```json
[
  {
    "label": "POSITIVE",
    "score": 0.9998
  }
]
```

#### Feature extraction

An array of numbers (the embedding), e.g. 384 values for `all-MiniLM-L6-v2`; an array of arrays when `inputs` is an array of texts:

```json
[
  0.0423,
  -0.0187,
  0.0911,
  "..."
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a Hugging Face model
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Hugging Face Node:** Sends the input to the model.
3. **Log Node:** Displays the prediction.

### Example Configurations

#### Summarize a text

```json
{
  "apiKey": "{{ secrets.HF_TOKEN }}",
  "modelId": "facebook/bart-large-cnn",
  "inputs": "{{ input.article }}",
  "parameters": {
    "max_length": 120,
    "min_length": 30
  }
}
```

#### Route a support message

```json
{
  "apiKey": "{{ secrets.HF_TOKEN }}",
  "modelId": "facebook/bart-large-mnli",
  "inputs": "{{ input.message }}",
  "parameters": {
    "candidate_labels": [
      "billing",
      "technical issue",
      "feedback"
    ]
  }
}
```

#### Embed a text

```json
{
  "apiKey": "{{ secrets.HF_TOKEN }}",
  "modelId": "sentence-transformers/all-MiniLM-L6-v2",
  "inputs": "{{ input.text }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Use a **fine-grained** token with only the **Make calls to Inference Providers** permission.
- Inputs are sent to Hugging Face: do not send personal or confidential data unless your rules allow it.
- Each call uses Hugging Face credits: avoid unbounded loops.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Hugging Face API error (Status: 401): ...`
- **Cause:** The token is wrong or revoked.
- **Solution:** Create a new token and paste it without the `Bearer` prefix.

#### `Hugging Face API error (Status: 403): ...`
- **Cause:** The fine-grained token does not have **Make calls to Inference Providers**, or the model is gated (you must accept its license on its page first).
- **Solution:** Edit the token permissions, or accept the model's conditions on the Hub.

#### `Hugging Face API error (Status: 404): ...` / `410: ... no longer supported by provider hf-inference`
- **Cause:** HF Inference does not serve this model (any more).
- **Solution:** Pick a model listed under **Inference Providers → HF Inference** on the Hub.

#### `Hugging Face API error (Status: 400/422): ...`
- **Cause:** `inputs` or `parameters` do not match the model's task (e.g. no `candidate_labels` for zero-shot classification).
- **Solution:** Check the **Tasks** table and the model's page.

#### `Hugging Face API error (Status: 402): ...` / `429: ...`
- **Cause:** No credits left on the account, or rate limit reached.
- **Solution:** Check billing on huggingface.co, or space out the calls.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: HF Inference tasks, parameters and outputs |

<!-- /SECTION: changelog -->
