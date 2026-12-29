---
node_id: "scientific-arxiv"
title: arXiv Research
description: The arXiv Research action searches arXiv preprints and is designed to return normalized research records, including abstracts, authors, categories and PDF links.
category: Web Search & Information
subcategory: Scientific Research
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- scientific-arxiv
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# arXiv Research

> **Category:** Web Search & Information | **Subcategory:** Scientific Research
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The arXiv Research action searches arXiv preprints and is designed to return normalized research records, including abstracts, authors, categories and PDF links. It can support literature discovery and research summaries without a credential for the basic search configuration.

| Property | Value |
| --- | --- |
| Package | peer-only |
| Source folder | scientific-research |
| Node ID | scientific-arxiv |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Fields and displayed defaults are taken from the supplied node form.

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the search action. |
| query | String | Optional in UI | Search expression; supply a query for the example. |
| limit | Number | 10 | Maximum requested result count. |
| offset | Number | 0 | Starting result offset. |
| sortBy | Enum | relevance | relevance, lastUpdatedDate or submittedDate. |
| sortOrder | Enum | descending | ascending or descending. |
| retryAttempts | Number | 4 | Configured retry attempts. |
| retryBaseDelayMs | Number | 3000 | Base retry delay, milliseconds. |
| retryMaxDelayMs | Number | 30000 | Maximum retry delay, milliseconds. |
| enrichMissingFields | Boolean | On | Request enrichment of missing fields. |
| semanticScholarApiKey | String | Optional | Credential for optional Semantic Scholar integration. |

Expression mode is available for the listed parameters. The example disables enrichment and leaves the optional API key empty.
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Use Success for the selected operation result and Error for failures. See the example for the observed or expected result.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: arXiv Research example
```

Manual Trigger → arXiv Research

Connect the trigger’s Success port to the arXiv action’s Input port. Configure the query below to request one research record related to robotics. Run the workflow and inspect the Success or Error output.

### Example configuration

```json
{
  "query": "all:robotics",
  "limit": 1,
  "offset": 0,
  "sortBy": "relevance",
  "sortOrder": "descending",
  "retryAttempts": 4,
  "retryBaseDelayMs": 3000,
  "retryMaxDelayMs": 30000,
  "enrichMissingFields": false
}
```

| Port | Description |
| --- | --- |
| Input | Receives the trigger event; search criteria are supplied in the node configuration. |
| Success | Intended to return normalized research records. The exact output wrapper and fields were not confirmed. |
| Error | Returns failure information when the request cannot complete. |

### Observed output

The initial combined query for artificial intelligence and robotics and the simplified query above both returned HTTP 400 Bad Request. The error message contained a truncated arXiv Atom/XML error feed. Key excerpts from the second response:

```text
name: Error
message: 400 Bad Request: <?xml version='1.0' encoding='UTF-8'?>
...
<title>arXiv Search Results</title>
...
<id>https://arxiv.org/api/errors< (after 1 attempt)
```

No research records were returned in the supplied results. The precise reason for the rejected request could not be determined from the truncated error message.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
