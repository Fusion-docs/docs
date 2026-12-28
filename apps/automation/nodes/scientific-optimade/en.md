---
node_id: "scientific-optimade"
title: "OPTIMADE Database"
description: "Query OPTIMADE-compatible materials databases (Materials Project by default) for crystal structures or references."
category: "research"
subcategory: "materials-science"
version: "1.0.0"
language: "en"
last_updated: "2026-12-27"
author: "Fusion Team"
tags:
  - optimade
  - materials
  - crystal-structures
  - research
related_nodes:
  - scientific-openalex
  - scientific-lens
  - scientific-web-of-science
---

<!-- SECTION: header -->
# OPTIMADE Database

> **Category:** Research | **Type:** Action Node

Query materials databases that follow the [OPTIMADE](https://www.optimade.org) standard, such as Materials Project, for crystal structures or references.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

**OPTIMADE** is a common API shared by many materials databases (Materials Project, OQMD, AFLOW, COD, NOMAD…). The **OPTIMADE Database** node sends a filter to one of them and returns the matching entries.

### Key Features

- **Any OPTIMADE provider:** Materials Project by default, any other by its base address
- **Two collections:** `structures` and `references`
- **OPTIMADE filters:** e.g. `elements HAS ALL "Si","O"`
- **No key:** public providers need no authentication
- **Retries:** waits and retries on `429` and temporary errors

### Use Cases

- Find the known structures of a chemical system
- List materials with a given number of elements
- Get the references linked to a database

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `baseUrl` | `string` | ✅ Yes | `https://optimade.materialsproject.org` | Base address of the OPTIMADE provider, without `/v1` |
| `endpoint` | `enum` | ✅ Yes | `structures` | `structures` or `references` |
| `filter` | `string` | ❌ No* | — | OPTIMADE filter. *If empty, `filter` or `query` of the input is used; with no filter, the first entries are returned. |
| `limit` | `number` | ❌ No | `10` | Maximum number of results (1 to 100), sent as `page_limit` |
| `retryAttempts` | `number` | ❌ No | `4` | Total attempts for `429` and temporary errors (1 to 8) |
| `retryBaseDelayMs` | `number` | ❌ No | `3000` | First wait before a retry, in ms |
| `retryMaxDelayMs` | `number` | ❌ No | `30000` | Longest wait between retries, in ms |

### What the Node Sends

`GET {baseUrl}/v1/{endpoint}?page_limit=<limit>&filter=<filter>`

Only the first page is read. A provider can return fewer entries than `limit` if its own page limit is lower.

### Filter Examples

| Filter | Meaning |
|--------|---------|
| `elements HAS "Si"` | Contains silicon |
| `elements HAS ALL "Si","O"` | Contains silicon and oxygen |
| `nelements=2` | Exactly two elements |
| `chemical_formula_reduced="SiO2"` | Reduced formula SiO2 |

The full filter grammar is in the [OPTIMADE specification](https://www.optimade.org/specification). Each provider supports a subset of the fields.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. If `filter` is empty, the node reads `input.filter` or `input.query` (or the input itself, if it is text). |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `provider`, `endpoint`, `baseUrl`, `total`, `count`, `results` and `metadata` (the provider's `meta`) |
| `error` | `object` | Emitted when the provider call fails |

Each item of `results` has `id`, `type`, `attributes` (formula, elements, lattice, sites…), `links` and `relationships`, as returned by the provider.

### Output Example

```json
{
  "success": true,
  "provider": "optimade",
  "endpoint": "structures",
  "baseUrl": "https://optimade.materialsproject.org",
  "total": 452,
  "count": 1,
  "results": [
    {
      "id": "mp-149",
      "type": "structures",
      "attributes": {
        "chemical_formula_reduced": "Si",
        "elements": ["Si"],
        "nelements": 1
      },
      "links": {},
      "relationships": {}
    }
  ],
  "metadata": {
    "data_returned": 452,
    "more_data_available": true
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Silicon Oxides on Materials Project

```json
{
  "baseUrl": "https://optimade.materialsproject.org",
  "endpoint": "structures",
  "filter": "elements HAS ALL \"Si\",\"O\" AND nelements=2",
  "limit": 10
}
```

### Example 2: Another Provider

```json
{
  "baseUrl": "https://oqmd.org/optimade",
  "endpoint": "structures",
  "filter": "chemical_formula_reduced=\"Fe2O3\""
}
```

Check the base address in the provider's documentation or in the [OPTIMADE providers list](https://www.optimade.org/providers-dashboard).

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Query Materials Project with OPTIMADE
```

### How It Flows

1. **Manual Trigger** starts the workflow.
2. **OPTIMADE Database** gets 10 structures that contain silicon and oxygen from Materials Project.
3. **Log** shows the entries.

No key is needed: run the workflow as is.

### Common Patterns

- **OPTIMADE → OpenAlex**: find a material, then the articles about it
- **OPTIMADE → Spreadsheet**: list the structures of a chemical system

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `400 Bad Request: …`

**Cause:** The filter has a syntax error, or uses a field the provider does not support.

**Solution:** Check the quotes (`"Si"`) and the field names in the provider's documentation.

#### `404 Not Found`

**Cause:** `baseUrl` is wrong, or ends with `/v1` (the node adds `/v1` itself).

**Solution:** Use the base address without `/v1`.

#### `count` is lower than `limit`

**Cause:** Few entries match, or the provider's page limit is lower than `limit`. Only the first page is read.

**Solution:** Check `metadata.more_data_available` and narrow the filter.

#### `429 Too Many Requests (after 4 attempts)`

**Cause:** The provider's rate limit is reached.

**Solution:** Run less often, or raise `retryAttempts` and `retryMaxDelayMs`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [OpenAlex Research](/docs/scientific-openalex) - Search scholarly works
- [Lens Scholarly / Patent](/docs/scientific-lens) - Search scholarly works and patents
- [Web of Science Search](/docs/scientific-web-of-science) - Search Web of Science

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-27 | Initial documentation and example workflow |

<!-- /SECTION: changelog -->
