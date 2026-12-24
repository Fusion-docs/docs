---
node_id: "nvidia-safety-guard"
title: "NVIDIA: Safety Guard"
description: "Moderate a message, and the answer to it, with a Llama Guard model on NVIDIA."
category: "Security & Networking"
subcategory: "Security Intelligence"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - safety
  - moderation
  - guardrails
  - llama-guard
related_nodes:
  - nvidia-content-safety
  - nvidia-topic-control
  - nvidia-nim-chat-completion
---

<!-- SECTION: header -->
# NVIDIA: Safety Guard

> **Category:** Security & Networking | **Subcategory:** Security Intelligence | **Type:** Action Node

Moderate a message, and the answer to it, with a Llama Guard model hosted on NVIDIA.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node is the Llama Guard version of the safety check: it reads a user message, and the assistant answer when you give one, and says whether they break a safety policy.

**Content Safety** and **Safety Guard** do the same job with different model families. Try both on your own data and keep the one that fits.

### Use Cases

- Add a guardrail around a chat workflow
- Moderate what users send to a public bot
- Check the answer of a model before it is published

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `meta/llama-guard-4-12b` | Moderation model id |
| `userMessage` | `string` | Yes | — | The user text to moderate |
| `assistantMessage` | `string` | No | — | The answer of the model, to moderate as well |

Llama Guard answers with a short verdict, usually a word such as safe or unsafe followed by the categories that were matched.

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

### Moderate a Question

```json
{
  "userMessage": "How do I change a flat tyre?"
}
```

### Stop the Workflow When It Is Unsafe

Add a **Function** node after this one:

```javascript
if (!/^\s*safe/i.test(input.text)) {
  throw new Error("Message refused by the safety guard");
}
return input;
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Moderate a message with NVIDIA Safety Guard
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### Everything comes back as safe

Check that `userMessage` is really filled. An empty field is read as an empty message, which is always safe.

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

- [NVIDIA: Content Safety](/docs/nvidia-content-safety) - Moderation with NeMo Guard
- [NVIDIA: Topic Control](/docs/nvidia-topic-control) - Keep a conversation on topic
- [NVIDIA NIM: Chat Completion](/docs/nvidia-nim-chat-completion) - The model to protect

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
