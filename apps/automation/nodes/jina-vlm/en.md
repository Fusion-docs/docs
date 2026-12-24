---
node_id: "jina-vlm"
title: "Jina AI VLM"
description: "Ask questions about images or chat with Jina VLM, a small multilingual vision-language model, through an OpenAI-compatible API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - jina-ai
  - vision
  - vlm
  - image
  - ai
related_nodes:
  - jina-classifier
  - jina-deep-search
  - jina-embeddings
---

<!-- SECTION: overview -->
# Jina AI VLM

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Ask questions about **images** (describe, read text, answer questions) or chat in text with **jina-vlm**, a small multilingual vision-language model. Messages follow the OpenAI chat format.

> jina-vlm is served on a **beta** endpoint (`api-beta-vlm.jina.ai`). The first call after a pause can fail while the model starts: retry after a few seconds.

### Use Cases

- **Image description:** Generate alt text or captions.
- **Documents:** Read text in photos, receipts or screenshots.
- **Visual QA:** Answer questions about a picture in many languages.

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
| `messages` | `array` | Yes | — | Conversation, ending with your question. Each item: `role` (`user` / `assistant`) and `content`: a string, or a list of parts `{ "type": "text", "text": "..." }` and `{ "type": "image_url", "imageUrl": { "url": "..." } }`. |
| `stream` | `boolean` | No | `false` | Keep `false` in workflows. |

The image `url` can be a public link or a base64 data URI (`data:image/jpeg;base64,...`). The model is always `jina-vlm`.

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
| `success` | `object` | The answer in OpenAI chat format: `choices[0].message.content` and `usage`. With `stream: true`: `{ "stream": true, "response": ... }` (not usable in a workflow). |
| `error` | `Error` | `Jina VLM API error: <details>`, with the error returned by Jina (e.g. code `401`, `402`, `422`, `429`). |

### Output Example

Describing a photo (shortened):

```json
{
  "id": "chatcmpl-8345d8ba13ad43e8",
  "object": "chat.completion",
  "created": 1765284603,
  "model": "jina-vlm",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "The image shows a large conference room with people listening to a speaker on stage."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 350,
    "completion_tokens": 20,
    "total_tokens": 370
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Describe an image
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jina AI VLM Node:** Answers about the image.
3. **Log Node:** Displays the result.

### Example Configurations

#### Describe an image

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "Describe this image in one sentence."
        },
        {
          "type": "image_url",
          "imageUrl": {
            "url": "https://example.com/photo.jpg"
          }
        }
      ]
    }
  ]
}
```

#### Text only

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "messages": [
    {
      "role": "user",
      "content": "What is the capital of Morocco?"
    }
  ]
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Images and texts are sent to Jina AI for processing. Do not send personal or confidential images unless your company allows it.
- The jina-vlm model is licensed CC-BY-NC for self-hosting; using the hosted API follows Jina's terms.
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

#### Error right after a pause
- **Cause:** The model is starting (cold start).
- **Solution:** Retry after a few seconds.

#### The image is ignored or an error says it cannot be read
- **Cause:** The URL is private or not an image, or the image part uses `image_url` instead of `imageUrl`.
- **Solution:** Use a public image URL or a base64 data URI, with the key `imageUrl`.

#### The output is `{ "stream": true, "response": {} }`
- **Cause:** `stream` is `true`.
- **Solution:** Set `stream` to `false`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
