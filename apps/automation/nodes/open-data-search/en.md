---
node_id: "open-data-search"
title: "Open Data Search"
description: "Search the public datasets of data.gov.ma, Morocco's open data portal, by word, theme, organization or file format."
category: "Web Search & Information"
subcategory: "Specialized"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - open-data
  - morocco
  - data-gov-ma
  - datasets
  - search
related_nodes:
  - http-request
  - split-out
  - if-else
  - world-bank
---

<!-- SECTION: header -->
# Open Data Search

> **Category:** Web Search & Information | **Subcategory:** Specialized | **Type:** Action Node

Search the public datasets of [data.gov.ma](https://data.gov.ma), Morocco's open data portal. No account or API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

**Open Data Search** looks up your words on data.gov.ma and returns the **title** and **page link** of each dataset it finds. You can narrow the search by theme, organization or file format.

> ⚠️ The node does not return the data files or their links. To get them, see [Get the Files of a Dataset](#get-the-files-of-a-dataset).

### Key Features

- Searches by word, with or without filters
- Tells you how many datasets match in total
- Lets you limit the number of results

### Use Cases

- Find official Moroccan statistics on a subject
- Check how many datasets exist for a theme or an organization
- Build a list of dataset pages to review

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `searchTerm` | `string` | ✅ Yes | — | Words to search for, e.g. `population` or `santé` |
| `theme` | `string` | ❌ No | empty | Only datasets of this theme |
| `organization` | `string` | ❌ No | empty | Only datasets published by this organization |
| `format` | `string` | ❌ No | empty | Only datasets with files in this format |
| `maxResults` | `number` | ❌ No | `10` | Maximum number of datasets to return |

Most datasets have French titles, so French words usually find more.

### Filter Values

The filters need the portal's own identifiers, written exactly as below.

| Filter | Examples |
|--------|----------|
| `theme` | `finance`, `emploi`, `education`, `sante`, `justice`, `tourisme` |
| `organization` | `haut-commissariat-au-plan`, `bank-al-maghrib`, `ministere-de-l-economie-et-des-finances` |
| `format` | `XLSX`, `XLS`, `CSV`, `PDF` |

> ⚠️ Write `format` in **capital letters**. `XLSX` works, but `xlsx` finds nothing.

To find another identifier, open the theme or organization on data.gov.ma and copy the last part of the page address.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Set the search in `searchTerm` |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The search was done, **even if nothing was found** |
| `error` | `Error` | The search could not be done |

### Output Structure

| Field | Description |
|-------|-------------|
| `search_term` | The words you searched for |
| `total_found` | Number of matching datasets on the portal. Use this to check for results |
| `data.datasets` | The datasets returned, up to `maxResults` |
| `data.datasets[].title` | Title of the dataset. Long titles are cut and end with `...` |
| `data.datasets[].dataset_url` | Page of the dataset on data.gov.ma |
| `data.search_summary` | Counts and a short recommendation, in French |
| `source` | `data.gov.ma` |

> These fields are part of the output but currently come back empty: `description`, `organization`, `formats`, `download_urls`, `tags` and `last_modified` for each dataset, and the `organizations`, `themes` and `formats` lists in `data`.

> ⚠️ When nothing is found, `total_found` is `0`, but `data.datasets` is **not empty**. It contains page headings such as `Organisations` or `Formats`, with an empty `dataset_url`. Always check `total_found` first.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search by Word

```json
{
  "searchTerm": "population",
  "maxResults": 5
}
```

**Output** (only the first dataset is shown):

```json
{
  "success": true,
  "search_term": "population",
  "data": {
    "datasets": [
      {
        "title": "Assurance maladie obligatoire",
        "description": "",
        "organization": "",
        "formats": [],
        "download_urls": [],
        "tags": [],
        "last_modified": "",
        "dataset_url": "https://data.gov.ma/data/fr/dataset/assurance-maladie-obligatoire"
      }
    ],
    "organizations": [],
    "themes": [],
    "formats": [],
    "total_found": 18,
    "search_summary": {
      "total_datasets": 5,
      "total_found": 18,
      "available_organizations": 0,
      "available_themes": 0,
      "available_formats": 0,
      "recommendations": [
        "Résultats trouvés. Utilisez les filtres par organisation ou format pour affiner."
      ]
    }
  },
  "source": "data.gov.ma",
  "total_found": 18
}
```

---

### Example: Search with a Filter

```json
{
  "searchTerm": "population",
  "organization": "haut-commissariat-au-plan",
  "maxResults": 2
}
```

This returns 2 of the 11 matching datasets published by the Haut-Commissariat au Plan.

> The numbers change as the portal is updated.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search Moroccan open data
```

1. Start the workflow and fire the **Manual Trigger**.
2. In the **Log**, read `total_found`, then open a `dataset_url` in a browser.
3. To search for something else, stop the workflow, change `searchTerm`, save, and run it again.

### Get the Files of a Dataset

The portal has a public API that gives the file links. Take the last part of `dataset_url` and send a `GET` request to this address with an [HTTP Request](/docs/http-request) node:

```text
https://data.gov.ma/data/api/3/action/package_show?id=data_i45
```

The links are in `result.resources[].url`, and the file types in `result.resources[].format`.

### Common Patterns

- **Continue only with results:** Open Data Search → If-Else (`total_found` is above `0`) → next node
- **Handle each dataset:** Open Data Search → Split Out (`data.datasets`) → next node

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The results have titles like `Organisations` and no link

**Cause:** Nothing was found. `total_found` is `0`.

**Solution:** Use fewer words, try French words, or remove the filters.

#### A filter finds nothing

**Cause:** The filter value is not the portal's identifier, or `format` is in small letters. It is also possible that no dataset matches both the words and the filter.

**Solution:** Compare the value with [Filter Values](#filter-values), and write formats like `XLSX`. Then try the search without the filter.

#### `download_urls` is empty

**Cause:** The node does not currently fill in this field.

**Solution:** Follow [Get the Files of a Dataset](#get-the-files-of-a-dataset).

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Get the file links of a dataset
- [Split Out](/docs/split-out) - Handle the datasets one by one
- [If-Else](/docs/if-else) - Continue only when something was found
- [World Bank](/docs/world-bank) - Get statistics for countries around the world

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
