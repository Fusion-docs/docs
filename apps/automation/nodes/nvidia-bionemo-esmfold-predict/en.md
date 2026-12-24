---
node_id: "nvidia-bionemo-esmfold-predict"
title: "BioNeMo: ESMFold Predict"
description: "Predict the 3D structure of a protein from its sequence, without an alignment."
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
  - structure
  - esmfold
related_nodes:
  - nvidia-bionemo-esm2-embed
  - nvidia-bionemo-msa-search
  - bio-api
---

<!-- SECTION: header -->
# BioNeMo: ESMFold Predict

> **Category:** Healthcare & Life Sciences | **Subcategory:** BioNeMo | **Type:** Action Node

Predict the 3D structure of a protein from its sequence, without an alignment.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

ESMFold reads a single sequence and returns a predicted structure in PDB format. It does not search for related sequences first, which makes it much faster than AlphaFold2, at the cost of some accuracy on proteins that have few known relatives.

Use it to get a structure quickly, and keep the slower models for the cases where accuracy matters.

### Use Cases

- Get a first structure for a protein you are studying
- Compare the predicted shape of several variants
- Prepare a structure before docking a molecule to it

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
| `success` | `object` | The predicted structure |
| `error` | `Error` | The sequence was refused, or the job failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `pdb` | `string` | The structure, in PDB text format |
| `raw` | `object` | Full answer of the API |

The PDB text is one long string with line breaks. Keep it as it is: the format is based on fixed-width columns, so reformatting it breaks it.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### A Short Protein

```json
{
  "sequence": "MKTAYIAKQRQISFVKSHFSRQLEERLGLIEVQ"
}
```

### Sequence From the Previous Node

```json
{
  "sequence": "{{input.sequence}}",
  "timeout": 900
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Predict a protein structure with ESMFold
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The job stops before the end

A long sequence needs more time. Raise `timeout`.

#### The sequence is refused

Check that it contains only one-letter amino acid codes, with no header line, no digits and no spaces.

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

- [BioNeMo: ESM2 Embed](/docs/nvidia-bionemo-esm2-embed) - Vectors from the same sequence
- [BioNeMo: MSA Search](/docs/nvidia-bionemo-msa-search) - Alignments for the slower, more precise models
- [Bio API](/docs/bio-api) - Other biological data sources

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
