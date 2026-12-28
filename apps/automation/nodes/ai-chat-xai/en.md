---
node_id: "ai-chat-xai"
title: "AI Chat (xAI)"
description: "Send a message to an xAI Grok chat model and get its answer."
category: "ai"
subcategory: "chat-models"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - xai
  - grok
  - chat
  - llm
related_nodes:
  - xai-llm
  - ai-chat-openai
  - agent
---

<!-- SECTION: header -->
# AI Chat (xAI)

> **Category:** AI | **Type:** Action Node

Send a message to an [xAI](https://x.ai) **Grok** chat model and get its answer.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AI Chat (xAI)** node sends its input to a Grok model and returns the answer. It works alone, as a normal action node: no Agent is needed.

To give Grok to an **Agent**, use [xAI LLM](/docs/xai-llm) instead: an AI Chat node cannot be linked to an agent.

### Key Features

- **Grok models:** choose the model by name
- **Flexible input:** text, a list of messages, or an object with `content` / `message` / `prompt`
- **System message:** instructions sent before the input
- **Streaming:** optional, the chunks are joined into one answer

### Use Cases

- Summarize or translate the text of the previous node
- Classify a message or extract information from it
- Write a reply draft

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | ❌ No | `grok-2-latest` | Grok model name |
| `apiKey` | `string` | ❌ No* | — | xAI API key. *If empty, the `XAI_API_KEY` variable of the Fusion server is used. |
| `systemMessage` | `string` | ❌ No | — | Instructions sent before the input |
| `temperature` | `number` | ❌ No | — | Randomness of the answer |
| `maxTokens` | `number` | ❌ No | — | Maximum length of the answer |
| `topP` | `number` | ❌ No | — | Nucleus sampling |
| `streaming` | `boolean` | ❌ No | `false` | Read the answer in chunks, then join them |
| `maxConcurrency` | `number` | ❌ No | — | Maximum parallel requests |
| `timeout` | `number` | ❌ No | — | Request timeout, in ms |

Check the models your xAI account can use in the xAI console: the default `grok-2-latest` may not be available anymore.

### How the Input Is Read

| Input | Sent to the model |
|-------|-------------------|
| Text | One user message |
| List of `{ role, content }`, or `{ messages: [...] }` | The messages in order (`system`, `assistant`/`ai`, others = user) |
| Object with `content`, `message` or `prompt` | That value, as one user message |
| Any other object | The object as JSON text |

### API Key

Create a key in the [xAI console](https://console.x.ai) and store it in Fusion's **Secrets** vault.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | The message(s) to send (see above) |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer (see below) |
| `error` | `object` | Emitted when the key is missing or the API call fails |

### Output Example

Without streaming:

```json
{
  "success": true,
  "provider": "xai",
  "content": "Here is a short summary…",
  "responseMessage": { "...": "full LangChain message" },
  "usage": null,
  "model": "grok-2-latest"
}
```

With `streaming: true`:

```json
{
  "success": true,
  "provider": "xai",
  "content": "Here is a short summary…",
  "chunks": 42,
  "streaming": true
}
```

`usage` is often `null` with xAI: the token counts are in `responseMessage.usage_metadata`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Summarize a Text

```json
{
  "model": "grok-2-latest",
  "apiKey": "{{ secrets.XAI_API_KEY }}",
  "systemMessage": "Summarize the text in 3 bullet points.",
  "temperature": 0.3
}
```

Input: `{ "content": "<text to summarize>" }`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Chat with xAI Grok
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Function** returns the question.
3. **AI Chat (xAI)** sends it to Grok.
4. **Log** shows the answer.

Set your xAI API key, then run the workflow.

### Common Patterns

- **Webhook → AI Chat (xAI) → Email**: answer incoming requests
- **RSS → AI Chat (xAI) → Slack**: post summaries of new articles

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Error about a missing API key

**Cause:** `apiKey` is empty and the server has no `XAI_API_KEY`.

**Solution:** Set `apiKey`.

#### `401` / `403`

**Cause:** Wrong key, or no credit on the xAI account.

**Solution:** Check the key and the billing in the xAI console.

#### `404` / model not found

**Cause:** The model name is wrong or retired (e.g. `grok-2-latest`).

**Solution:** Set `model` to a model listed in your xAI console.

#### The model answers the JSON of the input

**Cause:** The input object has no `content`, `message` or `prompt`.

**Solution:** Send text, or an object with one of these fields.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [xAI LLM](/docs/xai-llm) - Grok as the model of an Agent
- [AI Chat (OpenAI)](/docs/ai-chat-openai) - The same node for OpenAI
- [Agent](/docs/agent) - AI agent with tools

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
