---
node_id: "scientific-europe-pmc"
title: Europe PMC Research
description: The Europe PMC Research action searches biomedical literature and returns normalized publication records with available abstracts, author information, identifiers and full-text
  links.
category: Web Search & Information
subcategory: Scientific Research
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- scientific-europe-pmc
related_nodes:
- manual-trigger
- log
---


<!-- SECTION: header -->
# Europe PMC Research

> **Category:** Web Search & Information | **Subcategory:** Scientific Research
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

The Europe PMC Research action searches biomedical literature and returns normalized publication records with available abstracts, author information, identifiers and full-text links. The basic search example does not require an API credential.

| Property | Value |
| --- | --- |
| Node ID | scientific-europe-pmc |
| Type | Action node |
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Fields and displayed defaults are taken from the supplied node form.

| Parameter | Type | Required / default | Description |
| --- | --- | --- | --- |
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| query | String | Optional in UI | Literature search query. |
| limit | Number | 10 | Maximum number of records to return. |
| resultType | Enum | core | lite for basic metadata; core for richer metadata. |
| retryAttempts | Number | 4 | Configured retry attempts. |
| retryBaseDelayMs | Number | 3000 | Base retry delay in milliseconds. |
| retryMaxDelayMs | Number | 30000 | Maximum retry delay in milliseconds. |
| enrichMissingFields | Boolean | On | Request enrichment of missing fields. |
| semanticScholarApiKey | String | Optional | Credential for optional Semantic Scholar integration. |

Expression mode is available for parameters. The example disables enrichment and leaves the optional API key empty.
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Receives the trigger event or upstream workflow data. |
| Success | Returns the search response and normalized publication records. |
| Error | Returns failure information if the action cannot complete. |
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Example Workflow

```fusion-workflow
src: example.workflow.json
title: Europe PMC Research example
```

Manual Trigger → Europe PMC Research

Connect the trigger’s Success port to the action’s Input port. Set the query to malaria vaccine, the limit to 1 and the result type to core. Disable enrichment, keep the retry defaults, start the workflow and inspect the Success output.

### Example configuration

```json
{
  "query": "malaria vaccine", "limit": 1, "resultType": "core",
  "retryAttempts": 4, "retryBaseDelayMs": 3000, "retryMaxDelayMs": 30000,
  "enrichMissingFields": false
}
```

### Observed success output

Selected fields from the supplied response are shown below. The full title, abstract, author list and other metadata are omitted from this excerpt.

```json
{
  "success": true, "provider": "europe-pmc", "total": 52228, "count": 1,
  "results": [{
    "id": "43148583", "source": "europe-pmc",
    "doi": "10.1016/j.langlo.2026.104132",
    "url": "https://doi.org/10.1016/j.langlo.2026.104132",
    "year": 2027, "publishedDate": "2027-11-26",
    "citationCount": 0,
    "metadata": {"pmid": "43148583", "pmcid": null, "source": "MED",
      "availability": {"isOpenAccess": "N", "hasPdf": "N"}}
  }],
  "enrichment": {"provider": "semantic-scholar", "enrichedCount": 0}
}
```

### Output fields

| Field | Description |
| --- | --- |
| success / provider | Request outcome and literature provider. |
| total / count | Reported matches and number of returned records. |
| results | Normalized records including title, abstract, authors and identifiers where available. |
| metadata | Provider-specific identifiers, journal data, full-text links and availability. |
| enrichment | Provider and number of enriched records. |

The returned record describes a malaria vaccine study and reports a subscription-required full-text link. Metadata access does not grant full-text access. The publication date is reproduced as returned; it is later than the workflow run date and has not been independently verified.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger)
- [Log](/docs/log)
<!-- /SECTION: related -->
