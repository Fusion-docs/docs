---
node_id: "openai-like-llm"
title: "OpenAI-like LLM"
description: "Use any OpenAI-compatible chat completion endpoint (OpenAI, Azure, vLLM, OpenRouter, Ollama, a proxy…) as the language model of a Fusion agent."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - openai
  - openai-compatible
  - vllm
  - azure
  - openrouter
  - reasoning
  - llm
  - agent
  - generative-ai
related_nodes:
  - ai-chat-openai-like
  - function
  - http-request
  - openai-llm
  - mistral-llm
---

<!-- SECTION: header -->
# OpenAI-like LLM

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** LLM Node

Use any OpenAI-compatible chat completion endpoint as the language model of a Fusion agent: OpenAI, Azure OpenAI, vLLM, SGLang, llama.cpp, OpenRouter, Ollama, Fireworks or your own proxy.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The OpenAI-like LLM node gives an **Agent** node its language model. Connect its `llm` port to the Agent's `llm` port: the agent then uses this model to read the user's request, decide which tools to call and write the answer.

The node creates the model with ChatOpenAI (`@langchain/openai`), pointed at `baseUrl`. The model is created once, when the workflow starts. Requests go to:

```text
<baseUrl>/chat/completions
```

It can also be used on its own: text that arrives on its `input` is sent to the model, and the model's answer comes out on `success`. See [Inputs & Outputs](#inputs--outputs).

### Key Features

- **Any OpenAI-compatible server:** set `baseUrl` and `model`
- **Optional API key:** with an empty key, requests are sent without an `Authorization` header, for servers that need none (vLLM, llama.cpp, a local proxy)
- **Thinking control:** turn a model's reasoning on or off, or choose its effort level, in the field the server reads
- **Model reasoning shown:** when the server returns the model's reasoning in a `reasoning` field, the node passes it on so the agent can display it
- **Retries and timeout** configurable per node
- **Two uses:** language model of an Agent, or direct text-in / text-out calls

### Use Cases

- Run an agent on a self-hosted model served by vLLM or llama.cpp
- Use Azure OpenAI, OpenRouter or Fireworks through one node
- Route agent traffic through a company proxy or gateway
- Turn reasoning off for fast answers, or set it to `high` for hard problems

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | No | `gpt-4.1-mini` | Model name as exposed by the endpoint |
| `apiKey` | `string` | No | — | API key for the endpoint. Leave empty for servers that need no key. |
| `baseUrl` | `string` | No | `https://api.openai.com/v1` | Base URL of any OpenAI-compatible `/v1` endpoint |
| `temperature` | `number` | No | — | Sampling temperature (0.0 to 2.0). When empty, the server's default is used. |
| `systemPrompt` | `string` | No | — | System instructions / prompt. To give an agent its role and rules, use the **System Prompt** of the Agent node. |
| `maxTokens` | `number` | No | — | Maximum number of tokens to generate in one answer |
| `timeout` | `number` | No | — | Request timeout in milliseconds |
| `maxRetries` | `number` | No | `3` | How many times a failed request is retried |
| `thinking` | `enum` | No | `default` | Whether the model thinks before it answers: `default`, `off`, `on`, `low`, `medium` or `high` |
| `serverType` | `enum` | No | — | Which server this is, so `thinking` is sent in the field it reads: `openai`, `vllm`, `openrouter` or `ollama`. Shown when `thinking` is not `default`. |

### Base URL Examples

| Server | `baseUrl` |
|--------|-----------|
| OpenAI | `https://api.openai.com/v1` |
| Azure OpenAI | `https://<resource>.openai.azure.com/openai/v1` |
| OpenRouter | `https://openrouter.ai/api/v1` |
| Ollama | `http://localhost:11434/v1` |
| vLLM / SGLang | `http://<host>:8000/v1` |
| llama.cpp server | `http://<host>:8080/v1` |

`localhost` means the machine where the workflow runs.

### API Key

- **With a key:** it is sent as `Authorization: Bearer <apiKey>`.
- **Without a key:** the request is sent with no `Authorization` header.

Store keys as workflow secrets and reference them in `apiKey`.

> ⚠️ Never save a real API key inside a workflow file. Exported workflow JSON is often committed to Git.

### Thinking

`default` sends nothing: the server decides. Any other value adds one field to the request, chosen by `serverType`:

