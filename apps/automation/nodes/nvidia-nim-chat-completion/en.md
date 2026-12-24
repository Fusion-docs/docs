---
node_id: "nvidia-nim-chat-completion"
title: "NVIDIA NIM: Chat Completion"
description: "Send a prompt to a model hosted on NVIDIA NIM and get the answer."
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
  - chat
  - ai
related_nodes:
  - nvidia-nim-text-generation
  - nvidia-nim-code-generation
  - ai-chat-openai
---

<!-- SECTION: header -->
# NVIDIA NIM: Chat Completion

> **Category:** Generative AI & LLMs | **Subcategory:** NVIDIA Upcoming | **Type:** Action Node

Send a prompt to a model hosted on [NVIDIA NIM](https://build.nvidia.com/) and get the answer.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

NVIDIA NIM hosts open models (Llama, Nemotron, Mistral and others) behind an endpoint that follows the OpenAI format. This node sends a system prompt and a user prompt, and returns the text of the answer.

Use **Chat Completion** when you want to set the behaviour of the model with a system prompt. For a single prompt, **NVIDIA NIM: Text Generation** is simpler.

### Use Cases

- Summarize or rewrite a text inside a workflow
- Classify or tag incoming messages
- Answer a question from data collected by earlier nodes

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `meta/llama-3.1-8b-instruct` | Model id, e.g. `nvidia/llama-3.1-nemotron-70b-instruct` |
| `systemPrompt` | `string` | No | — | Instructions that set the behaviour of the model |
| `prompt` | `string` | Yes | — | The message to send |
| `temperature` | `number` | No | `0.2` | Randomness, from 0 to 2. Lower is more focused |
| `topP` | `number` | No | `1` | Only use the most likely words, from 0 to 1 |
| `maxTokens` | `number` | No | `1024` | Maximum length of the answer, in tokens |

The model id is the one shown on the model page at build.nvidia.com, for example `meta/llama-3.1-8b-instruct`. Copy it exactly, including the part before the slash.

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

### Short Answer

```json
{
  "model": "meta/llama-3.1-8b-instruct",
  "systemPrompt": "Answer in one sentence.",
  "prompt": "What is a workflow engine?",
  "maxTokens": 128
}
```

### Summarize the Previous Node

```json
{
  "model": "meta/llama-3.1-8b-instruct",
  "systemPrompt": "Summarize the text in three bullet points.",
  "prompt": "{{input.text}}"
}
```

### Use Only the Text

Add a **Function** node after this one:

```javascript
return input.text;
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Ask a question with NVIDIA NIM
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The answer is cut in the middle

`maxTokens` is too small. Raise it.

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

- [NVIDIA NIM: Text Generation](/docs/nvidia-nim-text-generation) - One prompt, no system prompt
- [NVIDIA NIM: Code Generation](/docs/nvidia-nim-code-generation) - Generate code
- [OpenAI Chat](/docs/ai-chat-openai) - The same idea with OpenAI models

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
