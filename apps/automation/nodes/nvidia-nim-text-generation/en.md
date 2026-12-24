---
node_id: "nvidia-nim-text-generation"
title: "NVIDIA NIM: Text Generation"
description: "Generate text from a single prompt with a model hosted on NVIDIA NIM."
category: "Generative AI & LLMs"
subcategory: "NVIDIA Upcoming"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - nim
  - llm
  - text
  - ai
related_nodes:
  - nvidia-nim-chat-completion
  - nvidia-nim-code-generation
  - mistral-llm
---

<!-- SECTION: header -->
# NVIDIA NIM: Text Generation

> **Category:** Generative AI & LLMs | **Subcategory:** NVIDIA Upcoming | **Type:** Action Node

Generate text from a single prompt with a model hosted on [NVIDIA NIM](https://build.nvidia.com/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node sends one prompt and returns the text that the model writes. There is no system prompt: everything goes in `prompt`. For a system prompt, use **NVIDIA NIM: Chat Completion**.

### Use Cases

- Write a short description or a message from data in the workflow
- Reformulate a text
- Produce a quick draft to review later

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `meta/llama-3.1-8b-instruct` | Model id used for the generation |
| `prompt` | `string` | Yes | — | The prompt to complete |
| `temperature` | `number` | No | `0.7` | Randomness, from 0 to 2. Lower is more focused |
| `topP` | `number` | No | `1` | Only use the most likely words, from 0 to 1 |
| `maxTokens` | `number` | No | `1024` | Maximum length of the answer, in tokens |

The default `temperature` is higher than in **Chat Completion**, so the same prompt gives more varied answers. Lower it for stable results.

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
| `success` | `object` | The answer of the model |
| `error` | `Error` | The request was refused or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `text` | `string` | The generated text |
| `model` | `string` | Model that answered |
| `usage` | `object` | Token counts of the request and the answer |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### One Sentence

```json
{
  "model": "meta/llama-3.1-8b-instruct",
  "prompt": "Write one short sentence about renewable energy.",
  "maxTokens": 128
}
```

### Stable Output

```json
{
  "model": "meta/llama-3.1-8b-instruct",
  "prompt": "List three fruits, separated by commas.",
  "temperature": 0,
  "maxTokens": 64
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate a sentence with NVIDIA NIM
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The answer changes at every run

Lower `temperature`. At `0` the model gives the most predictable answer.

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

- [NVIDIA NIM: Chat Completion](/docs/nvidia-nim-chat-completion) - Adds a system prompt
- [NVIDIA NIM: Code Generation](/docs/nvidia-nim-code-generation) - Generate code
- [Mistral LLM](/docs/mistral-llm) - The same idea with Mistral models

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
