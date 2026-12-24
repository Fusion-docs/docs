---
node_id: "nvidia-content-safety"
title: "NVIDIA: Content Safety"
description: "Check a text for unsafe content with NVIDIA NeMo Guard."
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
  - nemo
related_nodes:
  - nvidia-safety-guard
  - nvidia-topic-control
  - nvidia-jailbreak-detect
---

<!-- SECTION: header -->
# NVIDIA: Content Safety

> **Category:** Security & Networking | **Subcategory:** Security Intelligence | **Type:** Action Node

Check a text for unsafe content with NVIDIA NeMo Guard.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node sends a message to a NeMo Guard content-safety model, which says whether the text is safe and which categories were matched. Put it before the model that answers the user, and stop the workflow when the verdict is unsafe.

It checks the user message, and the assistant answer too when you give one.

### Use Cases

- Filter messages before sending them to a chat model
- Check the answer of a model before showing it
- Keep a record of refused messages

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `nvidia/llama-3.1-nemoguard-8b-content-safety` | NeMo Guard content-safety model id |
| `userMessage` | `string` | Yes | — | The user text to check |
| `assistantMessage` | `string` | No | — | The answer of the model, to check as well |

A safety model is a help, not a guarantee. It can miss unsafe text and it can flag text that is fine, so keep a human review for decisions that matter.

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

### Check a Message

```json
{
  "userMessage": "How do I bake a chocolate cake?"
}
```

### Check a Question and Its Answer

```json
{
  "userMessage": "{{input.question}}",
  "assistantMessage": "{{input.answer}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check a message with NVIDIA Content Safety
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The verdict arrives as plain text

The model writes its answer in its own format. Read `text`, or `raw` for the complete answer, and parse it with a **Function** node.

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

- [NVIDIA: Safety Guard](/docs/nvidia-safety-guard) - Moderation with Llama Guard
- [NVIDIA: Topic Control](/docs/nvidia-topic-control) - Keep a conversation on topic
- [NVIDIA: Jailbreak Detection](/docs/nvidia-jailbreak-detect) - Detect prompt attacks

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
