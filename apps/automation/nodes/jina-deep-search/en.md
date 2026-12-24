---
node_id: "jina-deep-search"
title: "Jina AI DeepSearch"
description: "Ask a question and let Jina AI DeepSearch search the web, read pages and reason over several rounds before answering with sources."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - jina-ai
  - search
  - research
  - llm
  - ai
related_nodes:
  - jina-classifier
  - jina-embeddings
  - jina-reader
---

<!-- SECTION: overview -->
# Jina AI DeepSearch

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Ask a **question** that needs research. **DeepSearch** searches the web, reads pages and reasons over several rounds, then gives an **answer with its sources**. The API follows the OpenAI chat format (`messages`, `choices`).

> A DeepSearch answer can take **tens of seconds** and use **many tokens** (often several hundred thousand). Use it for research questions, not for simple lookups (use **Jina AI Search** for those).

### Use Cases

- **Research:** Answer complex questions with cited sources.
- **Reports:** Collect facts about a company, a product or a topic.
- **Structured data:** Get a JSON answer that follows your schema.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Jina AI API key, sent as `Authorization: Bearer <key>`. |

Get a key at **jina.ai** (a free key comes with free tokens). The same key works for every Jina AI node; usage is counted in tokens from one shared balance.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `model` | `string` | Yes | `jina-deepsearch-v1` | Model name. |
| `messages` | `array` | Yes | — | Conversation, ending with the question: items `{ "role": "user" \| "assistant", "content": "..." }`. |
| `stream` | `boolean` | No | `true` | **Set to `false`** in workflows so the node returns the full answer (see Troubleshooting). |
| `reasoningEffort` | `enum` | No | — | `low`, `medium` or `high`. Higher is slower and uses more tokens. |
| `budgetTokens` | `number` | No | — | Maximum tokens to spend. |
| `maxAttempts` | `number` | No | — | Maximum attempts to answer. |
| `noDirectAnswer` | `boolean` | No | — | Always search, even for easy questions. |
| `maxReturnedUrls` | `number` | No | — | Maximum number of sources in the answer. |
| `responseFormat` | `object` | No | — | Force a JSON answer: `{ "type": "json_schema", "jsonSchema": { ... } }`. |
| `boostHostnames` | `array` | No | — | Sites to prefer, e.g. `["wikipedia.org"]`. |
| `badHostnames` | `array` | No | — | Sites to never use. |
| `onlyHostnames` | `array` | No | — | Use only these sites. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.text }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | With `stream: false`: the answer in OpenAI chat format (`choices[0].message.content`), plus the sources (`visitedURLs`, `readURLs`) and `usage`. With `stream: true`: `{ "stream": true, "response": ... }` (not usable in a workflow). |
| `error` | `Error` | `Jina DeepSearch API error: <details>`, with the error returned by Jina (e.g. code `401`, `402`, `422`, `429`). |

### Output Example

With `stream: false` (shortened):

```json
{
  "id": "1735040000000",
  "object": "chat.completion",
  "created": 1735040000,
  "model": "jina-deepsearch-v1",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Elastic completed its acquisition of Jina AI in October 2025 [^1]. ...",
        "type": "text"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 120000,
    "completion_tokens": 2400,
    "total_tokens": 122400
  },
  "visitedURLs": [
    "https://www.elastic.co/blog/...",
    "https://jina.ai/news/..."
  ],
  "readURLs": [
    "https://www.elastic.co/blog/..."
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Research a question
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jina AI DeepSearch Node:** Researches and answers the question.
3. **Log Node:** Displays the result.

### Example Configurations

#### Research question with sources

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "model": "jina-deepsearch-v1",
  "messages": [
    {
      "role": "user",
      "content": "Who owns Jina AI today and since when?"
    }
  ],
  "stream": false,
  "reasoningEffort": "low",
  "maxReturnedUrls": 5
}
```

#### Only official sites

```json
{
  "apiKey": "{{ secrets.JINA_API_KEY }}",
  "model": "jina-deepsearch-v1",
  "messages": [
    {
      "role": "user",
      "content": "What are the current Jina Reader rate limits?"
    }
  ],
  "stream": false,
  "onlyHostnames": [
    "jina.ai"
  ]
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Questions are sent to Jina AI and the answer is built from public web pages: check important facts in the sources (`readURLs`).
<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `... API error: {"code":401, ...}`
- **Cause:** Missing, wrong or revoked API key.
- **Solution:** Copy the key again from jina.ai.

#### `... API error: {"code":402, ...}` / insufficient balance
- **Cause:** The token balance of the key is used up.
- **Solution:** Top up the key on jina.ai, or use another key.

#### `... API error: {"code":429, ...}`
- **Cause:** Rate limit of the key reached.
- **Solution:** Slow down the workflow, e.g. with a Delay node in loops.

#### The output is `{ "stream": true, "response": {} }` with no answer
- **Cause:** `stream` is `true` (the default), so the answer is sent in parts that the workflow cannot read.
- **Solution:** Set `stream` to `false`.

#### The node is slow or times out
- **Cause:** DeepSearch reads many pages before answering.
- **Solution:** Use `reasoningEffort: low`, set `budgetTokens` or `maxAttempts`, or ask a narrower question.

#### The token balance drops fast
- **Cause:** Each answer can use hundreds of thousands of tokens.
- **Solution:** Set `budgetTokens`, and use **Jina AI Search** for simple questions.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
