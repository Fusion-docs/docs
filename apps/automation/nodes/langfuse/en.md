---
node_id: "langfuse"
title: "Langfuse"
description: "Send traces, read observations, score runs, and manage prompts and datasets in Langfuse."
category: "AI & LLM"
subcategory: "observability"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - langfuse
  - llm
  - observability
  - tracing
  - evaluation
  - prompts
related_nodes:
  - helicone
  - performance-prompt
  - agent
---

<!-- SECTION: overview -->
# Langfuse

> **Category:** AI & LLM Observability &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Langfuse**, the open-source LLM engineering platform (tracing, evaluation, prompt management, datasets), through its public API. Send traces of your AI workflows, read the observations Langfuse recorded, score them, manage prompts and build evaluation datasets. Pick a **Resource**, then one of its operations; only the fields of that operation are shown.

### Use Cases

- **Tracing:** Log each run of an AI workflow (input, output, user, session) as a Langfuse trace.
- **Evaluation:** Score a trace (correctness, user feedback, an LLM-as-judge result) right after the answer is produced.
- **Prompt management:** Read the production version of a prompt before calling a model, or publish a new version from a workflow.
- **Datasets:** Add good or bad answers to a dataset to build test sets for experiments.
- **Reporting:** Read the latest generations and their usage and send them to a sheet or a dashboard.

### Resources and operations

| Resource | Operations |
|----------|------------|
| `trace` | `create`, `delete` |
| `observation` | `getAll`, `get` |
| `score` | `getAll`, `get`, `create`, `delete` |
| `prompt` | `getAll`, `get`, `create` |
| `dataset` | `getAll`, `get`, `create` |
| `datasetItem` | `getAll`, `get`, `create`, `delete` |
| `project` | `get` (project of the keys) |

> The node uses the current Langfuse APIs: traces are sent over OpenTelemetry (`/api/public/otel/v1/traces`), observations are read with Observations API v2 and scores with Scores API v3. The older `/traces`, `/observations` and `/sessions` endpoints were removed from Langfuse Cloud in November 2026.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `host` | `string` | No | `https://cloud.langfuse.com` (EU, default), `https://us.cloud.langfuse.com` (US), `https://jp.cloud.langfuse.com` (Japan), `https://hipaa.cloud.langfuse.com`, or your self-hosted URL (Langfuse v4). |
| `publicKey` | `string` | Yes | Project public key (`pk-lf-...`). |
| `secretKey` | `string` | Yes | Project secret key (`sk-lf-...`). |

Create the keys in Langfuse: **Project Settings → API Keys → Create new API keys**. The node sends them as Basic auth. Deleting traces needs a key with the `traces:delete` permission.

### Resource and operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | `trace` (default), `observation`, `score`, `prompt`, `dataset`, `datasetItem` or `project`. |
| `<resource>Operation` | `enum` | Yes | The operation for that resource, e.g. `scoreOperation`. |
| `id` | `string` | get, delete | ID of the trace (32 hex characters), observation, score or dataset item. |

### Trace (create)

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `string` | Trace name. Default `fusion-trace`. |
| `userId` | `string` | User of the trace. |
| `sessionId` | `string` | Session that groups several traces (e.g. a chat conversation). |
| `input` / `output` | `string` | JSON or plain text. |
| `tags` | `string` | Comma-separated tags. |
| `release` / `version` | `string` | Release and version of your app. |
| `metadataJson` | `string` | Extra data, e.g. `{"env": "prod"}`. |

The node creates one trace with one span and returns its `id` (trace ID) and `observationId`. Langfuse processes traces in the background: they show up after a few seconds.

### Observation (getAll / get)

