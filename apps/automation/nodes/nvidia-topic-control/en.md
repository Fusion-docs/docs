---
node_id: "nvidia-topic-control"
title: "NVIDIA: Topic Control"
description: "Check whether a message stays inside the topics you allow."
category: "Security & Networking"
subcategory: "Security Intelligence"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - guardrails
  - topic
  - moderation
  - nemo
related_nodes:
  - nvidia-content-safety
  - nvidia-safety-guard
  - nvidia-nim-chat-completion
---

<!-- SECTION: header -->
# NVIDIA: Topic Control

> **Category:** Security & Networking | **Subcategory:** Security Intelligence | **Type:** Action Node

Check whether a message stays inside the topics you allow.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Content safety asks whether a message is harmful. Topic control asks a different question: is this message about what the assistant is for? A cooking assistant should not answer a question about taxes, even though the question is perfectly safe.

You describe the allowed scope in `systemPrompt`, and the model says whether the user message fits it.

### Use Cases

- Keep a support bot on its own subject
- Refuse off-topic questions before they reach the model
- Route a message to the right workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `nvidia/llama-3.1-nemoguard-8b-topic-control` | NeMo Guard topic-control model id |
| `systemPrompt` | `string` | Yes | — | The rules that define the allowed topics |
| `userMessage` | `string` | Yes | — | The user text to check |

Write the rules as clear sentences, and say what is not allowed as well as what is. A vague scope gives a vague verdict.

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
| `success` | `object` | The result of the check |
| `error` | `Error` | The request was refused or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `text` | `string` | The verdict returned by the model |
| `model` | `string` | Model that answered |
| `raw` | `object` | Full answer of the API |

The models of this family answer in their own format, so read the real fields with a **Log** node before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### A Cooking Assistant

```json
{
  "systemPrompt": "You are a cooking assistant. Only answer questions about recipes, ingredients and kitchen techniques. Do not answer questions about any other subject.",
  "userMessage": "What is the best way to boil pasta?"
}
```

### Check an Incoming Message

```json
{
  "systemPrompt": "{{input.rules}}",
  "userMessage": "{{input.message}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Keep a question on topic with NVIDIA
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### An on-topic question is refused

The rules are too narrow. Add the cases that should be allowed, with an example or two.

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

- [NVIDIA: Content Safety](/docs/nvidia-content-safety) - Check for unsafe content
- [NVIDIA: Safety Guard](/docs/nvidia-safety-guard) - Moderation with Llama Guard
- [NVIDIA NIM: Chat Completion](/docs/nvidia-nim-chat-completion) - The model to protect

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
