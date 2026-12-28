---
node_id: "scientific-elsevier"
title: "Elsevier Scopus / ScienceDirect"
description: "The Elsevier Scopus / ScienceDirect node searches scholarly records using official Elsevier APIs."
category: "Web Search & Information"
subcategory: "Scientific Research"
language: "en"
---

# Elsevier Scopus / ScienceDirect

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Elsevier Scopus / ScienceDirect node searches scholarly records using official Elsevier APIs. Scopus indexes research publications and citation metadata; ScienceDirect provides content and metadata from scientific, technical and medical publications. The node offers two search operations and an optional enrichment setting.

| Property | Value |
|---|---|
| Package | peer-only |
| Folder | scientific-research |
| Node ID | scientific-elsevier |
| Documentation status | Partially complete — API entitlement and live validation pending |

### Supported operations

| Operation | Purpose |
|---|---|
| scopusSearch | Search scholarly publication metadata indexed in Scopus. |
| scienceDirectSearch | Search ScienceDirect publication metadata. |

Search results do not guarantee access to corresponding article full text. Available fields and data depend on account permissions.

### Licensing and API access

Elsevier requires a verified entitlement or approval for API data access. An API key alone grants no product access. Commercial use requires an API license and subscription; eligible institutional users or approved partners may have access under their existing arrangements. See the [Elsevier Developer Portal](https://dev.elsevier.com/) and [ScienceDirect API access requirements](https://dev.elsevier.com/sd_apis.html).

### Use cases

- Search literature for a research topic or scientific review.
- Collect bibliographic metadata for internal research workflows.
- Compare authorized scholarly records across the two databases.

### Access limitation

No paid subscription or approved API credentials were provided for testing. The configuration and example are documented but neither operation has been executed.

## 2. Configuration

The following field names, requirements and defaults are taken from the supplied Fusion Automation form. Runtime behavior is not independently verified.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the search task. |
| operation | Selector | scopusSearch or scienceDirectSearch. Default: scopusSearch. |
| query | No | Search expression; populate for the example. |
| apiKey | Yes | Authorized Elsevier API key. |
| instToken | No | Elsevier-issued institutional token, when required. |
| limit | No | Requested result count. Default: 10. |
| enrichMissingFields | No | Optional enrichment toggle. Displayed default: enabled. |
| semanticScholarApiKey | No | Optional Semantic Scholar key for enrichment. |
| retryAttempts | No | Retry setting. Default: 4. |
| retryBaseDelayMs | No | Initial retry delay in ms. Default: 3000. |
| retryMaxDelayMs | No | Maximum retry delay in ms. Default: 30000. |

Expression mode is available for the parameters. Exact input fallback, limit enforcement and retry semantics require runtime confirmation.

### Authentication

The provider supports API-key authentication through X-ELS-APIKey. Institutional IP recognition or an authorized institutional token may also be necessary. If approved, the token is sent in X-ELS-Insttoken over HTTPS. See [Elsevier authentication guide](https://dev.elsevier.com/tecdoc_api_authentication.html). The automation backend must be authorized to use the credentials from its execution environment.

### Optional enrichment

The enrichment switch and optional Semantic Scholar key suggest a secondary metadata lookup. The exact matching, fields filled, fallback and outbound data flow are unverified. The [Semantic Scholar API](https://www.semanticscholar.org/product/api) has separate access rules and throttling. Disable enrichment for the first baseline test.

## 3. Example workflow

```fusion-workflow
src: example.workflow.json
```

### Prerequisites

- Elsevier API account and verified Scopus or ScienceDirect entitlement for the intended use.
- An authorized API key; an institutional token only if issued and required.
- Secure secret storage and approval for any secondary enrichment service.

### Workflow — search scholarly publications

Objective: search for literature about renewable energy and request up to ten records without enrichment.

| Manual Trigger | Elsevier Scopus / ScienceDirect |
|---|---|
| Start execution on demand. | Scopus search — retrieve matching publication records. |

### Example A — Scopus configuration

| Field | Value |
|---|---|
| label | Elsevier-Scopus-Search |
| description | Search scholarly publications on renewable energy. |
| operation | scopusSearch |
| query | TITLE-ABS-KEY("renewable energy") |
| apiKey | Reference an authorized stored Elsevier API key. |
| instToken | Reference issued token if required; otherwise leave blank. |
| limit | 10 |
| enrichMissingFields | false (disabled) |
| semanticScholarApiKey | Leave blank for baseline test. |
| retryAttempts / delays | Keep displayed defaults initially; verify retry behavior. |

Scopus exposes GET /content/search/scopus with query and count parameters. See its [search API specification](https://dev.elsevier.com/documentation/ScopusSearchAPI.wadl). The node’s internal request mapping is not verified.

### Example B — ScienceDirect configuration

Duplicate Example A, change the label to Elsevier-ScienceDirect-Search, choose scienceDirectSearch and set query to renewable energy. Use credentials entitled to ScienceDirect. Retain limit 10 and disable enrichment.

The provider documents a [ScienceDirect search API](https://dev.elsevier.com/documentation/SCIDIRSearchAPI.wadl). Verify which endpoint/version and query syntax the node actually uses before interpreting the result.

## 4. Execution and validation

### Execution steps — after prerequisites are met

1. Connect a Manual Trigger to the node and apply Example A. Use secret references for the credentials.
2. Run once and inspect the result or error. Compare retrieved records with the authorized product.
3. Repeat with Example B. Test enrichment separately only after the baseline succeeds and secondary access is approved.

### Expected result

A successful search should return matching publication metadata, or an empty result if nothing matches. Typical metadata may include a title, authors, publication identifier, DOI when present, source and publication date. Exact Fusion Automation output schema, normalization, pagination and limit handling have not been validated.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid key, entitlement and query | Authorized matching records or empty result. |
| Missing or invalid key | Authentication error. |
| Insufficient entitlement or invalid token | Authorization or access error. |
| Invalid query syntax | Provider validation error. |
| Quota or rate limit exceeded | Provider throttling; inspect retry guidance. |
| Enrichment unavailable | Verify whether baseline results are preserved. |
| Temporary provider failure | Verify retry timing and error output. |

### Security and licensing

Store API keys and institutional tokens securely. Never embed tokens in URLs or screenshots. Retrieve and reuse data only within the applicable product license. An open-access article does not automatically grant access to the ScienceDirect API. Before enabling enrichment, confirm permitted data sharing, matching and provider quotas.

### Completion status

Done partiel — all displayed fields and both example operations documented. Live testing requires an authorized Elsevier API entitlement, including a commercial license and subscription where applicable. No actual Fusion Automation output or API response has been captured.
