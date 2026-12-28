---
node_id: "agent"
title: "Agent"
description: "An AI agent that answers the input with a connected LLM and can call other nodes as tools."
category: "ai"
subcategory: "agents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - agent
  - ai
  - llm
  - tools
related_nodes:
  - anthropic-llm
  - amazon-bedrock-llm
  - openai-llm
  - chat-trigger
---

<!-- SECTION: header -->
# Agent

> **Category:** AI | **Type:** Agent Node

An AI agent that answers its input with a connected LLM, and can call other nodes of the workflow as **tools**.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Agent** node needs an **LLM node** (Anthropic LLM, Amazon Bedrock LLM, OpenAI LLM, Mistral LLM…) linked to its `llm` handle. Nodes linked to its `tool` handle become tools: the model decides when to call them, with which parameters, and uses their result in its answer.

The agent keeps the conversation in memory per `threadId`, so the next messages of the same thread see the previous ones.

### Key Features

- **Any LLM node:** the model comes from the node linked to the `llm` handle
- **Nodes as tools:** each node linked to `tool` becomes a tool (name = node label, description = node description)
- **Conversation memory:** history kept per `threadId` while the workflow runs
- **Chat ready:** with Chat Trigger, the answer is streamed live and can be stopped
- **Tracing:** each model turn and tool call is recorded when tracing is on

### Use Cases

- A chat assistant that answers questions about your data
- An agent that calls an HTTP Request, a database or an email node when needed
- Summarize, classify or rewrite the text sent by the previous node

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `systemPrompt` | `string` | ❌ No | — | Instructions given to the model before every message |
| `threadId` | `string` | ✅ Yes | — | Name of the conversation thread, e.g. `support-1`. Same value = same memory. |

### Connections

| Handle | Linked node | Required | Role |
|--------|-------------|----------|------|
| `llm` | One LLM node (type `agent-llm`) | ✅ Yes | The model the agent uses |
| `tool` | Any action node | ❌ No | Tools the model can call |
| `input` | Previous node | ✅ Yes | The message to answer |

The LLM must be an **LLM node** (e.g. [Anthropic LLM](/docs/anthropic-llm)). An **AI Chat** node (e.g. [AI Chat (xAI)](/docs/ai-chat-xai)) cannot be used as the agent's model.

### How the Input Is Read

- Text input: sent as is.
- From Chat Trigger: the `text` of the message.
- Any other input: sent as JSON text, e.g. `{"tick":1,"timestamp":…}`.

### Memory

The memory is kept **in the running workflow only**. It is lost when the workflow is stopped or restarted.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | The message to answer (see above) |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The final answer of the model |
| `error` | `object` | The error, or `{ name: "AbortError", message: "The reply was stopped.", partial }` when a chat reply is stopped |

### Output Example

```json
"The Green March was a mass march organized by Morocco in November 1975…"
```

With some models the answer is a list of content blocks instead of plain text.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Assistant with a System Prompt

```json
{
  "systemPrompt": "You are a history teacher. Answer in 5 short sentences.",
  "threadId": "history-1"
}
```

Link an LLM node to `llm`, and the question to `input`.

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

Set the Anthropic API key in the LLM node, then run the workflow.

### Common Patterns

- **Chat Trigger → Agent**: a chat assistant
- **Agent + tools (HTTP Request, database…)**: an agent that looks up data before it answers
- **Agent → Email / Slack**: send the answer

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `LLM node is required for agent setup`

**Cause:** No node is linked to the `llm` handle.

**Solution:** Add an LLM node and link it to `llm`.

#### `Failed to create instance of LLM node …`

**Cause:** The node linked to `llm` is not an LLM node (e.g. an AI Chat node).

**Solution:** Use an LLM node such as Anthropic LLM or OpenAI LLM.

#### The agent forgot the conversation

**Cause:** The workflow was restarted, or `threadId` changed.

**Solution:** Keep the same `threadId`. Memory does not survive a restart.

#### A tool is never called

**Cause:** Its label or description does not tell the model what it does.

**Solution:** Give the tool node a clear label and description, and mention it in `systemPrompt`.

#### Authentication errors

**Cause:** The key of the LLM node is wrong or missing.

**Solution:** Fix it in the LLM node.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Anthropic LLM](/docs/anthropic-llm) - Claude models for the agent
- [Amazon Bedrock LLM](/docs/amazon-bedrock-llm) - Bedrock models for the agent
- [OpenAI LLM](/docs/openai-llm) - OpenAI models for the agent
- [Chat Trigger](/docs/chat-trigger) - Start the agent from a chat

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
