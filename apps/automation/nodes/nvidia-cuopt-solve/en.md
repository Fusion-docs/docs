---
node_id: "nvidia-cuopt-solve"
title: "NVIDIA cuOpt: Solve"
description: "Solve a routing or optimization problem with NVIDIA cuOpt."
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
  - routing
  - logistics
related_nodes:
  - nvidia-cuopt-status
  - nvidia-nim-chat-completion
  - http-request
---

<!-- SECTION: header -->
# NVIDIA cuOpt: Solve

> **Category:** Mathematical & Statistical Analysis | **Subcategory:** NVIDIA Upcoming | **Type:** Action Node

Solve a routing or optimization problem with [NVIDIA cuOpt](https://developer.nvidia.com/cuopt).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

cuOpt answers questions such as: which vehicle should serve which stop, and in which order, to drive the least. You describe the problem as JSON and the solver returns the routes.

The problem has four parts: `cost_matrix_data` (the distance or time between the places), `task_data` (the stops to serve), `fleet_data` (the vehicles) and `solver_config` (how long to search).

A large problem is solved in the background. The node then returns a request id, which **NVIDIA cuOpt: Status** uses to get the result.

### Use Cases

- Plan delivery rounds for several vehicles
- Order the visits of a technician for the day
- Compare two plans before choosing one

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://optimize.api.nvidia.com/v1/nvidia/cuopt` | Full cuOpt solve endpoint |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `problem` | `string` | Yes | — | The problem, as JSON |

`problem` is a single JSON text, so it can be built by an earlier node. The cost matrix must be square and must cover every place used in `task_data` and `fleet_data`, otherwise the solver refuses the problem.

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
| `success` | `object` | The solution, or the id of a job that is still running |
| `error` | `Error` | The problem was refused, or the request failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `solution` | `object` | The routes and their cost, when the solve finished |
| `reqId` | `string` | Id of the job, when the solve continues in the background |
| `raw` | `object` | Full answer of the API |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Two Stops, One Vehicle

```json
{
  "problem": "{\"cost_matrix_data\":{\"data\":{\"0\":[[0,10,15],[10,0,20],[15,20,0]]}},\"task_data\":{\"task_locations\":[1,2]},\"fleet_data\":{\"vehicle_locations\":[[0,0]]},\"solver_config\":{\"time_limit\":5}}"
}
```

### Problem Built Earlier

```json
{
  "problem": "{{input.problemJson}}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Solve a small routing problem with cuOpt
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The problem is refused

The cost matrix must be square, and every index used in `task_data` and `fleet_data` must exist in it. Count the rows and the columns first.

#### No solution is returned

`time_limit` may be too short for the size of the problem, or the constraints may leave no valid route. Raise the limit, then relax the constraints one by one.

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

- [NVIDIA cuOpt: Status](/docs/nvidia-cuopt-status) - Follow a long solve
- [NVIDIA NIM: Chat Completion](/docs/nvidia-nim-chat-completion) - Explain the result in words
- [HTTP Request](/docs/http-request) - Call another cuOpt endpoint

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
