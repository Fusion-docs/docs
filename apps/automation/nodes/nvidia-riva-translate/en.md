---
node_id: "nvidia-riva-translate"
title: "NVIDIA Riva: Translate"
description: "Translate a text between two languages with a model hosted on NVIDIA."
category: "Generative AI & LLMs"
subcategory: "NVIDIA Upcoming"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - translation
  - language
  - riva
  - ai
related_nodes:
  - nvidia-nim-chat-completion
  - deepl
  - libre-translate
---

<!-- SECTION: header -->
# NVIDIA Riva: Translate

> **Category:** Generative AI & LLMs | **Subcategory:** NVIDIA Upcoming | **Type:** Action Node

Translate a text between two languages with a model hosted on NVIDIA.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The translation is done by an instruction model, not by a dedicated translation engine, so the result reads naturally but can vary slightly between two runs. For a strict, repeatable translation, a service such as DeepL is a better fit.

Set `sourceLanguage` to `auto` when you do not know the language of the text.

### Use Cases

- Translate incoming messages into the language of your team
- Prepare content in several languages
- Read a document written in a language you do not speak

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://integrate.api.nvidia.com/v1` | NVIDIA API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `model` | `string` | Yes | `meta/llama-3.2-3b-instruct` | Instruction model used for the translation |
| `text` | `string` | Yes | — | The text to translate |
| `sourceLanguage` | `string` | Yes | `en` | Language code or name, or `auto` to detect |
| `targetLanguage` | `string` | Yes | `fr` | Language code or name, e.g. `fr`, `en`, `de` |
| `maxTokens` | `number` | No | `1024` | Maximum length of the translation, in tokens |

A translation is often longer than the original. If the end is missing, raise `maxTokens`.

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
| `success` | `object` | The translated text |
| `error` | `Error` | The request was refused or failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `text` | `string` | The translation |
| `model` | `string` | Model that answered |
| `usage` | `object` | Token counts |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### English to French

```json
{
  "text": "Good morning, how are you?",
  "sourceLanguage": "en",
  "targetLanguage": "fr"
}
```

### Detect the Language

```json
{
  "text": "{{input.message}}",
  "sourceLanguage": "auto",
  "targetLanguage": "en"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Translate a sentence with NVIDIA Riva
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The answer contains a comment around the translation

The model sometimes adds a short note. Keep only the translated text with a **Function** node, or use a dedicated translation node.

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

- [NVIDIA NIM: Chat Completion](/docs/nvidia-nim-chat-completion) - The same models for other tasks
- [DeepL](/docs/deepl) - A dedicated translation service
- [LibreTranslate](/docs/libre-translate) - An open-source translation service

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