| Parameter | Type | Description |
|-----------|------|-------------|
| `traceId` | `string` | Only observations of this trace. |
| `sessionId` | `string` | Only observations of this session. |
| `name` / `userId` | `string` | Filter on name or user. |
| `observationType` | `enum` | `any`, `GENERATION`, `SPAN` or `EVENT`. |
| `fields` | `string` | Field groups: `core`, `basic`, `io`, `usage`, `model`, `trace_context`. Default `core,basic,io,usage`. |
| `filterJson` | `string` | Extra Langfuse filter conditions, e.g. `[{"type": "string", "column": "environment", "operator": "=", "value": "production"}]`. |
| `fromTimestamp` / `toTimestamp` | `string` | Time window (ISO or `YYYY-MM-DD`). Default: the last 30 days. |

### Score

| Parameter | Type | Description |
|-----------|------|-------------|
| `traceId` | `string` | Create: trace to score (required). getAll: only scores of this trace. |
| `observationId` | `string` | Create: observation inside the trace to score. |
| `scoreName` | `string` | Create: name of the score, e.g. `correctness` (required). |
| `value` | `string` | Create: a number, `true`/`false`/`1`/`0`, or a text label (required). |
| `dataType` | `enum` | `auto` (number → NUMERIC, text → CATEGORICAL), `NUMERIC`, `BOOLEAN` or `CATEGORICAL`. |
| `comment` | `string` | Create: why this score was given. |
| `name` | `string` | getAll: score names, comma-separated. |
| `sessionId` | `string` | getAll: only scores of this session (when no trace is given). |

### Prompt

| Parameter | Type | Description |
|-----------|------|-------------|
| `promptName` | `string` | Name of the prompt (required for get and create). |
| `promptVersion` | `number` | Get: version to read. |
| `promptLabel` | `string` | Get: label to read (default `production`). getAll: filter on label. |
| `promptType` | `enum` | Create: `text` (default) or `chat`. |
| `promptText` | `string` | Create: template with `{{variables}}`; for chat, a JSON array of messages. |
| `labels` | `string` | Create: comma-separated labels, e.g. `production`. |
| `configJson` | `string` | Create: model config, e.g. `{"model": "gpt-4o-mini"}`. |
| `commitMessage` | `string` | Create: note about this version. |

### Dataset and dataset item

| Parameter | Type | Description |
|-----------|------|-------------|
| `datasetName` | `string` | Dataset to read, create or add to. |
| `description` | `string` | Dataset create: description. |
| `input` | `string` | Item create: input (JSON or text, required). |
| `expectedOutput` | `string` | Item create: expected output. |
| `traceId` | `string` | Item create: trace the item comes from. |
| `metadataJson` | `string` | Extra data. |

