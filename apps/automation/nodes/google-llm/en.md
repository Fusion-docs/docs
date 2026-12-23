---
node_id: "google-llm"
title: "Google LLM"
description: "Use Google's Gemini models as the language model of a Fusion agent."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - google
  - gemini
  - llm
  - agent
  - generative-ai
related_nodes:
  - ai-chat-google
  - function
  - http-request
  - openai-llm
  - mistral-llm
---

<!-- SECTION: header -->
# Google LLM

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** LLM Node

Use Google's Gemini models as the language model of a Fusion agent.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The Google LLM node gives an **Agent** node its language model. Connect its `llm` port to the Agent's `llm` port: the agent then uses this model to read the user's request, decide which tools to call and write the answer.

The node creates the model with ChatGoogle (`@langchain/google-gauth`), with streaming on from the parameters you set. The model is created once, when the workflow starts.

It can also be used on its own: text that arrives on its `input` is sent to the model, and the model's answer comes out on `success`. See [Inputs & Outputs](#inputs--outputs).

### Key Features

- **Gemini models:** `gemini-pro` by default, any Gemini model by name
- **Streaming:** the model's answer is received as a stream
- **Tool schemas adapted for Gemini** by the Agent node
- **Retries and timeout** configurable per node
- **Two uses:** language model of an Agent, or direct text-in / text-out calls

### Use Cases

- Build an assistant on Gemini Flash for fast, low-cost answers
- Process long documents with Gemini 1.5 Pro's large context
- Give an agent tools (HTTP Request, databases…) and let Gemini call them

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | No | `gemini-pro` | Model name. See [Models](#models). |
| `apiKey` | `string` | Yes | — | Google AI API key. Create one in [Google AI Studio](https://aistudio.google.com/apikey). |
| `temperature` | `number` | No | — | Sampling temperature (0.0 to 2.0). Lower values give more focused answers, higher values more varied ones. When empty, the provider's default is used. |
| `systemPrompt` | `string` | No | — | System instructions / prompt. To give an agent its role and rules, use the **System Prompt** of the Agent node. |
| `maxTokens` | `number` | No | — | Maximum number of tokens to generate in one answer. |
| `timeout` | `number` | No | — | Request timeout in milliseconds. |
| `maxRetries` | `number` | No | `3` | How many times a failed request is retried. |

### Models

Set `model` to the exact model name used by Google. Examples:

| Model | Description |
|-------|-------------|
| `gemini-pro` | Gemini Pro |
| `gemini-1.5-pro` | Gemini 1.5 Pro, long context |
| `gemini-1.5-flash` | Gemini 1.5 Flash, fast and light |
| `gemini-2.5-flash` | Gemini 2.5 Flash |

The list of available models is on the [Google website](https://ai.google.dev).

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
model: "gemini-pro"
apiKey: "{{secrets.GOOGLE_API_KEY}}"
```

Connect the node's `llm` port to an Agent. The agent answers with `gemini-pro`.

### Example: Focused, Short Answers

```yaml
model: "gemini-pro"
temperature: 0.2
maxTokens: 300
```

A low temperature and a token limit suit extraction, classification and short factual answers.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

Manual Trigger starts the workflow, Google LLM sends the data it receives to the model, and Log shows the model's answer.

```fusion-workflow
src: example.workflow.json
title: Call Google LLM from a Manual Trigger
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Google LLM** sends its input to the model (see [Direct Use](#direct-use)).
3. **Log** shows the answer from the `success` output.

To use the model inside an agent instead, connect the node's `llm` port to the `llm` port of an **Agent** node.

### Common Patterns

- **Agent with tools:** Google LLM → Agent ← tool nodes (HTTP Request, database…)
- **Direct call:** Function (build the prompt) → Google LLM → Log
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

**Solution:** Copy the exact model name from the Google model list.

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

- [AI Chat Google](/docs/ai-chat-google) - Single chat completion with Google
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
