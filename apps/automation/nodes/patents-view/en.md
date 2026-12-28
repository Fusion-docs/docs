---
node_id: "patents-view"
title: "PatentsView: Search V1"
description: "Search US patents, inventors and assignees with the PatentsView Search API. The service is currently unavailable."
category: "Web Search & Information"
subcategory: "USA Patents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - patents
  - patentsview
  - uspto
  - inventors
  - search
related_nodes:
  - open-data-search
  - split-out
  - if-else
---

<!-- SECTION: header -->
# PatentsView: Search V1

> **Category:** Web Search & Information | **Subcategory:** USA Patents | **Type:** Action Node

Search US patents, inventors and companies in the PatentsView database.

> ⚠️ **This node does not work at the moment.** The address it uses, `search.patentsview.org`, no longer exists. PatentsView [moved to the USPTO Open Data Portal](https://www.uspto.gov/subscription-center/2026/patentsview-migrating-uspto-open-data-portal-march-20) on March 20, 2026. The settings below are listed for reference, and the results were not tested.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

PatentsView is a database of US patents, published by the United States Patent and Trademark Office (USPTO). The **PatentsView: Search V1** node sends a search to version 1 of its API.

### Use Cases

- Find the patents on a subject
- List the patents published since a date
- Look up an inventor or a company

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### API Key

The node needs a PatentsView key in `apiKey`. The service that used these keys is closed.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `apiKey` | `string` | ✅ Yes | — | PatentsView API key |
| `entity` | `select` | ✅ Yes | `patent` | What to search: `patent`, `inventor`, `assignee`, `location` or `cpc_subgroup` |
| `query` | `string` | ✅ Yes | See below | The search, written in JSON |
| `fields` | `string` | ✅ Yes | `patent_number,patent_title,patent_date` | Fields to return, separated by commas |
| `limit` | `number` | ✅ Yes | `25` | Results per page, from 1 to 1000 |
| `page` | `number` | ✅ Yes | `1` | Page number |
| `sort` | `string` | ❌ No | — | Sort order, in JSON, e.g. `[{"patent_date": "desc"}]` |

### Write a Query

| Search | `query` |
|--------|---------|
| Patents since a date (default) | `{"_gte": {"patent_date": "2023-01-01"}}` |
| A word in the title | `{"_and": [{"_text_any": {"patent_title": "drone"}}]}` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from the service |
| `error` | `Error` | A setting is not valid, or the service cannot be reached |

The content of the `success` output could not be checked, because the service does not answer.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Patents Since a Date

```json
{
  "entity": "patent",
  "query": "{\"_gte\": {\"patent_date\": \"2023-01-01\"}}",
  "fields": "patent_number,patent_title,patent_date",
  "limit": 25,
  "page": 1
}
```

**Current result**, on the `error` output:

```json
{
  "name": "TypeError",
  "message": "fetch failed"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search patents with PatentsView
```

This workflow shows the settings. It ends in `error` while the service is unavailable.

1. Open the **PatentsView** node, fill in `apiKey`, and save.
2. Start the workflow and fire the **Manual Trigger**.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `fetch failed`

**Cause:** The node cannot reach `search.patentsview.org`, because this address no longer exists.

**Solution:** There is no setting to change the address. Use the [USPTO Open Data Portal](https://data.uspto.gov) to search patents.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Open Data Search](/docs/open-data-search) - Search public data
- [Split Out](/docs/split-out) - Handle the results one by one
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
