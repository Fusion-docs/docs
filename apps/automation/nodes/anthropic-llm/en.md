---
node_id: "anthropic-llm"
title: "Anthropic LLM"
description: "Use an Anthropic Claude model as the model of an Agent."
category: "ai"
subcategory: "llm"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - anthropic
  - claude
  - llm
  - agent
related_nodes:
  - agent
  - amazon-bedrock-llm
  - openai-llm
---

<!-- SECTION: header -->
# Anthropic LLM

> **Category:** AI | **Type:** Agent LLM Node

Use an [Anthropic](https://www.anthropic.com) **Claude** model as the model of an **Agent**.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Anthropic LLM** node gives a Claude model to an [Agent](/docs/agent): link it to the agent's `llm` handle. The agent then uses Claude to answer and to decide which tools to call.

It can also run alone: it then sends its input to Claude and returns the answer text.

### Key Features

- **Claude models:** choose the model by name
- **Settings:** temperature, maximum length, timeout
- **Retries:** failed requests are retried

### Use Cases

- Power a chat assistant with Claude
- Build an agent that calls tools to answer
- Summarize or analyze long texts

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | ❌ No | `claude-3-5-sonnet-latest` | Model name, e.g. `claude-opus-4-5`, `claude-sonnet-4-5`, `claude-haiku-4-5` |
| `apiKey` | `string` | ❌ No* | — | Anthropic API key. *If empty, the server's `ANTHROPIC_API_KEY` is used. |
| `temperature` | `number` | ❌ No | — | Randomness of the answer (0 to 1) |
| `maxTokens` | `number` | ❌ No | — | Maximum length of the answer |
| `timeout` | `number` | ❌ No | — | Request timeout, in ms |
| `maxRetries` | `number` | ❌ No | `3` | Retries for failed requests |
| `systemPrompt` | `string` | ❌ No | — | See the note below |

> **Note:** in this version `systemPrompt` of this node is not sent to the model. Put your instructions in the **Agent**'s `systemPrompt`.

Check the model names available to your account in the Anthropic Console: the default `claude-3-5-sonnet-latest` may be retired. Prefer a current model, e.g. `claude-sonnet-4-5`.

### API Key

Create a key in the [Anthropic Console](https://console.anthropic.com) → **API Keys**, and store it in Fusion's **Secrets** vault.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Connections

| Handle | Linked to | Description |
|--------|-----------|-------------|
| `llm` | An Agent's `llm` handle | Gives the model to the agent |

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Only when the node runs alone: text, or any value sent as JSON text |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | Only when the node runs alone: the answer of the model |
| `error` | `object` | The error, e.g. `authentication_error` |

When the node is linked to an Agent, the answer comes out of the **Agent**.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Claude Sonnet

```json
{
  "model": "claude-sonnet-4-5",
  "apiKey": "{{ secrets.ANTHROPIC_API_KEY }}",
  "temperature": 0.3,
  "maxTokens": 1024
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Agent with an Anthropic LLM
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Function** returns the question.
3. **Agent** answers it with the **Anthropic LLM** linked to its `llm` handle.
4. **Log** shows the answer.

Set your Anthropic API key, then run the workflow.

### Common Patterns

- **Chat Trigger → Agent + Anthropic LLM**: a chat assistant
- **Agent + Anthropic LLM + HTTP Request as a tool**: an agent that fetches data before it answers

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `authentication_error` / `401`

**Cause:** Wrong or missing API key.

**Solution:** Set `apiKey`, or `ANTHROPIC_API_KEY` on the server.

#### `not_found_error` on the model

**Cause:** The model name is wrong or retired.

**Solution:** Use a current model, e.g. `claude-sonnet-4-5`.

#### `rate_limit_error` / `429`

**Cause:** The limit of your Anthropic plan is reached.

**Solution:** Wait, raise `maxRetries`, or upgrade the plan.

#### The instructions of `systemPrompt` are ignored

**Cause:** This node does not send its `systemPrompt`.

**Solution:** Use the Agent's `systemPrompt`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Agent](/docs/agent) - AI agent that uses this model
- [Amazon Bedrock LLM](/docs/amazon-bedrock-llm) - Claude and other models on AWS
- [OpenAI LLM](/docs/openai-llm) - OpenAI models for the agent

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
