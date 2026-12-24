---
node_id: "nvidia-nim-code-generation"
title: "NVIDIA NIM: Code Generation"
description: "Generate code from an instruction with a code model hosted on NVIDIA NIM."
category: "Generative AI & LLMs"
subcategory: "NVIDIA Upcoming"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - nim
  - code
  - llm
  - ai
related_nodes:
  - nvidia-nim-chat-completion
  - nvidia-code-embed
  - function
---

<!-- SECTION: header -->
# NVIDIA NIM: Code Generation

> **Category:** Generative AI & LLMs | **Subcategory:** NVIDIA Upcoming | **Type:** Action Node

Generate code from an instruction with a code model hosted on [NVIDIA NIM](https://build.nvidia.com/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node sends a coding task to a model trained on code, such as `qwen/qwen2.5-coder-32b-instruct`, and returns the answer as text. The answer often contains a Markdown code block, so clean it before writing it to a file.

### Use Cases

- Draft a script or a function from a description
- Convert a snippet from one language to another
- Generate a query or a configuration file

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `qwen/qwen2.5-coder-32b-instruct` | Code model id, e.g. `meta/codellama-70b` |
| `prompt` | `string` | Yes | — | The coding task |
| `language` | `string` | No | — | Target language, e.g. `python`, `ts` |
| `temperature` | `number` | No | `0.2` | Randomness, from 0 to 2. Lower is more focused |
| `topP` | `number` | No | `1` | Only use the most likely words, from 0 to 1 |
| `maxTokens` | `number` | No | `2048` | Maximum length of the answer, in tokens |

`language` only tells the model which language to use. The node does not check the code and does not run it.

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

### A Python Function

```json
{
  "model": "qwen/qwen2.5-coder-32b-instruct",
  "prompt": "Write a function that reverses a string.",
  "language": "python"
}
```

### Remove the Code Fence

Add a **Function** node after this one:

```javascript
const match = input.text.match(/```[a-z]*\n([\s\S]*?)```/);
return match ? match[1] : input.text;
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Generate a function with NVIDIA NIM
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The answer contains explanations around the code

Ask for the code only in the prompt, or remove the text with a **Function** node as shown above.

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

- [NVIDIA NIM: Chat Completion](/docs/nvidia-nim-chat-completion) - General chat models
- [NVIDIA: Code Embed](/docs/nvidia-code-embed) - Embeddings for code search
- [Function](/docs/function) - Run JavaScript inside the workflow

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
