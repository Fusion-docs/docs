---
node_id: "jina-classifier"
title: "Jina AI Classifier"
description: "Sort texts or images into your own labels with Jina AI zero-shot classification, without training a model."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - jina-ai
  - classification
  - zero-shot
  - ai
related_nodes:
  - jina-deep-search
  - jina-embeddings
  - jina-reader
---

<!-- SECTION: overview -->
# Jina AI Classifier

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Put **texts or images** into **labels you choose** (e.g. `positive` / `negative`, `bug` / `question` / `feature`). Jina AI compares each item with the labels using an embedding model: no training is needed (**zero-shot**). You can also use a classifier you trained on jina.ai by giving its ID.

### Use Cases

- **Support:** Route tickets or emails by topic.
- **Moderation:** Flag messages as spam, toxic or safe.
- **Feedback:** Classify reviews by sentiment.
- **Images:** Sort pictures by content (with `jina-clip-v2`).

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
| `model` | `enum` | Yes | `jina-embeddings-v3` | `jina-embeddings-v3` (text), `jina-clip-v2` (text and images) or `jina-embeddings-v4`. |
| `input` | `array` | Yes | — | Items to classify. Text: a string or `{ "text": "..." }`. Image: `{ "image": "<URL or base64>" }` (with `jina-clip-v2` / `jina-embeddings-v4`). |
| `labels` | `array` | Yes | — | Labels to choose from, e.g. `["positive", "negative"]`. |
| `classifierId` | `string` | No | — | ID of a classifier trained on jina.ai. Leave empty for zero-shot. |

With `jina-embeddings-v3`, give texts as plain strings.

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
| `success` | `object` | The Jina answer: `data` has one item per input with `prediction` (best label), `score` and `predictions` (score of every label); `usage.total_tokens` gives the tokens used. |
| `error` | `Error` | `Jina Classifier API error: <details>`, with the error returned by Jina (e.g. code `401`, `402`, `422`, `429`). |

### Output Example

Two texts, labels `positive` / `negative`:

```json
{
  "usage": {
    "total_tokens": 19
  },
  "data": [
    {
      "object": "classification",
      "index": 0,
      "prediction": "positive",
      "score": 0.81,
      "predictions": [
        {
          "label": "positive",
          "score": 0.81
        },
        {
          "label": "negative",
          "score": 0.19
        }
      ]
    },
    {
      "object": "classification",
      "index": 1,
      "prediction": "negative",
      "score": 0.77,
      "predictions": [
        {
          "label": "positive",
          "score": 0.23
        },
        {
          "label": "negative",
          "score": 0.77
        }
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
title: Classify feedback
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jina AI Classifier Node:** Classifies the items.
3. **Log Node:** Displays the result.

### Example Configurations

#### Sentiment of reviews

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "model": "jina-embeddings-v3",
  "input": [
    "The delivery was fast and the product is great",
    "The app keeps crashing"
  ],
  "labels": [
    "positive",
    "negative"
  ]
}
```

#### Images

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "model": "jina-clip-v2",
  "input": [
    {
      "image": "https://example.com/photo1.jpg"
    }
  ],
  "labels": [
    "cat",
    "dog",
    "car"
  ]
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
- **Cause:** Wrong input type for the model, e.g. an image with `jina-embeddings-v3`, or `{ "text": ... }` objects with `jina-embeddings-v3`.
- **Solution:** Use plain strings with `jina-embeddings-v3`, and `jina-clip-v2` for images.

#### Predictions look random
- **Cause:** Labels are vague or too close to each other.
- **Solution:** Use short, clear and different labels, e.g. `billing question` instead of `billing`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
