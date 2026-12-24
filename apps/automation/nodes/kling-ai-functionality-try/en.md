---
node_id: "kling-ai-functionality-try"
title: "Kling AI: Functionality Try"
description: "Call any Kling AI API endpoint with your own parameters, to use new or advanced features not covered by the other Kling nodes."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - kling-ai
  - api
  - advanced
  - generative-ai
related_nodes:
  - kling-ai
  - kling-ai-text-to-video
  - http-request
---

<!-- SECTION: overview -->
# Kling AI: Functionality Try

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Send a **POST request to any Kling AI endpoint** with your own body. Use it for **new features** or options that the other Kling nodes do not offer (e.g. new models, video extension, virtual try-on). You need the Kling API documentation to know the path and the body.

> This node only sends **POST** requests: it can create tasks but not read their result (a `GET`). To get a result, use an **HTTP Request** node (see the other Kling nodes, **Getting the result**).

### Use Cases

- **New features:** Try a Kling endpoint before a dedicated node exists.
- **Advanced options:** Send parameters the dedicated nodes do not expose.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Kling AI API key, sent as `Authorization: Bearer <key>`. |

Create the key in the **Kling AI developer console** (kling.ai/dev) with **Create a new API Key**; it is shown only once. Generations use the prepaid units of the account.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `functionality` | `string` | Yes | — | Path after `/v1`, e.g. `/videos/text2video` (a leading `/` is added if missing). |
| `parameters` | `object` | No | — | JSON body sent as is, with the API's own field names (e.g. `model_name`, `aspect_ratio`). |

The full URL is `https://api-singapore.klingai.com/v1` + `functionality`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. **Data on the input replaces the parameters**: a plain text value is used as `functionality`, and an object can set `apiKey`, `functionality` / `endpoint`, `parameters` / `params`. |

> Because of this, make sure the previous node does not send fields with these names by accident (e.g. a `text` or `url` field).

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Kling answer, as returned by the endpoint (for task endpoints: `data.task_id`). |
| `error` | `Error` | `Kling AI API error (Status: <code>): <message> - Details: {...}`. |

Task created:

```json
{
  "code": 0,
  "message": "SUCCEED",
  "request_id": "CjhY2mfZ8xcAAAAAACz3Rw",
  "data": {
    "task_id": "868839419583533106",
    "task_status": "submitted",
    "created_at": 1766570400000,
    "updated_at": 1766570400000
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
title: Call a Kling endpoint
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Kling AI: Functionality Try Node:** Calls the Kling endpoint.
3. **Log Node:** Displays the answer.

### Example Configurations

#### Text to video with the raw API fields

```json
{
  "apiKey": "{{ secrets.KLING_API_KEY }}",
  "functionality": "/videos/text2video",
  "parameters": {
    "model_name": "kling-v1-6",
    "prompt": "A paper boat sailing on a puddle",
    "duration": "5",
    "aspect_ratio": "16:9",
    "mode": "std"
  }
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Every task uses prepaid units, even if you never fetch the result: avoid running the node in loops by mistake.
- Images, videos and audio you send are processed by Kling AI (Kuaishou). Only use media you have the rights to, and never people's faces or voices without their consent.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Kling AI API error (Status: 401)`
- **Cause:** Missing, wrong or revoked API key.
- **Solution:** Create a new key in the Kling developer console.

#### `Kling AI API error (Status: 429)` or a balance error
- **Cause:** Too many tasks at the same time, or no units left.
- **Solution:** Wait for running tasks to finish, or buy units.

#### `Kling AI API error (Status: 400)`
- **Cause:** A parameter is not accepted by the chosen model (e.g. `duration`, `mode` or `ratio`), or an image does not meet the limits (JPG/PNG, max 10 MB, at least 300 px, aspect ratio between 1:2.5 and 2.5:1).
- **Solution:** Check the model options in the Kling documentation.

#### `Status: 404`
- **Cause:** The path does not exist, or it was written with `/v1` (the node adds it already).
- **Solution:** Write the path without `/v1`, e.g. `/videos/effects`.

#### `Status: 405` or a method error
- **Cause:** The endpoint needs `GET` (e.g. reading a task).
- **Solution:** Use an **HTTP Request** node for `GET` endpoints.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