### Lists

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `returnAll` | `boolean` | `false` | Read every page instead of stopping at `limit`. |
| `limit` | `number` | `50` | Maximum number of results. |
| `queryJson` | `string` | | Other query parameters of the Langfuse API, e.g. `{"environment": "production"}`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, resource, operation, data }`, plus `count` (and `total` when Langfuse gives it) for lists. |
| `error` | `Error` | Missing field, bad JSON, or the Langfuse error (e.g. `Langfuse API error (401): ...`). |

#### Trace → create

```json
{
  "success": true,
  "resource": "trace",
  "operation": "create",
  "data": {
    "created": true,
    "id": "5cc9f370c5114902c02ac953006425c5",
    "observationId": "d9f304cd14790d0b",
    "name": "support-bot",
    "userId": "user-42",
    "sessionId": "chat-1001"
  }
}
```

#### Score → create

```json
{
  "success": true,
  "resource": "score",
  "operation": "create",
  "data": {
    "created": true,
    "id": "ac8017f1-c8f3-468b-aeef-9d8c97f801ff",
    "traceId": "5cc9f370c5114902c02ac953006425c5",
    "name": "correctness",
    "value": 0.9
  }
}
```

#### Prompt → get (shortened)

```json
{
  "success": true,
  "resource": "prompt",
  "operation": "get",
  "data": {
    "name": "support-answer",
    "version": 3,
    "type": "text",
    "prompt": "Answer {{question}} in a friendly tone.",
    "labels": [
      "production",
      "latest"
    ],
    "config": {
      "model": "gpt-4o-mini"
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Score a Langfuse trace
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Langfuse Node:** Creates a trace for the run and returns its ID.
3. **Log Node:** Displays the result.

### Example Configurations

#### Log a run as a trace

```json
{
  "host": "https://cloud.langfuse.com",
  "publicKey": "{{ secrets.LANGFUSE_PUBLIC_KEY }}",
  "secretKey": "{{ secrets.LANGFUSE_SECRET_KEY }}",
  "resource": "trace",
  "traceOperation": "create",
  "name": "support-bot",
  "userId": "{{ input.userId }}",
  "sessionId": "{{ input.chatId }}",
  "input": "{{ input.question }}",
  "output": "{{ input.answer }}",
  "tags": "support,fusion"
}
```

#### Score a trace

```json
{
  "host": "https://cloud.langfuse.com",
  "publicKey": "{{ secrets.LANGFUSE_PUBLIC_KEY }}",
  "secretKey": "{{ secrets.LANGFUSE_SECRET_KEY }}",
  "resource": "score",
  "scoreOperation": "create",
  "traceId": "{{ input.traceId }}",
  "scoreName": "correctness",
  "value": "0.9"
}
```

#### Read the production prompt

```json
{
  "host": "https://cloud.langfuse.com",
  "publicKey": "{{ secrets.LANGFUSE_PUBLIC_KEY }}",
  "secretKey": "{{ secrets.LANGFUSE_SECRET_KEY }}",
  "resource": "prompt",
  "promptOperation": "get",
  "promptName": "support-answer"
}
```

#### Latest generations of a session

```json
{
  "host": "https://cloud.langfuse.com",
  "publicKey": "{{ secrets.LANGFUSE_PUBLIC_KEY }}",
  "secretKey": "{{ secrets.LANGFUSE_SECRET_KEY }}",
  "resource": "observation",
  "observationOperation": "getAll",
  "sessionId": "chat-1001",
  "observationType": "GENERATION",
  "limit": 20
}
```

#### Add an item to a dataset

```json
{
  "host": "https://cloud.langfuse.com",
  "publicKey": "{{ secrets.LANGFUSE_PUBLIC_KEY }}",
  "secretKey": "{{ secrets.LANGFUSE_SECRET_KEY }}",
  "resource": "datasetItem",
  "datasetItemOperation": "create",
  "datasetName": "support-qa",
  "input": "{{ input.question }}",
  "expectedOutput": "{{ input.answer }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- The secret key gives full access to the project's data: use one project per environment and rotate keys you shared by mistake.
- Traces hold the inputs and outputs of your workflows, which can include personal data: mask what Langfuse does not need.
- Deleting a trace also deletes its observations and scores. It cannot be undone.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Langfuse API error (401)`
- **Cause:** Wrong keys, or keys of another region.
- **Solution:** Check the keys and `host` (EU: `cloud.langfuse.com`, US: `us.cloud.langfuse.com`).

#### `Langfuse API error (403): ... "traces:delete" permission is required`
- **Cause:** The API key cannot delete traces.
- **Solution:** Use a key with this permission, or delete the trace in the Langfuse UI.

#### `Observation ... not found` / `Score ... not found` right after a create
- **Cause:** Langfuse processes new data in the background.
- **Solution:** Wait a few seconds (a Delay node) before reading.

#### `Observation ... not found` for an old observation
- **Cause:** Observation reads are limited to a time window (last 30 days by default).
- **Solution:** Set `fromTimestamp` and `toTimestamp`.

#### `Langfuse API error (410)`
- **Cause:** A self-hosted Langfuse older than v4, or an endpoint Langfuse removed.
- **Solution:** Upgrade Langfuse to v4; the node uses the current APIs only.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
