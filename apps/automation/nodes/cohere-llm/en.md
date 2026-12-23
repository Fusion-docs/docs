---
node_id: "cohere-llm"
title: "Cohere LLM"
description: "Use Cohere's Command models as the language model of a Fusion agent."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - cohere
  - command-r
  - llm
  - agent
  - generative-ai
related_nodes:
  - ai-chat-cohere
  - function
  - http-request
  - openai-llm
  - mistral-llm
---

<!-- SECTION: header -->
# Cohere LLM

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** LLM Node

Use Cohere's Command models as the language model of a Fusion agent.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The Cohere LLM node gives an **Agent** node its language model. Connect its `llm` port to the Agent's `llm` port: the agent then uses this model to read the user's request, decide which tools to call and write the answer.

The node creates the model with ChatCohere (`@langchain/cohere`) from the parameters you set. The model is created once, when the workflow starts.

It can also be used on its own: text that arrives on its `input` is sent to the model, and the model's answer comes out on `success`. See [Inputs & Outputs](#inputs--outputs).

### Key Features

- **Command models:** `command-r-plus` by default, any Cohere chat model by name
- **Retries and timeout** configurable per node
- **Two uses:** language model of an Agent, or direct text-in / text-out calls

### Use Cases

- Answer customer questions with an agent backed by Command R+
- Summarise or classify text with tool-using agents
- Compare Cohere with other providers on the same agent

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | No | `command-r-plus` | Model name. See [Models](#models). |
| `apiKey` | `string` | Yes | — | Cohere API key. Create one in the [Cohere dashboard](https://dashboard.cohere.com/api-keys). |
| `temperature` | `number` | No | — | Sampling temperature (0.0 to 2.0). Lower values give more focused answers, higher values more varied ones. When empty, the provider's default is used. |
| `systemPrompt` | `string` | No | — | System instructions / prompt. To give an agent its role and rules, use the **System Prompt** of the Agent node. |
| `maxTokens` | `number` | No | — | Maximum number of tokens to generate in one answer. |
| `timeout` | `number` | No | — | Request timeout in milliseconds. |
| `maxRetries` | `number` | No | `3` | How many times a failed request is retried. |

### Models

Set `model` to the exact model name used by Cohere. Examples:

| Model | Description |
|-------|-------------|
| `command-r-plus` | Cohere's larger Command R model |
| `command-r` | Smaller, faster Command R model |
| `command` | Command model |
| `command-light` | Lightweight Command model |

The list of available models is on the [Cohere website](https://cohere.com).

### API Key

Store the key as a workflow secret and reference it in `apiKey`, rather than typing it in the node.

> ⚠️ Never save a real API key inside a workflow file. Exported workflow JSON is often committed to Git.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### With an Agent

| Port | Connection | Description |
|------|------------|-------------|
| `llm` | Agent connection | Connect to the `llm` port of an **Agent** node. The agent uses this model. |

In this setup the user's request goes to the Agent's `input`, and the answer comes out of the Agent's `success` output.

### Direct Use

| Port | Type | Description |
|------|------|-------------|
| `input` | any | Text to send to the model. A string is sent as is; any other value is sent as its JSON text. |
| `success` | `string` | The model's answer |
| `error` | `Error` | The request failed |

Example: the input `"What is the capital of Morocco?"` gives on `success`:

```json
"The capital of Morocco is Rabat."
```

Token usage, model and temperature of each call are recorded in the workflow trace.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Agent with Default Settings

```yaml
model: "command-r-plus"
apiKey: "{{secrets.COHERE_API_KEY}}"
```

Connect the node's `llm` port to an Agent. The agent answers with `command-r-plus`.

### Example: Focused, Short Answers

```yaml
model: "command-r-plus"
temperature: 0.2
maxTokens: 300
```

A low temperature and a token limit suit extraction, classification and short factual answers.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

Manual Trigger starts the workflow, Cohere LLM sends the data it receives to the model, and Log shows the model's answer.

```fusion-workflow
src: example.workflow.json
title: Call Cohere LLM from a Manual Trigger
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Cohere LLM** sends its input to the model (see [Direct Use](#direct-use)).
3. **Log** shows the answer from the `success` output.

To use the model inside an agent instead, connect the node's `llm` port to the `llm` port of an **Agent** node.

### Common Patterns

- **Agent with tools:** Cohere LLM → Agent ← tool nodes (HTTP Request, database…)
- **Direct call:** Function (build the prompt) → Cohere LLM → Log
- **Provider switch:** replace this node with another LLM provider node to compare answers on the same Agent

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `401` / Unauthorized

**Cause:** The API key or token is missing, wrong or revoked.

**Solution:** Check the key and that the secret resolves.

#### `404` / Model not found

**Cause:** The `model` name is not available for this account.

**Solution:** Copy the exact model name from the Cohere model list.

#### `429` / Rate limit

**Cause:** Too many requests, or quota reached.

**Solution:** Space out executions, or raise your plan's limits. Failed requests are retried up to `maxRetries` times.

#### `LLM node is required for agent setup`

**Cause:** The node is not connected to the Agent's `llm` port.

**Solution:** Draw the connection from this node's `llm` port to the Agent's `llm` port.

#### The request times out

**Cause:** The model takes longer than `timeout` to answer.

**Solution:** Raise `timeout`, lower `maxTokens`, or choose a faster model.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AI Chat Cohere](/docs/ai-chat-cohere) - Single chat completion with Cohere
- [Function](/docs/function) - Build the question or prompt
- [HTTP Request](/docs/http-request) - Give the agent web or API access
- [OpenAI LLM](/docs/openai-llm) - OpenAI models for agents
- [Mistral LLM](/docs/mistral-llm) - Mistral models for agents

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
