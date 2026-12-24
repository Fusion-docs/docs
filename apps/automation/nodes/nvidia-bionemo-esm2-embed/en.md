---
node_id: "nvidia-bionemo-esm2-embed"
title: "BioNeMo: ESM2 Embed"
description: "Turn a protein sequence into a vector with the ESM2 model."
category: "Healthcare & Life Sciences"
subcategory: "BioNeMo"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - nvidia
  - bionemo
  - protein
  - embeddings
  - esm2
related_nodes:
  - nvidia-bionemo-esmfold-predict
  - nvidia-text-embed
  - ch-embl
---

<!-- SECTION: header -->
# BioNeMo: ESM2 Embed

> **Category:** Healthcare & Life Sciences | **Subcategory:** BioNeMo | **Type:** Action Node

Turn a protein sequence into a vector with the ESM2 model.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

ESM2 is a language model trained on proteins. It turns a sequence into a vector that captures its properties, which can then be used to compare proteins, to search a collection, or as input to another model.

The result is returned as a file, `npz` or `h5`, not as a list of numbers in JSON.

### Use Cases

- Find proteins similar to one you know
- Group sequences by family
- Feed a machine learning model with protein features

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
| `sequence` | `string` | Yes | — | The protein sequence, in one-letter code |
| `format` | `enum` | No | `npz` | File format of the embeddings: `npz` or `h5` |

A sequence is written in the one-letter amino acid code, in capitals and without spaces or line breaks, for example `MKTAYIAKQRQISFVKSHFSRQLEERLGLIEVQ`.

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
| `success` | `object` | The embeddings file |
| `error` | `Error` | The sequence was refused, or the job failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `embeddings` | `string` | The file content, encoded |
| `format` | `string` | `npz` or `h5` |
| `raw` | `object` | Full answer of the API |

Unlike the text embedding nodes, the vector is inside a binary file. Save it to storage, or read it with a tool that understands the format.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Embed a Sequence

```json
{
  "sequence": "MKTAYIAKQRQISFVKSHFSRQLEERLGLIEVQ",
  "format": "npz"
}
```

### Use the HDF5 Format

```json
{
  "sequence": "{{input.sequence}}",
  "format": "h5"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Embed a protein sequence with ESM2
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The output is not a list of numbers

That is expected: the embeddings come as an `npz` or `h5` file. Open it with a library that reads the format, outside the workflow.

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

- [BioNeMo: ESMFold Predict](/docs/nvidia-bionemo-esmfold-predict) - A structure from the same sequence
- [NVIDIA: Text Embed](/docs/nvidia-text-embed) - The same idea for plain text
- [ChEMBL](/docs/ch-embl) - Chemical and biological activity data

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
