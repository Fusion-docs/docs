---
node_id: "scientific-crayon-access"
title: "Crayon Access node"
description: "The Crayon Access node connects to the final user’s own authorized Crayon account."
category: "Web Search & Information"
subcategory: "Scientific Research"
language: "en"
---

# Crayon Access node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Crayon Access node connects to the final user’s own authorized Crayon account. Crayon is a competitive intelligence platform that monitors market activity and makes account-specific insights, competitor records and other resources available through its API. The node provides configurable HTTP requests, authentication and result extraction.

| Property | Value |
|---|---|
| Package | peer-only |
| Folder | scientific-research |
| Node ID | scientific-crayon-access |
| Documentation status | Partially complete — API entitlement and live validation pending |

### Request methods

| Method | Purpose |
|---|---|
| GET | Read authorized competitor records or competitive insights. |
| POST | Submit data or queries to supported API routes, subject to scope. |

The endpoint and request method determine the action; the node has no dedicated business-operation selector.

### Subscription and API access

Crayon offers tailored commercial pricing through its [pricing inquiry](https://www.crayon.co/pricing-inquiry). The user needs an account with API entitlement and credentials created by an authorized administrator. Plan-specific features may require additional access; exact pricing and account entitlement must be confirmed with Crayon.

### Authentication

The official [getting started guide](https://developers.crayon.co/guides/getting-started) describes API keys sent in the X-API-KEY header. An administrator can create a read-only key for the example. The [API reference](https://developers.crayon.co/api) also describes account-dependent OAuth access. This guide uses API-key authentication only; OAuth token acquisition and refresh are not demonstrated.

### Use cases

- Retrieve competitive intelligence for internal market monitoring.
- Track competitor announcements, changes and product updates.
- Feed authorized insights into internal reports and alerts.

## 2. Configuration

The following parameter names, selector choices and defaults are taken from the supplied form. Runtime behavior is not independently verified.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the connection task. |
| apiBaseUrl | Yes | Approved Crayon API base URL. |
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

- Authorized Crayon account or partner API access with the relevant feature enabled.
- Administrator-issued API key with read scope, stored as a secret.
- An account with competitive insights available for a read-only test.

### Example workflow — search competitive insights

Objective: retrieve up to ten insights matching a sample keyword from the authorized account.

| Manual Trigger | Crayon Access |
|---|---|
| Start execution on demand. | GET — retrieve competitive insights. |

### Proposed request configuration

| Field | Value |
|---|---|
| label | Crayon-Search-Insights |
| description | Retrieve insights matching a keyword. |
| apiBaseUrl | https://app.crayon.co/papi/v1 |
| endpointPath | /insights/ |
| method | GET |
| authType | apiKeyHeader |
| apiKey | Reference an authorized stored Crayon API key. |
| authHeaderName | X-API-KEY |
| query / queryParamName | pricing / query |
| limit / limitParamName | 10 / limit |
| additionalParamsJson | Leave blank; optional documented filters only. |
| accessToken / bodyJson / resultsPath | Leave blank for initial full-response inspection. |

The endpoint and query parameters are documented in the [Crayon OpenAPI schema](https://developers.crayon.co/openapi.json). Expected request: GET /papi/v1/insights/?query=pricing&amp;limit=10. Confirm URL joining and header mapping in Fusion Automation before execution.

## 4. Execution and validation

### Execution steps — after prerequisites are met

1. Connect a Manual Trigger to Crayon Access and enter the proposed configuration.
2. Select the stored API key and set the header name to X-API-KEY; verify read scope and endpoint entitlement.
3. Run once and inspect the success or error output. Capture the actual response and check the results against the authorized account.

### Expected result

A successful request is expected to return HTTP 200 and JSON containing an insights array, with optional total and next cursor. Each insight includes fields such as id, title, summary, published_at and competitors. An empty array is valid if no record matches. The exact Fusion output wrapper and resultsPath syntax remain unverified. See the [OpenAPI response schema](https://developers.crayon.co/openapi.json).

### Validation and error handling

| Scenario | Expected provider behavior (not tested) |
|---|---|
| Valid key and query | 200; matching insights or empty array. |
| Missing or invalid key | 401; authentication failure. |
| Key lacks read scope | 403; insufficient permission. |
| Invalid query or limit | 422; validation failure. |
| Feature or beta unavailable | 423; account access restriction. |
| Rate limit exceeded | 429; wait according to Retry-After. |
| Temporary server failure | 5xx; retry with appropriate backoff. |

See the official [error guide](https://developers.crayon.co/guides/errors) and [rate limits](https://developers.crayon.co/guides/rate-limits). The published quota is 60 requests per minute per account; confirm that Fusion retries respect Retry-After and do not repeat authentication or validation failures.

### Security and licensing

Use a read-only key, store it securely and avoid logging credentials. Limit retrieval and redistribution to authorized account data. Verify retry safety before using any POST operation that changes remote state.

### Completion status

Done partiel — configuration reference and example workflow prepared. Live validation is pending authorized Crayon commercial API or partner access. No actual Fusion Automation execution or API response has been captured.
