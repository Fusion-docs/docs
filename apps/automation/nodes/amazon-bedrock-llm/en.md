---
node_id: "amazon-bedrock-llm"
title: "Amazon Bedrock LLM"
description: "Use a model hosted on Amazon Bedrock (Claude, Nova, Mistral, Llama…) as the model of an Agent."
category: "ai"
subcategory: "llm"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - aws
  - bedrock
  - llm
  - agent
related_nodes:
  - agent
  - anthropic-llm
  - openai-llm
---

<!-- SECTION: header -->
# Amazon Bedrock LLM

> **Category:** AI | **Type:** Agent LLM Node

Use a model hosted on [Amazon Bedrock](https://aws.amazon.com/bedrock/) (Claude, Nova, Mistral, Llama…) as the model of an **Agent**.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Amazon Bedrock LLM** node gives a Bedrock model to an [Agent](/docs/agent): link it to the agent's `llm` handle. It uses the Bedrock **Converse** API, so the same node works with every Bedrock chat model.

It can also run alone: it then sends its input to the model and returns the answer text.

### Key Features

- **Many models:** Anthropic Claude, Amazon Nova, Mistral, Meta Llama… on Bedrock
- **AWS credentials:** access key, or the server's own AWS credentials
- **Retries:** failed requests are retried

### Use Cases

- Run an agent on your AWS account, in your region
- Use Claude or Nova without a separate provider account
- Keep AI traffic inside AWS

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | ❌ No | `anthropic.claude-3-5-sonnet-20241022-v2:0` | Bedrock model ID, e.g. `amazon.nova-pro-v1:0`, `mistral.mistral-large-2407-v1:0` |
| `region` | `string` | ❌ No* | — | AWS region, e.g. `us-east-1`. *If empty, the server's `AWS_REGION` is used. |
| `accessKeyId` | `string` | ❌ No | — | AWS access key ID |
| `secretAccessKey` | `string` | ❌ No | — | AWS secret access key |
| `sessionToken` | `string` | ❌ No | — | Only for temporary credentials (STS) |
| `temperature` | `number` | ❌ No | — | Randomness of the answer (0 to 1) |
| `maxTokens` | `number` | ❌ No | — | Maximum length of the answer |
| `maxRetries` | `number` | ❌ No | `3` | Retries for failed requests |
| `systemPrompt` | `string` | ❌ No | — | See the note below |

The access key is used only when **both** `accessKeyId` and `secretAccessKey` are set. Otherwise the node uses the credentials of the Fusion server (environment variables, IAM role, profile).

> **Note:** in this version `systemPrompt` of this node is not sent to the model. Put your instructions in the **Agent**'s `systemPrompt`.

### AWS Setup

1. In the Bedrock console of your region, open **Model access** and enable the model.
2. Give the IAM user or role the `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` permissions.
3. Some models must be called with an **inference profile** ID, e.g. `us.anthropic.claude-3-5-sonnet-20241022-v2:0`. Use the ID shown in the Bedrock console.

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
| `error` | `object` | The error, e.g. `AccessDeniedException` |

When the node is linked to an Agent, the answer comes out of the **Agent**.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Claude on Bedrock with an Access Key

```json
{
  "model": "anthropic.claude-3-5-sonnet-20241022-v2:0",
  "region": "us-east-1",
  "accessKeyId": "{{ secrets.AWS_ACCESS_KEY_ID }}",
  "secretAccessKey": "{{ secrets.AWS_SECRET_ACCESS_KEY }}",
  "temperature": 0.3,
  "maxTokens": 1024
}
```

### Example: Amazon Nova with the Server's IAM Role

```json
{
  "model": "amazon.nova-pro-v1:0",
  "region": "us-east-1"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Agent with an Amazon Bedrock LLM
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Function** returns the question.
3. **Agent** answers it with the **Amazon Bedrock LLM** linked to its `llm` handle.
4. **Log** shows the answer.

Set the region and the AWS keys in the LLM node, then run the workflow.

### Common Patterns

- **Chat Trigger → Agent + Bedrock LLM**: a chat assistant on AWS
- **Agent + Bedrock LLM + AWS nodes as tools**: an agent that works on your AWS resources

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Region is missing`

**Cause:** `region` is empty and the server has no `AWS_REGION`.

**Solution:** Set `region`.

#### `AccessDeniedException: You don't have access to the model…`

**Cause:** The model is not enabled in **Model access**, or the IAM policy lacks `bedrock:InvokeModel`.

**Solution:** Enable the model in the Bedrock console of this region, and check the policy.

#### `ValidationException: Invocation of model ID … with on-demand throughput isn't supported`

**Cause:** The model must be called through an inference profile.

**Solution:** Use the profile ID, e.g. `us.anthropic.claude-3-5-sonnet-20241022-v2:0`.

#### `UnrecognizedClientException` / `The security token included in the request is invalid`

**Cause:** Wrong keys, or an expired session token.

**Solution:** Check `accessKeyId`, `secretAccessKey` and `sessionToken`.

#### The instructions of `systemPrompt` are ignored

**Cause:** This node does not send its `systemPrompt`.

**Solution:** Use the Agent's `systemPrompt`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Agent](/docs/agent) - AI agent that uses this model
- [Anthropic LLM](/docs/anthropic-llm) - Claude through the Anthropic API
- [OpenAI LLM](/docs/openai-llm) - OpenAI models for the agent

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
