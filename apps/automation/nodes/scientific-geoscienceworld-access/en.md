---
node_id: "scientific-geoscienceworld-access"
title: "GeoScienceWorld Access node"
description: "The GeoScienceWorld Access node is designed to connect to an authorized GeoScienceWorld (GSW) API using the final user’s own access."
category: "Web Search & Information"
subcategory: "Scientific Research"
language: "en"
---

# GeoScienceWorld Access node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The GeoScienceWorld Access node is designed to connect to an authorized GeoScienceWorld (GSW) API using the final user’s own access. GSW provides scholarly journals, eBooks and geoscience literature discovery through its GeoRef integration. The node exposes configurable HTTP requests, authentication, request parameters and result extraction.

| Property | Value |
|---|---|
| Package | peer-only |
| Folder | scientific-research |
| Node ID | scientific-geoscienceworld-access |
| Documentation status | Partially complete — API access and live validation pending |

### Request methods

| Method | Purpose |
|---|---|
| GET | Retrieve authorized data from a supported endpoint. |
| POST | Submit an approved query or request body if the API supports it. |

The node has no fixed search-operation selector. Its behavior depends on the endpoint, credential and request parameters configured.

### Subscription and API access

GSW offers paid academic and corporate subscriptions, journal access and eBook purchase options. See the [GSW subscription page](https://pubs.geoscienceworld.org/pages/subscribe). Its [access FAQ](https://pubs.geoscienceworld.org/pages/help) distinguishes open-access and subscribed content and describes institutional authentication. A website subscription is not proof of API entitlement; confirm authorized programmatic access and applicable billing directly with GSW.

### API reference limitation

No public scholarly-content search API specification, base URL or credential procedure was verified. A [COUNTER registry entry](https://registry.countermetrics.org/platform/5c6cf954-7dc4-4986-b14f-dc3b752608ce) lists a GSW SUSHI reporting service for institutional usage statistics, not literature search. It is not used as a substitute for a content API in this guide.

### Use cases — subject to confirmed API support

- Retrieve authorized geoscience publication metadata for research workflows.
- Search for earth science literature by topic or keyword.
- Organize permitted records into an internal research index.

## 2. Configuration

The following parameter names, selector choices and defaults are taken from the supplied form. Runtime behavior is not independently verified.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the connection task. |
| apiBaseUrl | Yes | Approved GeoScienceWorld API base URL. |
| endpointPath | No | Relative endpoint path. Default: empty. |
| method | Selector | GET or POST. Default: GET. |
| authType | Selector | Credential delivery mode. Default: bearer. |
| accessToken | No | Authorized access token. |
| apiKey | No | Authorized API key or custom credential, as applicable. |
| authHeaderName | No | Authentication header name. Default: Authorization. |
| authQueryName | No | Query credential name. Default: api_key. |
| query | No | Search term or request query value, where applicable. |
| limit | No | Requested result count. Default: 10. |
| queryParamName | No | Query parameter name. Default: q. |
| limitParamName | No | Limit parameter name. Default: limit. |
| additionalParamsJson | No | Additional request parameters, expected JSON. |
| bodyJson | No | Request body, expected JSON; used for POST as applicable. |
| resultsPath | No | Selection path for extracting results; syntax unverified. |
| retryAttempts | No | Retry setting. Default: 4. |
| retryBaseDelayMs | No | Initial retry delay in ms. Default: 3000. |
| retryMaxDelayMs | No | Maximum retry delay in ms. Default: 30000. |

Expression mode is available for the parameters. JSON parsing, empty-field handling, merge precedence, path syntax and retry semantics require runtime confirmation.

## 3. Authentication and example workflow

```fusion-workflow
src: example.workflow.json
```

### Authentication modes

| authType | Intended credential delivery |
|---|---|
| none | No credentials; only for a provider-approved endpoint not requiring authentication. |
| bearer | Bearer token, normally sent in Authorization. |
| apiKeyHeader | API key in a provider-specified header. |
| apiKeyQuery | Credential in a query parameter, only if explicitly required. |
| customHeader | Custom credential header; confirm which field supplies its value. |

### Prerequisites

- Authorized GSW API or integration access, with subscription or license as applicable.
- Provider-confirmed API URL, endpoint, supported methods and credential instructions.
- Permission to retrieve and reuse the requested scholarly metadata.

### Example workflow — conditional literature search

Objective: retrieve a small set of geoscience records about sedimentary basins, if a supported search endpoint is available.

| Manual Trigger | GeoScienceWorld Access |
|---|---|
| Start execution on demand. | GET — retrieve authorized research metadata. |

### Proposed request configuration

| Field | Value |
|---|---|
| label | GSW-Literature-Search |
| description | Search geoscience records on sedimentary basins. |
| apiBaseUrl | &lt;GSW_APPROVED_API_BASE_URL&gt; |
| endpointPath | &lt;APPROVED_SEARCH_ENDPOINT&gt; |
| method | GET, only if supported by the endpoint. |
| authType / authHeaderName | Provider-specified authentication mode and header. |
| apiKey / accessToken | Reference the approved stored GSW credential. |
| query / queryParamName | sedimentary basins / &lt;documented query parameter&gt; |
| limit / limitParamName | 10 / &lt;documented count parameter&gt; |
| additionalParamsJson | Leave blank unless documented filters are required. |
| bodyJson / resultsPath | Leave blank for initial GET and response inspection. |

Angle-bracket values are placeholders, not actual GeoScienceWorld endpoints or parameters. Obtain authoritative settings from GSW before execution. Do not send credentials to an unverified host.

## 4. Execution and validation

### Execution steps — after prerequisites are met

1. Obtain confirmation of the API product, access entitlement, base URL, method and endpoint.
2. Connect a Manual Trigger to GeoScienceWorld Access. Replace all placeholders with approved API settings, select the credential mode and use secure secret references.
3. Run one authorized read-only request. Inspect the response structure and record count; capture evidence of the actual output.

### Expected result

If the authorized endpoint supports literature search, a successful response should contain matching metadata or an empty result. Possible fields include publication title, authors, DOI and source, depending on the endpoint. Exact response fields, pagination, limit mapping and Fusion output wrapper are unknown until API documentation and runtime evidence are available.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid entitlement, endpoint and query | Authorized results or empty collection. |
| Invalid credential or missing entitlement | Access rejected. |
| Unsupported endpoint or method | Provider rejects request. |
| Invalid parameter or request body | Provider validation failure. |
| Quota or rate limit exceeded | Provider may throttle or reject requests. |
| Temporary provider failure | Verify retry timing and error output. |

### Security and licensing

Store credentials securely and use only approved endpoints. Confirm programmatic access rights before retrieval or redistribution; do not treat web login credentials or public web search pages as an API. Review the [GSW terms and conditions](https://pubs.geoscienceworld.org/pages/terms-and-conditions) and the applicable institutional agreement. Confirm retry behavior and quota implications before any write or chargeable operation.

### Completion status

Done partiel — all displayed configuration fields and a conditional example workflow documented. Live testing requires authorized GeoScienceWorld API access and an applicable subscription or license, plus confirmation of the content API endpoint and credentials. No API response has been captured.
