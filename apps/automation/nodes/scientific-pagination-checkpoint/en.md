---
node_id: "scientific-pagination-checkpoint"
title: "Scientific Pagination Checkpoint"
description: "Save where arXiv and Crossref stopped, so the next run of a research workflow continues from there."
category: "research"
subcategory: "research-workflow"
version: "1.1.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - scientific-research
  - pagination
  - checkpoint
  - research-automation
related_nodes:
  - scientific-research-state-prepare
  - scientific-search-pages-combine
  - scientific-relevance-filter
---

<!-- SECTION: header -->
# Scientific Pagination Checkpoint

> **Category:** Research | **Type:** Action Node

Save where the arXiv and Crossref searches stopped, so the next run of a research workflow continues from the next page instead of starting again.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A research workflow reads a page of articles from arXiv and Crossref, filters them, and stores the good ones. The **Scientific Pagination Checkpoint** node runs **after** the articles are stored. It builds the new **SearchState** rows (one per provider) with the next offset to read, and adds the keys of the processed articles to the list of known articles.

It makes no API call: it only computes the new state from its parameters. Another node (e.g. a spreadsheet or Data Platform node) writes that state.

### Key Features

- **Next offset per provider:** `arxiv` and `crossref`
- **Keeps other rows:** rows of other queries are kept unchanged
- **Known articles:** merges the keys of the processed articles (DOI or source + ID) into `existingKeys`
- **Ready to write:** `stateValues` for a sheet, `datasetMetadata` for the Data Platform

### Use Cases

- Read a large result set over many scheduled runs, one page at a time
- Avoid storing the same article twice
- Resume a research workflow after a stop

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

All parameters accept expressions, e.g. `{{ $node["Scientific Research State Prepare"] }}`.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `preparedState` | `object` | ✅ Yes | Output of [Scientific Research State Prepare](/docs/scientific-research-state-prepare). It must contain `queryKey`. |
| `arxivPagination` | `object` | ❌ No | Where arXiv stopped: `{ offset, returned, nextOffset, limit, hasMore }` |
| `crossrefPagination` | `object` | ❌ No | Where Crossref stopped, same shape |
| `savedCount` | `number` | ❌ No | Number of articles stored in this run. If empty: `updatedRows` of the input, else the number of `articles`, else `0`. |
| `articles` | `array` | ❌ No | Articles processed in this run. Their keys are added to `existingKeys`. |

### How the Next Offset Is Computed

For each provider:

- `nextOffset` if it is a number, else `offset + returned`
- page size: `limit` of the pagination, else `limit` of `preparedState`, else `10`
- `hasMore`: `true` unless the pagination says `hasMore: false`

A provider with no pagination object gets offset `0` and `hasMore: true`.

### SearchState Row

Each provider row has these columns (header from `preparedState.stateHeader`, or this default):

| Query Key | Provider | Next Offset | Page Size | Has More | Last Run At | Last Returned | Last Saved |
|-----------|----------|-------------|-----------|----------|-------------|---------------|------------|

Old rows of the same query for `arxiv` and `crossref` are replaced. All other rows are kept.

> Run this node only **after** the articles are safely stored. If you save the checkpoint first and the storage fails, the next run skips that page. A page with no articles can be checkpointed at once.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Usually the result of the storage step (e.g. a sheet append). Only `updatedRows` is read, as a fallback for `savedCount`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The new state (see below) |
| `error` | `object` | Emitted when `preparedState` has no `queryKey` |

| Field | Type | Description |
|-------|------|-------------|
| `queryKey` | `string` | Key of the current query |
| `savedCount` | `number` | Articles stored in this run |
| `stateValues` | `array` | Header + kept rows + new provider rows, ready to write in a sheet |
| `checkpoints` | `array` | Only the new provider rows |
| `existingKeys` | `string[]` | Known article keys, with the new ones |
| `datasetMetadata` | `object` | `preparedState.datasetMetadata`, with `scientific_research` updated (`state_values`, `existing_keys`, `last_query_key`, `updated_at`) |

### Output Example

```json
{
  "success": true,
  "queryKey": "llm medicine|2023",
  "savedCount": 7,
  "stateValues": [
    ["Query Key", "Provider", "Next Offset", "Page Size", "Has More", "Last Run At", "Last Returned", "Last Saved"],
    ["llm medicine|2023", "arxiv", 20, 10, true, "2026-12-27T09:00:00.000Z", 10, 7],
    ["llm medicine|2023", "crossref", 20, 10, true, "2026-12-27T09:00:00.000Z", 10, 7]
  ],
  "checkpoints": [
    ["llm medicine|2023", "arxiv", 20, 10, true, "2026-12-27T09:00:00.000Z", 10, 7],
    ["llm medicine|2023", "crossref", 20, 10, true, "2026-12-27T09:00:00.000Z", 10, 7]
  ],
  "existingKeys": ["doi:10.1038/s41591-023-00000-0", "arxiv:2401.00001"],
  "datasetMetadata": {
    "scientific_research": {
      "last_query_key": "llm medicine|2023",
      "updated_at": "2026-12-27T09:00:00.000Z"
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Checkpoint After Storage

```json
{
  "preparedState": "{{ $node[\"Scientific Research State Prepare\"] }}",
  "arxivPagination": "{{ $node[\"Scientific Search Pages Combine\"].providerPagination.arxiv }}",
  "crossrefPagination": "{{ $node[\"Scientific Search Pages Combine\"].providerPagination.crossref }}",
  "articles": "{{ $node[\"Scientific Relevance Filter\"].results }}"
}
```

Adapt the node names to your workflow.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Compute a research pagination checkpoint
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **Scientific Pagination Checkpoint** computes the next offsets from a sample prepared state (arXiv stopped at 10 + 10, Crossref gave `nextOffset` 25).
3. **Log** shows `stateValues` and `existingKeys`.

In a real workflow, `preparedState` comes from **Scientific Research State Prepare** and the node runs after the storage step.

### Common Patterns

- **State Prepare → arXiv + Crossref → Pages Combine → Relevance Filter → Sheet append → Pagination Checkpoint → Sheet update**: one page per scheduled run

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Prepared research state is unavailable.`

**Cause:** `preparedState` is empty or has no `queryKey`, e.g. the expression points to the wrong node.

**Solution:** Point `preparedState` to the output of Scientific Research State Prepare.

#### The next run reads the same page again

**Cause:** The checkpoint was not written, or the pagination objects were empty (offset `0`).

**Solution:** Check that `arxivPagination` / `crossrefPagination` are filled, and that `stateValues` is written after this node.

#### `savedCount` is `0`

**Cause:** `savedCount` is set to an empty value: the fallbacks (`updatedRows`, number of `articles`) are used only when it is not set at all.

**Solution:** Remove the value, or set it with an expression.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Scientific Research State Prepare](/docs/scientific-research-state-prepare) - Prepare the query and load the saved state
- [Scientific Search Pages Combine](/docs/scientific-search-pages-combine) - Combine provider pages and their pagination
- [Scientific Relevance Filter](/docs/scientific-relevance-filter) - Keep the relevant articles

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-08-11 | Initial release |
| 1.1.0 | 2026-12-27 | Full documentation and example workflow |

<!-- /SECTION: changelog -->
