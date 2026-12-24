---
node_id: "nvidia-bionemo-msa-search"
title: "BioNeMo: MSA Search"
description: "Search databases for sequences related to a protein and return the alignment."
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
  - msa
  - alignment
related_nodes:
  - nvidia-bionemo-esmfold-predict
  - nvidia-bionemo-esm2-embed
  - ensembl-lookup
---

<!-- SECTION: header -->
# BioNeMo: MSA Search

> **Category:** Healthcare & Life Sciences | **Subcategory:** BioNeMo | **Type:** Action Node

Search databases for sequences related to a protein and return the alignment.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A multiple sequence alignment shows which parts of a protein stayed the same across related species. Structure prediction models use it to be more accurate, and biologists read it to find the conserved regions.

This node runs the search on GPUs with ColabFold and returns the alignment in the formats you ask for.

### Use Cases

- Prepare an alignment for a structure prediction model
- Find the conserved regions of a protein
- Collect related sequences from several databases at once

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | Yes | `https://health.api.nvidia.com/v1` | BioNeMo API address. Keep the default |
| `apiKey` | `string` | Yes | — | NVIDIA API key, starting with `nvapi-` |
| `pollSeconds` | `number` | No | `1` | How often to check a long job, in seconds. Values above 10 are treated as 10 |
| `timeout` | `number` | No | `600` | Stop waiting for the job after this many seconds |
| `sequence` | `string` | Yes | — | The protein sequence, in one-letter code |
| `databases` | `array` | No | `["Uniref30_2302", "colabfold_envdb_202108", "PDB70_220313"]` | Databases to search |
| `e_value` | `number` | No | `0.0001` | Only keep hits below this E-value. Lower is stricter |
| `iterations` | `number` | No | `1` | Search rounds |
| `search_type` | `string` | No | `alphafold2` | Search tool to use |
| `output_alignment_formats` | `array` | No | `["fasta", "a3m"]` | Formats of the alignment |
| `max_msa_sequences` | `number` | No | `1000` | Maximum sequences in the alignment |

The API key is required on this node, unlike most of the other BioNeMo nodes. More databases and more `iterations` give a richer alignment and a longer job.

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
| `success` | `object` | The alignments |
| `error` | `Error` | The sequence was refused, or the job failed |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `alignments` | `object` | One entry per database, with the alignment in each requested format |
| `raw` | `object` | Full answer of the API |

An alignment can be very large. Connect a **Log** node the first time to see the exact fields, then keep only what the next node needs.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### One Database

```json
{
  "sequence": "MKTAYIAKQRQISFVKSHFSRQLEERLGLIEVQ",
  "databases": ["Uniref30_2302"],
  "output_alignment_formats": ["a3m"],
  "max_msa_sequences": 200
}
```

### A Stricter Search

```json
{
  "sequence": "{{input.sequence}}",
  "e_value": 0.00001,
  "iterations": 2,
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
title: Search an alignment for a protein sequence
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### The job stops before the end

Searching several databases takes time. Search one database, lower `max_msa_sequences`, and raise `timeout`.

#### The alignment has very few sequences

Raise `e_value` to accept more distant relatives, or add a database.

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

- [BioNeMo: ESMFold Predict](/docs/nvidia-bionemo-esmfold-predict) - A structure without an alignment
- [BioNeMo: ESM2 Embed](/docs/nvidia-bionemo-esm2-embed) - Vectors from the same sequence
- [Ensembl Lookup](/docs/ensembl-lookup) - Look up genes and proteins by id

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