| `serverType` | Field sent | `off` | `on` | `low` / `medium` / `high` |
|--------------|------------|-------|------|---------------------------|
| `openai` (OpenAI, Azure, Groq) | `reasoning_effort` | `"none"` | `"medium"` | the same level |
| `ollama` | `reasoning_effort` | `"none"` | `"medium"` | the same level |
| `vllm` (vLLM, SGLang, llama.cpp) | `chat_template_kwargs.enable_thinking` | `false` | `true` | `true` |
| `openrouter` | `reasoning` | `{ "enabled": false }` | `{ "enabled": true }` | `{ "effort": "<level>" }` |

`serverType` can be left empty for these base URLs, which are recognised automatically:

| Base URL | Recognised as |
|----------|---------------|
| `api.openai.com` or `*.openai.azure.com` | `openai` |
| `openrouter.ai` | `openrouter` |
| any host on port `11434` | `ollama` |

For any other base URL, choose `serverType` when `thinking` is not `default`.

Notes:

- `off` needs a model that can stop thinking. For o-series and `gpt-5` models, use `low`.
- vLLM-type servers only use on and off: `low`, `medium` and `high` all mean on.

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

### Example: OpenAI

```yaml
model: "gpt-4.1-mini"
apiKey: "{{secrets.OPENAI_API_KEY}}"
baseUrl: "https://api.openai.com/v1"
```

### Example: Self-hosted vLLM, No Key, Thinking Off

```yaml
model: "Qwen/Qwen3-8B"
apiKey: ""
baseUrl: "http://10.0.0.12:8000/v1"
thinking: "off"
serverType: "vllm"
```

The request carries `"chat_template_kwargs": { "enable_thinking": false }` and no `Authorization` header.

### Example: OpenRouter with High Reasoning Effort

```yaml
model: "deepseek/deepseek-r1"
apiKey: "{{secrets.OPENROUTER_API_KEY}}"
baseUrl: "https://openrouter.ai/api/v1"
thinking: "high"
```

`serverType` is recognised from the base URL; the request carries `"reasoning": { "effort": "high" }`.

### Example: Local Ollama

```yaml
model: "qwen3"
baseUrl: "http://localhost:11434/v1"
thinking: "on"
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

Manual Trigger starts the workflow, OpenAI-like LLM sends the data it receives to the model, and Log shows the model's answer.

```fusion-workflow
src: example.workflow.json
title: Call OpenAI-like LLM from a Manual Trigger
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **OpenAI-like LLM** sends its input to the model (see [Direct Use](#direct-use)).
3. **Log** shows the answer from the `success` output.

To use the model inside an agent instead, connect the node's `llm` port to the `llm` port of an **Agent** node.

### Common Patterns

- **Agent with tools:** OpenAI-like LLM → Agent ← tool nodes (HTTP Request, database…)
- **Self-hosted agent:** OpenAI-like LLM (vLLM, no key) → Agent, for data that must stay on your servers
- **Direct call:** Function (build the prompt) → OpenAI-like LLM → Log
- **Provider switch:** change `baseUrl` and `model` to compare servers on the same Agent

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Choose a Server Type to set Thinking: ...`

**Cause:** `thinking` is not `default` and the base URL is not one that is recognised automatically.

**Solution:** Set `serverType` to the kind of server behind `baseUrl`.

#### `400` with `thinking` set

**Cause:** The model does not accept the requested level — for example `off` on an o-series or `gpt-5` model.

**Solution:** Use `low`, or set `thinking` back to `default`.

#### `401` / Unauthorized

**Cause:** The server needs a key and `apiKey` is empty or wrong.

**Solution:** Set the key, and check that the secret resolves.

#### `404` / Model not found

**Cause:** `model` is not served at `baseUrl`, or `baseUrl` is missing its `/v1` path.

**Solution:** Check the model name the server exposes (`GET <baseUrl>/models`) and the base URL.

#### Connection refused / `fetch failed`

**Cause:** The server is not reachable at `baseUrl` from the machine that runs the workflow.

**Solution:** Check the host, the port and that the server is running.

#### `LLM node is required for agent setup`

**Cause:** The node is not connected to the Agent's `llm` port.

**Solution:** Draw the connection from this node's `llm` port to the Agent's `llm` port.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AI Chat OpenAI-like](/docs/ai-chat-openai-like) - Single chat completion with an OpenAI-compatible endpoint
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
