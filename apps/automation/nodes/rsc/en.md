---
node_id: "rsc"
title: "RSC"
description: "Search and read chemical compound data from the Royal Society of Chemistry."
category: "Healthcare & Life Sciences"
subcategory: "Chemistry & Life Sciences"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - chemistry
  - chemspider
  - compounds
  - rsc
  - science
related_nodes:
  - ch-embl
  - cactus
  - bio-api
---

<!-- SECTION: header -->
# RSC

> **Category:** Healthcare & Life Sciences | **Subcategory:** Chemistry & Life Sciences | **Type:** Action Node

Search and read chemical compound data from the [Royal Society of Chemistry](https://developer.rsc.org/).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

This node talks to the compounds service of the [Royal Society of Chemistry](https://developer.rsc.org/), the API behind ChemSpider. You can search for a compound by name, structure, mass or formula, and read its properties, its structure file or its picture.

### The two steps of a search

A search is **not** immediate. It works in three moves:

1. A `filterBy...` operation sends the query and returns a **`queryId`**.
2. `getFilterStatus` says whether that query has finished.
3. `getFilterResults` returns the record ids.

So a search workflow is at least three nodes, usually with a **Delay** between the status checks. The `getRecord...` operations, on the other hand, answer straight away from a record id.

### Use Cases

- Find the ChemSpider records for a list of compound names
- Read the formula, the mass or the SMILES of a compound
- Convert an identifier from SMILES to InChI, or the other way round
- Fetch the structure file or the picture of a molecule

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

The node has one field for every operation it supports, so most of them stay empty. Fill in `operation` first, then only the fields that operation uses.

### Always

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | Yes in practice | — | RSC API key. The field is not marked required, but every operation needs it |
| `operation` | `enum` | Yes | `getDataSources` | Which operation to run, see the groups below |

### Searching — the `filterBy...` operations

Each one sends a query and returns a `queryId`.

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `name` | `string` | With `filterByName` | — | Compound name, 3 to 4000 characters |
| `smiles` | `string` | With `filterBySmiles` | — | SMILES, 1 to 1600 characters |
| `inchi` | `string` | With `filterByInchi` | — | InChI, must start with `InChI=1S/` or `InChI=1/` |
| `inchikey` | `string` | With `filterByInchikey` | — | InChIKey, 14 to 27 characters |
| `mass` | `number` | With `filterByMass` | — | Monoisotopic mass, 1 to 11000 |
| `massRange` | `number` | With `filterByMass` | — | Tolerance, 0.0001 to 100. With mass 40 and range 5, the search covers 35 to 45 |
| `formula` | `string` | With `filterByFormula` | — | Chemical formula, up to 50 characters |
| `includeElements` | `string` | With `filterByElement` | — | JSON array of up to 15 elements, e.g. `["C", "H", "O"]` |
| `excludeElements` | `string` | With `filterByElement` | — | JSON array of up to 100 elements to leave out |
| `includeAll` | `boolean` | No | `false` | Keep only records that contain **all** of `includeElements` |
| `molecularWeight`, `nominalMass`, `averageMass`, `monoisotopicMass` | `string` | With `filterByIntrinsicProperty` | — | JSON object `{"mass": number, "range": number}` |
| `masses` | `string` | With `filterMassBatch` | — | JSON array of up to 100 `{"mass", "range"}`. The range must stay between 0.0001 and 0.02 |
| `formulas` | `string` | With `filterFormulaBatch` | — | JSON array of up to 100 formulas |

### Narrowing and sorting a search

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `dataSources` | `string` | No | — | JSON array of up to 20 sources, e.g. `["ChEBI", "ChEMBL"]`. Read the valid values with `getDataSources` |
| `orderBy` | `enum` | No | `default` | `recordId`, `massDefect`, `molecularWeight`, `referenceCount`, `dataSourceCount`, `pubMedCount` or `rscCount` |
| `orderDirection` | `enum` | No | `default` | `ascending` or `descending` |
| `component` | `enum` | No | `any` | `single` or `multiple` |
| `complexity` | `enum` | No | `any` | `multiple` means more than one disconnected system, or a metal atom or ion |
| `isotopic` | `enum` | No | `any` | `labeled` or `unlabeled` |

### Reading the results of a search

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `queryId` | `string` | Yes | — | The id returned by the `filterBy...` operation |
| `start` | `number` | No | — | First item to return, counted from 0 |
| `count` | `number` | No | — | How many items to return, 1 to 100 |

Used by `getFilterStatus`, `getFilterResults`, `getFilterResultsSdf`, and by the batch equivalents `getMassBatchStatus`, `getMassBatchResults`, `getFormulaBatchStatus`, `getFormulaBatchResults`.

### Reading a record

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `recordId` | `number` | Yes | — | Id of the record |
| `recordIds` | `string` | With `getBatchRecords` | — | JSON array of up to 100 ids, e.g. `[59726, 12345]` |
| `fields` | `string` | No | — | Comma-separated list of fields to return |

`fields` accepts: `SMILES`, `Formula`, `InChI`, `InChIKey`, `StdInChI`, `StdInChIKey`, `AverageMass`, `MolecularWeight`, `MonoisotopicMass`, `NominalMass`, `CommonName`, `ReferenceCount`, `DataSourceCount`, `PubMedCount`, `RSCCount`, `Mol2D`, `Mol3D`.

Used by `getRecordDetails`, `getRecordExternalReferences`, `getRecordMol`, `getRecordImage` and `getBatchRecords`.

### Tools

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `input` | `string` | With `convertIdentifier` | — | The identifier to convert |
| `inputFormat` | `enum` | With `convertIdentifier` | — | `SMILES`, `InChI`, `InChIKey` or `Mol` |
| `outputFormat` | `enum` | With `convertIdentifier` | — | Same list |

`validateInchikey` checks an InChIKey and uses the `inchikey` field. `getDataSources` takes nothing and lists the sources you may pass in `dataSources`.

### API Key

Register for free at [developer.rsc.org](https://developer.rsc.org) and create a key for the compounds API.

> Store the key as a workflow secret, for example `{{secrets.rscApiKey}}`. Never write it directly in a workflow file and never commit it to a repository.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the parameters, which accept expressions |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of the operation |
| `error` | `Error` | The request was refused, or a field is missing or malformed |

### Output Structure

What comes back depends on the operation:

| Operation group | Main field | Content |
|-----------------|-----------|---------|
| `filterBy...` | `queryId` | Id to pass to the status and results operations |
| `getFilterStatus`, `get...BatchStatus` | `status` | State of the query, and the count when it is finished |
| `getFilterResults`, `get...BatchResults` | `results` | Record ids |
| `getFilterResultsSdf` | `results` | The matches as an SDF file |
| `getRecordDetails`, `getBatchRecords` | `records` | The fields asked for in `fields` |
| `getRecordExternalReferences` | `externalReferences` | Links to the other databases that hold the compound |
| `getRecordMol` | `mol` | The structure as Mol text |
| `getRecordImage` | `image` | The picture of the molecule |
| `getDataSources` | `dataSources` | Names you may use in `dataSources` |
| `convertIdentifier` | `output` | The converted identifier |
| `validateInchikey` | `valid` | Whether the InChIKey is well formed |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes. The search operations return a small object rather than a bare value:

```json
{ "queryId": "2e5948d1-38dc-449f-8612-8a64e0a726ba" }
{ "count": 1, "message": "", "status": "Complete" }
{ "results": [2424], "limitedToMaxAllowed": false }
```

`status` reads `Complete` when the query is finished, and `results` holds record ids, not records: pass them to `getRecordDetails` to read the compound itself.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### List the Data Sources

The simplest call, and a good way to check the key:

```json
{
  "operation": "getDataSources"
}
```

### Search by Name

```json
{
  "operation": "filterByName",
  "name": "caffeine",
  "orderBy": "referenceCount",
  "orderDirection": "descending"
}
```

Then, in the next nodes:

```json
{
  "operation": "getFilterStatus",
  "queryId": "{{input.queryId}}"
}
```

```json
{
  "operation": "getFilterResults",
  "queryId": "{{input.queryId}}",
  "start": 0,
  "count": 10
}
```

### Read a Record

```json
{
  "operation": "getRecordDetails",
  "recordId": 2424,
  "fields": "CommonName,Formula,MolecularWeight,SMILES"
}
```

### Search Around a Mass

```json
{
  "operation": "filterByMass",
  "mass": 194.08,
  "massRange": 0.02
}
```

### Convert SMILES to InChI

```json
{
  "operation": "convertIdentifier",
  "input": "CN1C=NC2=C1C(=O)N(C)C(=O)N2C",
  "inputFormat": "SMILES",
  "outputFormat": "InChI"
}
```

### Wait for a Search to Finish

Put a **Delay** node before `getFilterStatus`, and send the workflow back to the delay while the status is not finished.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the data sources of the RSC compounds API
```

The example uses `getDataSources` because it is the one operation that needs nothing besides the key. Replace the operation and the fields to search for a compound.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `401 Unauthorized`

`apiKey` is empty or no longer valid, even for operations where the field is not marked required. Create a key at [developer.rsc.org](https://developer.rsc.org).

#### A `filterBy...` call returns no result

It is not meant to. It returns a `queryId`. Call `getFilterResults` with that id to get the records.

#### `getFilterResults` returns nothing

The search may not have finished. Check `getFilterStatus` first, and wait between the checks.

#### `400 Bad Request` on a JSON field

`includeElements`, `dataSources`, `masses`, `formulas`, `recordIds` and the mass fields take **JSON text**, not a plain list. Write `["C", "H", "O"]`, not `C, H, O`.

#### The InChI is refused

It must start with `InChI=1S/` or `InChI=1/`. A string that starts with the formula alone is not an InChI.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [ChEMBL](/docs/ch-embl) - Bioactivity data for compounds
- [CACTUS](/docs/cactus) - Convert chemical identifiers
- [Bio API](/docs/bio-api) - Other biological data sources

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
