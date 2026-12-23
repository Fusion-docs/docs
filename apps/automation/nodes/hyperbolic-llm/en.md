---
node_id: "hyperbolic-llm"
title: "Hyperbolic LLM"
description: "Use open models hosted by Hyperbolic (Llama, DeepSeek, Qwen…) as the language model of a Fusion agent."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - hyperbolic
  - open-models
  - openai-compatible
  - llm
  - agent
  - generative-ai
related_nodes:
  - ai-chat-hyperbolic
  - function
  - http-request
  - openai-llm
  - mistral-llm
---

<!-- SECTION: header -->
# Hyperbolic LLM

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** LLM Node

Use open models hosted by Hyperbolic (Llama, DeepSeek, Qwen…) as the language model of a Fusion agent.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The Hyperbolic LLM node gives an **Agent** node its language model. Connect its `llm` port to the Agent's `llm` port: the agent then uses this model to read the user's request, decide which tools to call and write the answer.

The node creates the model with ChatOpenAI (`@langchain/openai`), pointed at the Hyperbolic API from the parameters you set. The model is created once, when the workflow starts.

It can also be used on its own: text that arrives on its `input` is sent to the model, and the model's answer comes out on `success`. See [Inputs & Outputs](#inputs--outputs).

Requests go to:

```text
https://api.hyperbolic.xyz/v1
```

### Key Features

- **Open models:** Llama, DeepSeek, Qwen and the rest of the Hyperbolic catalogue
- **OpenAI-compatible:** the endpoint can be changed with `baseUrl`
- **Retries and timeout** configurable per node
- **Two uses:** language model of an Agent, or direct text-in / text-out calls

### Use Cases

- Run an agent on DeepSeek V3 or Qwen 2.5 72B without hosting them
- Compare open models on the same agent
- Generate long-form content with large open models

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | No | `meta-llama/Meta-Llama-3.1-70B-Instruct` | Model name. See [Models](#models). |
| `apiKey` | `string` | Yes | — | Hyperbolic API key. Create one in the [Hyperbolic app](https://app.hyperbolic.xyz/settings). |
| `baseUrl` | `string` | No | `https://api.hyperbolic.xyz/v1` | Base URL of the Hyperbolic API (OpenAI-compatible). |
| `temperature` | `number` | No | — | Sampling temperature (0.0 to 2.0). Lower values give more focused answers, higher values more varied ones. When empty, the provider's default is used. |
| `systemPrompt` | `string` | No | — | System instructions / prompt. To give an agent its role and rules, use the **System Prompt** of the Agent node. |
| `maxTokens` | `number` | No | — | Maximum number of tokens to generate in one answer. |
| `timeout` | `number` | No | — | Request timeout in milliseconds. |
| `maxRetries` | `number` | No | `3` | How many times a failed request is retried. |

### Models

Set `model` to the exact model name used by Hyperbolic. Examples:

| Model | Description |
|-------|-------------|
| `meta-llama/Meta-Llama-3.1-70B-Instruct` | Meta Llama 3.1 70B Instruct |
| `deepseek-ai/DeepSeek-V3` | DeepSeek V3 |
| `Qwen/Qwen2.5-72B-Instruct` | Qwen 2.5 72B Instruct |

The list of available models is on the [Hyperbolic website](https://hyperbolic.xyz).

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
model: "meta-llama/Meta-Llama-3.1-70B-Instruct"
apiKey: "{{secrets.HYPERBOLIC_API_KEY}}"
```

Connect the node's `llm` port to an Agent. The agent answers with `meta-llama/Meta-Llama-3.1-70B-Instruct`.

### Example: Focused, Short Answers

```yaml
model: "meta-llama/Meta-Llama-3.1-70B-Instruct"
temperature: 0.2
maxTokens: 300
```

A low temperature and a token limit suit extraction, classification and short factual answers.

### Example: Custom Endpoint

```yaml
baseUrl: "https://api.hyperbolic.xyz/v1"
model: "meta-llama/Meta-Llama-3.1-70B-Instruct"
```

`baseUrl` accepts any OpenAI-compatible endpoint, for example a proxy in front of Hyperbolic.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

Manual Trigger starts the workflow, Hyperbolic LLM sends the data it receives to the model, and Log shows the model's answer.

```fusion-workflow
src: example.workflow.json
title: Call Hyperbolic LLM from a Manual Trigger
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Hyperbolic LLM** sends its input to the model (see [Direct Use](#direct-use)).
3. **Log** shows the answer from the `success` output.

To use the model inside an agent instead, connect the node's `llm` port to the `llm` port of an **Agent** node.

### Common Patterns

- **Agent with tools:** Hyperbolic LLM → Agent ← tool nodes (HTTP Request, database…)
- **Direct call:** Function (build the prompt) → Hyperbolic LLM → Log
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

**Solution:** Copy the exact model name from the Hyperbolic model list.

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

- [AI Chat Hyperbolic](/docs/ai-chat-hyperbolic) - Single chat completion with Hyperbolic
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
