---
node_id: "scientific-elsevier"
title: "Elsevier Scopus / ScienceDirect"
description: "Search scientific publications in Scopus and ScienceDirect."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - elsevier
  - scopus
  - sciencedirect
  - publications
  - research
related_nodes:
  - scientific-lens
  - split-out
---

<!-- SECTION: header -->
# Elsevier Scopus / ScienceDirect

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Search scientific publications in Scopus and ScienceDirect.

> ⚠️ **This node was not tested.** Elsevier needs an approved API access, which we did not have. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Elsevier Scopus / ScienceDirect** node searches publications with the official Elsevier APIs. A search result does not give access to the full text.

### Use Cases

- Search literature on a topic
- Collect references for a review

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get Access

Register on the [Elsevier Developer Portal](https://dev.elsevier.com/). An API key alone does not open the products: see the [access requirements](https://dev.elsevier.com/sd_apis.html) and the [authentication guide](https://dev.elsevier.com/tecdoc_api_authentication.html).

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ❌ No | `scopusSearch` | `scopusSearch` or `scienceDirectSearch` |
| `query` | `string` | ❌ No | — | Search expression |
| `apiKey` | `string` | ✅ Yes | — | Elsevier API key |
| `instToken` | `string` | ❌ No | — | Institution token, if Elsevier gave you one |
| `limit` | `number` | ❌ No | `10` | Number of results asked for |
| `enrichMissingFields` | `boolean` | ❌ No | `true` | Complete missing fields with a second service |
| `semanticScholarApiKey` | `string` | ❌ No | — | Optional [Semantic Scholar](https://www.semanticscholar.org/product/api) key for this |
| `retryAttempts` | `number` | ❌ No | `4` | Number of attempts |
| `retryBaseDelayMs` | `number` | ❌ No | `3000` | First waiting time between attempts, in milliseconds |
| `retryMaxDelayMs` | `number` | ❌ No | `30000` | Longest waiting time, in milliseconds |

> **Note:** We could not check what `enrichMissingFields` sends to the other service. The example turns it off.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The publications found |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked. Use the **Log** node to see it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Search Scopus

```json
{
  "operation": "scopusSearch",
  "query": "TITLE-ABS-KEY(\"renewable energy\")",
  "limit": 10,
  "enrichMissingFields": false
}
```

### Example: Search ScienceDirect

```json
{
  "operation": "scienceDirectSearch",
  "query": "renewable energy",
  "limit": 10,
  "enrichMissingFields": false
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search publications in Scopus
```

1. Open the node and put your key in `apiKey`.
2. Save, start the workflow and fire the **Manual Trigger**.
3. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Authentication error

**Cause:** The key is missing or wrong.

**Solution:** Check the key.

#### Access error

**Cause:** Your key has no right to this product, or a token is needed.

**Solution:** Check your entitlement with Elsevier.

#### Too many requests

**Cause:** You reached the quota.

**Solution:** Wait before you run again.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Lens Scholarly / Patent](/docs/scientific-lens) - Search scientific works and patents
- [Split Out](/docs/split-out) - Handle the publications one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
