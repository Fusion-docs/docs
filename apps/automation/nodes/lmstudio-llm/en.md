---
node_id: "lmstudio-llm"
title: "LM Studio LLM"
description: "Use a model running in LM Studio on your own machine as the language model of a Fusion agent."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - lm-studio
  - lmstudio
  - local
  - self-hosted
  - openai-compatible
  - llm
  - agent
  - generative-ai
related_nodes:
  - ai-chat-lmstudio
  - function
  - http-request
  - openai-llm
  - mistral-llm
---

<!-- SECTION: header -->
# LM Studio LLM

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** LLM Node

Use a model running in LM Studio on your own machine as the language model of a Fusion agent.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The LM Studio LLM node gives an **Agent** node its language model. Connect its `llm` port to the Agent's `llm` port: the agent then uses this model to read the user's request, decide which tools to call and write the answer.

The node creates the model with ChatOpenAI (`@langchain/openai`), pointed at the LM Studio local server from the parameters you set. The model is created once, when the workflow starts.

It can also be used on its own: text that arrives on its `input` is sent to the model, and the model's answer comes out on `success`. See [Inputs & Outputs](#inputs--outputs).

Requests go to:

```text
http://localhost:1234/v1
```

`localhost` means the machine where the workflow runs. If LM Studio runs on another machine, set `baseUrl` to that machine's address.

### Key Features

- **Local models:** the data stays on the machine that runs LM Studio
- **No API key needed:** the default value works
- **OpenAI-compatible server:** point `baseUrl` at any LM Studio instance
- **Retries and timeout** configurable per node
- **Two uses:** language model of an Agent, or direct text-in / text-out calls

### Use Cases

- Build agents that process confidential data without sending it to a cloud provider
- Test prompts on local models before moving to a hosted provider
- Run agents offline

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | No | `llama3` | Model name. See [Models](#models). |
| `apiKey` | `string` | No | `lm-studio` | API key. LM Studio does not check it, so any non-empty value works. Default: `lm-studio`. |
| `baseUrl` | `string` | No | `http://localhost:1234/v1` | URL of the LM Studio server (OpenAI-compatible, default port 1234). |
| `temperature` | `number` | No | — | Sampling temperature (0.0 to 2.0). Lower values give more focused answers, higher values more varied ones. When empty, the provider's default is used. |
| `systemPrompt` | `string` | No | — | System instructions / prompt. To give an agent its role and rules, use the **System Prompt** of the Agent node. |
| `maxTokens` | `number` | No | — | Maximum number of tokens to generate in one answer. |
| `timeout` | `number` | No | — | Request timeout in milliseconds. |
| `maxRetries` | `number` | No | `3` | How many times a failed request is retried. |

### Models

Set `model` to the exact model name used by LM Studio. Examples:

| Model | Description |
|-------|-------------|
| `llama3` | Meta Llama 3 |
| `mistral-7b-instruct` | Mistral 7B Instruct |
| `phi-3.5` | Microsoft Phi-3.5 |

Use the model identifier shown in LM Studio, and load the model and start the local server in LM Studio before running the workflow.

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
model: "llama3"
apiKey: "lm-studio"
```

Connect the node's `llm` port to an Agent. The agent answers with `llama3`.

### Example: Focused, Short Answers

```yaml
model: "llama3"
temperature: 0.2
maxTokens: 300
```

A low temperature and a token limit suit extraction, classification and short factual answers.

### Example: Server on Another Machine

```yaml
baseUrl: "http://192.168.1.50:1234/v1"
model: "llama3"
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

Manual Trigger starts the workflow, LM Studio LLM sends the data it receives to the model, and Log shows the model's answer.

```fusion-workflow
src: example.workflow.json
title: Call LM Studio LLM from a Manual Trigger
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **LM Studio LLM** sends its input to the model (see [Direct Use](#direct-use)).
3. **Log** shows the answer from the `success` output.

To use the model inside an agent instead, connect the node's `llm` port to the `llm` port of an **Agent** node.

### Common Patterns

- **Agent with tools:** LM Studio LLM → Agent ← tool nodes (HTTP Request, database…)
- **Direct call:** Function (build the prompt) → LM Studio LLM → Log
- **Provider switch:** replace this node with another LLM provider node to compare answers on the same Agent

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Connection refused / `fetch failed`

**Cause:** LM Studio is not running, or is not reachable at `baseUrl` from the machine that runs the workflow.

**Solution:** Start the LM Studio local server, check the port, and set `baseUrl` to an address the workflow runner can reach.

#### Model not found

**Cause:** The `model` name does not match a model loaded in LM Studio.

**Solution:** Load the model in LM Studio and copy its identifier.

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

- [AI Chat LM Studio](/docs/ai-chat-lmstudio) - Single chat completion with LM Studio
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
