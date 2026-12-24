---
node_id: "nvidia-bionemo-vista3d-segment"
title: "BioNeMo: VISTA-3D Segment"
description: "Segment the organs of a 3D medical image with VISTA-3D."
category: "Healthcare & Life Sciences"
subcategory: "BioNeMo"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - bionemo
  - medical-imaging
  - segmentation
  - vista3d
related_nodes:
  - nvidia-bionemo-esmfold-predict
  - nvidia-nemotron-parse
  - clinical-trials-search
---

<!-- SECTION: header -->
# BioNeMo: VISTA-3D Segment

> **Category:** Healthcare & Life Sciences | **Subcategory:** BioNeMo | **Type:** Action Node

Segment the organs of a 3D medical image with VISTA-3D.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

VISTA-3D reads a 3D scan, such as a CT in NIfTI or NRRD format, and marks which voxels belong to which structure. Three modes are available: every structure it knows, one named organ, or the structures around points that you give.

The image has to be reachable over HTTPS. The node downloads it itself: a local path, an asset id or base64 data are not accepted.

> This node is for research and engineering work. It is not a medical device and its output must not be used to make a diagnosis.

### Use Cases

- Measure the volume of an organ across several scans
- Prepare masks for a research dataset
- Isolate one structure before another analysis

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://health.api.nvidia.com/v1` | BioNeMo API address. Keep the default |
| `apiKey` | `string` | No | — | NVIDIA API key, starting with `nvapi-` |
| `pollSeconds` | `number` | No | `1` | How often to check a long job, in seconds. Values above 10 are treated as 10 |
| `timeout` | `number` | No | `600` | Stop waiting for the job after this many seconds |
| `image` | `string` | Yes | — | Public HTTPS URL of a `.nii`, `.nii.gz` or `.nrrd` image |
| `mode` | `enum` | Yes | `segment_everything` | `segment_everything`, `segment_class` or `segment_point` |
| `class_name` | `string` | In `segment_class` | — | Anatomical class, for example `spleen` or `liver` |
| `points` | `array` | In `segment_point` | — | Points as `[x, y, z]` voxel coordinates, whole numbers |
| `labels` | `array` | With `points` | — | One class name or positive class id per point |
| `output` | `object` | No | — | Output options. `extension` and `dtype` are both required when used |

`labels` names the anatomical class of each point. They are not foreground and background flags, and there must be exactly one label per point.

These models run on GPUs and a job can take minutes. The node waits for the result and gives up after `timeout` seconds, so raise it for long sequences rather than lowering `pollSeconds`.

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
| `success` | `object` | The segmentation |
| `error` | `Error` | The image could not be read, or the job failed |

### Output Structure

| Field | Type | Description |
|--------|------|-------------|
| `segmentation` | `string` | The mask produced by the model |
| `raw` | `object` | Full answer of the API |

The mask is a volume, not a picture. Save it and open it with a viewer that reads NIfTI or NRRD.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Every Structure

```json
{
  "image": "https://example.com/scan.nii.gz",
  "mode": "segment_everything"
}
```

### One Organ

```json
{
  "image": "https://example.com/scan.nii.gz",
  "mode": "segment_class",
  "class_name": "spleen"
}
```

### Around Two Points

```json
{
  "image": "https://example.com/scan.nii.gz",
  "mode": "segment_point",
  "points": [[120, 140, 80], [122, 142, 82]],
  "labels": ["spleen", "spleen"]
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Segment an organ with VISTA-3D
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The image cannot be read

The URL must be public and point directly at the file. A link to a page, a local path or an asset id does not work.

#### `segment_class` returns nothing

The class name must be one the model knows. Try a common name such as `liver` or `spleen`, in lower case.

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

- [BioNeMo: ESMFold Predict](/docs/nvidia-bionemo-esmfold-predict) - Protein structure prediction
- [NVIDIA Nemotron: Parse](/docs/nvidia-nemotron-parse) - Read the text of a medical report
- [Clinical Trials Search](/docs/clinical-trials-search) - Find trials on a condition

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
