---
node_id: "ollama-llm"
title: "Ollama LLM"
description: "Use a model served by Ollama on your own machine or server as the language model of a Fusion agent."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - ollama
  - local
  - self-hosted
  - llama
  - llm
  - agent
  - generative-ai
related_nodes:
  - ai-chat-ollama
  - function
  - http-request
  - openai-llm
  - mistral-llm
---

<!-- SECTION: header -->
# Ollama LLM

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** LLM Node

Use a model served by Ollama on your own machine or server as the language model of a Fusion agent.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The Ollama LLM node gives an **Agent** node its language model. Connect its `llm` port to the Agent's `llm` port: the agent then uses this model to read the user's request, decide which tools to call and write the answer.

The node creates the model with ChatOllama (`@langchain/ollama`) from the parameters you set. The model is created once, when the workflow starts.

It can also be used on its own: text that arrives on its `input` is sent to the model, and the model's answer comes out on `success`. See [Inputs & Outputs](#inputs--outputs).

Requests go to:

```text
http://localhost:11434
```

`localhost` means the machine where the workflow runs. If Ollama runs on another machine, set `baseUrl` to that machine's address.

### Key Features

- **Local models:** the data stays on the machine that runs Ollama
- **No API key**
- **Any pulled model:** use the name shown by `ollama list`, with or without a tag
- **Two uses:** language model of an Agent, or direct text-in / text-out calls

### Use Cases

- Build agents that process confidential data on your own infrastructure
- Run agents offline or in an air-gapped network
- Try many open models quickly with `ollama pull`

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | No | `llama3.1` | Model name. See [Models](#models). |
| `baseUrl` | `string` | No | `http://localhost:11434` | URL of the Ollama server. |
| `temperature` | `number` | No | — | Sampling temperature. Lower values give more focused answers, higher values more varied ones. When empty, the model's default is used. |
| `systemPrompt` | `string` | No | — | System instructions / prompt. To give an agent its role and rules, use the **System Prompt** of the Agent node. |
| `numPredict` | `number` | No | — | Maximum number of tokens to generate (Ollama's name for `maxTokens`). |

### Models

Set `model` to the exact model name used by Ollama. Examples:

| Model | Description |
|-------|-------------|
| `llama3.1` | Meta Llama 3.1 |
| `llama3.1:8b` | Meta Llama 3.1, 8B tag |
| `mistral` | Mistral 7B |
| `gemma2` | Google Gemma 2 |
| `qwen2.5` | Qwen 2.5 |

The model must already be pulled on the Ollama server, e.g. `ollama pull llama3.1`.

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
model: "llama3.1"
baseUrl: "http://localhost:11434"
```

Connect the node's `llm` port to an Agent. The agent answers with `llama3.1`.

### Example: Focused, Short Answers

```yaml
model: "llama3.1"
temperature: 0.2
numPredict: 300
```

A low temperature and a token limit suit extraction, classification and short factual answers.

### Example: Server on Another Machine

```yaml
baseUrl: "http://192.168.1.50:11434"
model: "llama3.1"
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

Manual Trigger starts the workflow, Ollama LLM sends the data it receives to the model, and Log shows the model's answer.

```fusion-workflow
src: example.workflow.json
title: Call Ollama LLM from a Manual Trigger
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Ollama LLM** sends its input to the model (see [Direct Use](#direct-use)).
3. **Log** shows the answer from the `success` output.

To use the model inside an agent instead, connect the node's `llm` port to the `llm` port of an **Agent** node.

### Common Patterns

- **Agent with tools:** Ollama LLM → Agent ← tool nodes (HTTP Request, database…)
- **Direct call:** Function (build the prompt) → Ollama LLM → Log
- **Provider switch:** replace this node with another LLM provider node to compare answers on the same Agent

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Connection refused / `fetch failed`

**Cause:** Ollama is not running, or is not reachable at `baseUrl` from the machine that runs the workflow.

**Solution:** Start Ollama (`ollama serve`), check the port, and set `baseUrl` to an address the workflow runner can reach.

#### Model not found

**Cause:** The `model` name does not match a model pulled on the Ollama server.

**Solution:** Run `ollama list` and copy the exact name, or `ollama pull <model>`.

#### `LLM node is required for agent setup`

**Cause:** The node is not connected to the Agent's `llm` port.

**Solution:** Draw the connection from this node's `llm` port to the Agent's `llm` port.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AI Chat Ollama](/docs/ai-chat-ollama) - Single chat completion with Ollama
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
