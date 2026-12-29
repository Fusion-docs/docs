---
node_id: "scientific-espacenet"
title: Espacenet OPS Patents
description: Search published patent data through EPO Open Patent Services (OPS).
category: research
subcategory: academic-search
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- epo
- espacenet
- patents
- research
related_nodes:
- scientific-lens
- scientific-patsnap-access
- scientific-google-patents-access
---


<!-- SECTION: header -->

# Espacenet OPS Patents

> **Category:** Research | **Type:** Action Node

Search published patent information through the European Patent Office's Open Patent Services (OPS). This node can support patent landscape research and retrieval of publication metadata for further processing.

<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

- An authorized EPO OPS developer account and registered application with an OPS consumer key and consumer secret.
- Access within the EPO service's applicable usage limits and entitlement.

### Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `query` | string | No (UI) | — | OPS-compatible Common Query Language (CQL) patent search query. Provide a query for the example. |
| `consumerKey` | string | Yes | — | OPS application consumer key. Store securely. |
| `consumerSecret` | string | Yes | — | OPS application consumer secret. Store securely. |
| `limit` | number | No | 10 | Requested maximum number of search results. |
| `retryAttempts` | number | No | 4 | Configured retry attempts for request failures. |
| `retryBaseDelayMs` | number | No | 3000 | Base retry delay in milliseconds. |
| `retryMaxDelayMs` | number | No | 30000 | Maximum retry delay in milliseconds. |

### Outputs

Success is expected to return published patent search results. Error reports authentication or request failures. The exact response schema and retry behavior were not confirmed.

<!-- /SECTION: configuration -->

---

<!-- SECTION: workflow-example -->

## Example Workflow

### Search for patents with robot in the title

```fusion-workflow
src: example.workflow.json
title: Search published robot patents
```

1. Connect Manual Trigger to Espacenet OPS Patents.
2. Set Query to `ti=robot`, where the CQL index `ti` identifies the patent publication title.
3. Set Limit to `1` to keep the example result small. Leave the retry fields at their displayed defaults: 4 attempts, 3000 ms base delay, and 30000 ms maximum delay.
4. Supply the authorized OPS consumer key and secret using secret references. Connect Success to Log to inspect the search result.

Expected behavior: retrieve published patent data matching the title query. The example workflow was prepared but not executed, because the EPO Developer Portal temporarily blocked login and OPS credentials could not be obtained. The result format and actual query behavior remain unverified.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->

## Related

- [Lens Scholarly / Patent](/docs/scientific-lens) – Search scholarly and patent records.
- [PatSnap Access](/docs/scientific-patsnap-access) – Access patent intelligence with authorized credentials.
- [Google Patents Access](/docs/scientific-google-patents-access) – Access patent search through the configured service.

See [EPO Open Patent Services](https://www.epo.org/en/searching-for-patents/data/web-services/ops) and the [OPS search formats guidance](https://www.epo.org/en/service-support/faq/searching-patents/open-patent-services/search-formats/what-are-differences).

<!-- /SECTION: related -->
