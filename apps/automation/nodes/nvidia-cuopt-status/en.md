---
node_id: "nvidia-cuopt-status"
title: "NVIDIA cuOpt: Status"
description: "Check a cuOpt solve that runs in the background and read its result."
category: "Mathematical & Statistical Analysis"
subcategory: "NVIDIA Upcoming"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - cuopt
  - optimization
  - status
  - job
related_nodes:
  - nvidia-cuopt-solve
  - delay
  - http-request
---

<!-- SECTION: header -->
# NVIDIA cuOpt: Status

> **Category:** Mathematical & Statistical Analysis | **Subcategory:** NVIDIA Upcoming | **Type:** Action Node

Check a cuOpt solve that runs in the background and read its result.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

When a problem is too large to solve at once, **NVIDIA cuOpt: Solve** returns a request id instead of a solution. This node takes that id and says whether the job is finished, and gives the solution when it is.

Put a **Delay** node before it, and loop while the job is still running.

### Use Cases

- Follow a long solve without blocking the workflow
- Read the solution once the job is finished
- Record how long a solve took

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://optimize.api.nvidia.com/v1/nvidia/cuopt/requests` | cuOpt request-status endpoint |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `reqId` | `string` | Yes | — | Request id returned by the Solve node |

Use the same key as the solve. A request id created with another key cannot be read.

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
| `success` | `object` | The state of the job, and the solution when it is ready |
| `error` | `Error` | The id is unknown, or the request failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `status` | `string` | State of the job |
| `solution` | `object` | The routes, once the job is finished |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Check a Job

```json
{
  "reqId": "{{input.reqId}}"
}
```

### Wait and Check Again

Put a **Delay** node before this one, then send the workflow back to the delay while the job is running.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check a cuOpt job
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The job stays in the same state

A large problem can take minutes. Wait a few seconds between two checks instead of asking again immediately.

#### `404 Not Found`

The id is wrong, or the result has expired. Start the solve again.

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

- [NVIDIA cuOpt: Solve](/docs/nvidia-cuopt-solve) - Start the solve and get the id
- [Delay](/docs/delay) - Wait between two checks
- [HTTP Request](/docs/http-request) - Call another cuOpt endpoint

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
