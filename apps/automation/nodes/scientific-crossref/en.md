---
node_id: "scientific-crossref"
title: Crossref Research
description: The Crossref Research action retrieves DOI metadata and returns normalized scholarly records for literature discovery, bibliographic enrichment and downstream research workflows.
category: Web Search & Information
subcategory: Scientific Research
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- scientific-crossref
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# Crossref Research

> **Category:** Web Search & Information | **Subcategory:** Scientific Research
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The Crossref Research action retrieves DOI metadata and returns normalized scholarly records for literature discovery, bibliographic enrichment and downstream research workflows. The basic search example requires no API credential.

| Property | Value |
| --- | --- |
| Package | peer-only |
| Source folder | scientific-research |
| Node ID | scientific-crossref |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Fields and displayed defaults are taken from the supplied node form.

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| operation | Enum | search | search or getByDoi (retrieve a DOI record). |
| query | String | Optional in UI | Search query for the search operation. |
| doi | String | Optional in UI | DOI for getByDoi. |
| limit | Number | 10 | Requested maximum number of records. |
| offset | Number | 0 | Starting result offset. |
| sortBy | Enum | relevance | relevance, published, deposited, indexed, created, updated. |
| sortOrder | Enum | desc | asc or desc. |
| mailto | String | Optional | Contact email, when supplied. |
| retryAttempts | Number | 4 | Configured retry attempts. |
| retryBaseDelayMs | Number | 3000 | Base retry delay in milliseconds. |
| retryMaxDelayMs | Number | 30000 | Maximum retry delay in milliseconds. |
| enrichMissingFields | Boolean | On | Request enrichment of missing fields. |
| semanticScholarApiKey | String | Optional | Credential for optional Semantic Scholar integration. |

Expression mode is available. The basic example disables enrichment and leaves DOI, mailto and the optional API key empty.
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Use Success for the selected operation result and Error for failures. See the example for the observed or expected result.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: Crossref Research example
```

Manual Trigger → Crossref Research

Connect the trigger’s Success port to the research action’s Input port. Choose search, enter robotics as the query, and request one result. Leave enrichment disabled and retain the other displayed defaults. Start the workflow and inspect Success.

### Example configuration

```json
{
  "operation": "search", "query": "robotics",
  "limit": 1, "offset": 0, "sortBy": "relevance", "sortOrder": "desc",
  "retryAttempts": 4, "retryBaseDelayMs": 3000, "retryMaxDelayMs": 30000,
  "enrichMissingFields": false
}
```

### Observed success output

Selected fields from the actual response are shown below. The result was a front-matter bibliographic record, not a research article. Other response fields are omitted for readability.

```json
{
  "success": true, "provider": "crossref", "total": 318728, "count": 1,
  "results": [{
    "id": "10.1002/9781119335740.fmatter", "title": "Front Matter",
    "abstract": "", "authors": [], "year": 2016,
    "publishedDate": "2016-09-17", "source": "crossref",
    "venue": "Learning Robotics, with Robotics, by Robotics",
    "doi": "10.1002/9781119335740.fmatter",
    "url": "https://doi.org/10.1002/9781119335740.fmatter",
    "citationCount": 0, "keywords": [],
    "metadata": {"type": "other", "publisher": "Wiley", "language": "en"}
  }],
  "pagination": {"offset": 0, "limit": 1, "returned": 1,
    "total": 318728, "nextOffset": 1, "hasMore": true},
  "enrichment": {"provider": "semantic-scholar", "enrichedCount": 0}
}
```

### Output fields

| Field | Description |
| --- | --- |
| success / provider | Request outcome and metadata provider. |
| total / count | Reported matches and number of records returned. |
| results | Normalized metadata records. Abstracts and author lists may be empty. |
| pagination | Offset, limit, returned count, total, next offset and hasMore. |
| enrichment | Enrichment provider and count; the example reports 0 enriched records. |
| note | Explanatory message about abstract and metadata availability. |

The Input port receives the trigger event; Success returns the result, and Error carries failures. The example retrieves metadata, not full-text content; supplied links do not establish permission to access the full text.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
