---
node_id: "nvidia-cloud-function-invoke"
title: "NVIDIA Cloud Function: Invoke"
description: "Call a function you deployed on NVIDIA Cloud Functions."
category: "DevOps & Cloud Management"
subcategory: "Cloud & Hosting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - nvcf
  - serverless
  - gpu
  - function
related_nodes:
  - nvidia-ngc-catalog-search
  - nvidia-nim-chat-completion
  - http-request
---

<!-- SECTION: header -->
# NVIDIA Cloud Function: Invoke

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting | **Type:** Action Node

Call a function you deployed on NVIDIA Cloud Functions (NVCF).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

NVIDIA Cloud Functions run your own model on NVIDIA GPUs. This node calls one of them: you give the function id and the payload, and you get the answer back.

The function has to exist already. Deploy it from the NVIDIA console first, then copy its id.

### Use Cases

- Run your own model inside a workflow
- Call a GPU job that is too heavy for the workflow engine
- Reuse a function shared by your team

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://api.nvcf.nvidia.com/v2/nvcf` | NVCF API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `functionId` | `string` | Yes | — | Id of the function to call |
| `payload` | `object` | Yes | `{}` | The JSON sent to the function |

The shape of `payload` is defined by your function, not by this node. A function that expects a field you did not send answers with an error.

### API Key

Create a key at [build.nvidia.com](https://build.nvidia.com): sign in, open any model page and click **Get API Key**. The key starts with `nvapi-`. The developer tier is free and rate limited, and is meant for development and testing.

> Store the key as a workflow secret. Never write it directly in a workflow file and never commit it to a repository.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the parameters, which accept expressions |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of the function |
| `error` | `Error` | The function failed, or the id is unknown |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `response` | `object` | What the function returned |
| `raw` | `object` | Full answer of the API |

The content depends entirely on your function. Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Call a Function

```json
{
  "functionId": "00000000-0000-0000-0000-000000000000",
  "payload": {
    "prompt": "Hello"
  }
}
```

### Payload From the Previous Node

```json
{
  "functionId": "{{input.functionId}}",
  "payload": {
    "text": "{{input.text}}"
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Call an NVIDIA cloud function
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `404 Not Found`

The function id does not exist, or it belongs to another organization. Copy it from the NVIDIA console.

#### The call takes a long time

A function that is not warm has to start first. The first call after a pause is slower than the next ones.

#### `401 Unauthorized`

The key is missing, misspelled or no longer valid. Create a new one at [build.nvidia.com](https://build.nvidia.com).

#### `429 Too Many Requests`

The free tier limits how many requests you can send per minute. Wait, then send fewer requests.

#### `404 Not Found`

The model id does not exist or is not available on this endpoint. Copy the id from the model page at [build.nvidia.com](https://build.nvidia.com).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [NVIDIA NGC: Catalog Search](/docs/nvidia-ngc-catalog-search) - Find the assets of your organization
- [NVIDIA NIM: Chat Completion](/docs/nvidia-nim-chat-completion) - Hosted models, nothing to deploy
- [HTTP Request](/docs/http-request) - Call any other endpoint

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
