---
node_id: "scientific-alpha-sense-access"
title: "AlphaSense Access node"
description: "The AlphaSense Access node connects to AlphaSense enterprise APIs using the final user’s own authorized account."
category: "Web Search & Information"
subcategory: "Scientific Research"
language: "en"
---

# AlphaSense Access node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The AlphaSense Access node connects to AlphaSense enterprise APIs using the final user’s own authorized account. The supplied node provides configurable HTTP requests, authentication, request parameters and result extraction. It does not provide or grant an AlphaSense subscription.

| Property | Value |
|---|---|
| Package | peer-only |
| Folder | scientific-research |
| Node ID | scientific-alpha-sense-access |
| Documentation status | Partially complete — enterprise access and live validation pending |

### Request methods

| Method | Purpose |
|---|---|
| GET | Read data from an authorized REST endpoint, if supported. |
| POST | Submit structured requests such as GraphQL queries to a permitted endpoint. |

No fixed business-operation selector is visible. The endpoint, method and payload determine the action.

### Subscription and API access

AlphaSense offers commercial subscription plans tailored to organizations. Enterprise API access must be enabled for the account and intended product. AlphaSense directs users without API entitlement to their account management team. See [AlphaSense API getting started](https://developer.alpha-sense.com/api/getting-started) and [subscription pricing](https://www.alpha-sense.com/pricing/).

### Authentication compatibility

The public AlphaSense GraphQL example sends a bearer token, an x-api-key header and a clientid header together. Some enterprise deployments have different endpoint and credential requirements. The node exposes one authentication mode and no separate arbitrary headers field in the supplied form. Verify whether the backend supports every required header before testing. Do not send credentials to non-approved URLs.

### Use cases

- Retrieve authorized research-document metadata for an internal workflow.
- Filter and organize licensed search results for further processing.
- Connect an enterprise-approved AlphaSense API endpoint to an automation.

## 2. Configuration

The following parameter names, selector choices and defaults are taken from the supplied form. Runtime behavior is not independently verified.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the connection task. |
| apiBaseUrl | Yes | Approved AlphaSense API base URL. |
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
| none | No credentials; only for an explicitly approved endpoint that does not require authentication. |
| bearer | Bearer token, normally sent in Authorization. |
| apiKeyHeader | API key in an authorized request header. |
| apiKeyQuery | API key in a query parameter, only if provider explicitly requires it. |
| customHeader | Custom credential header; confirm which field supplies its value. |

### Prerequisites

- The final user’s own authorized enterprise API entitlement, account-approved endpoint and current credentials.
- An approved test document identifier and permission to retrieve its metadata.
- Confirmation that the node can send all required authentication headers and a JSON POST body.

### Example workflow — conditional document lookup

Objective: retrieve the identifier of one known, licensed test document using AlphaSense’s documented searchByDocId GraphQL query only after the authentication mapping is confirmed.

| Manual Trigger | AlphaSense Access |
|---|---|
| Start execution on demand. | POST an authorized GraphQL document lookup. |

| Field | Value |
|---|---|
| label | AlphaSense-Document-Lookup |
| description | Retrieve authorized test document metadata. |
| apiBaseUrl | https://api.alpha-sense.com (SaaS example; verify account endpoint) |
| endpointPath | /gql (SaaS GraphQL path) |
| method | POST |
| authType | bearer (only if all required headers are supported) |
| accessToken | Authorized token from the account; use secrets. |
| authHeaderName | Authorization |
| query / limit | Leave query blank; avoid unintended default URL parameters. |
| bodyJson | See the illustrative JSON payload on page 4. |
| resultsPath | Leave blank to inspect the full response first. |

Use account-specific endpoint and approved authentication settings. The SaaS documentation also requires x-api-key and clientid headers; the above values alone are not a complete authentication configuration.

## 4. Payload, execution and validation

### Illustrative JSON body

Replace TEST_DOCUMENT_ID with an authorized document ID. This example requests only the identifier, not full licensed content.

```json
{"query":"query { searchByDocId(id: \"TEST_DOCUMENT_ID\") { id } }"}
```

Source: [searchByDocId GraphQL query reference](https://developer.alpha-sense.com/api/graphql/graph-ql-types/queries/search-by-doc-id). Verify the account-specific schema and request headers first.

### Execution steps — after prerequisites are met

1. Connect a Manual Trigger to AlphaSense Access. Configure the authorized endpoint, method and request body.
2. Store credentials securely and confirm the provider-required headers, JSON content type, and retry policy. Do not execute if the node cannot satisfy the authentication requirements.
3. Execute one read-only lookup and inspect both GraphQL data and errors. Confirm that the returned ID matches the authorized test document.

### Expected result

A successful GraphQL request may return the requested identifier under data.searchByDocId. GraphQL can also return errors even with a successful HTTP status. The actual Fusion Automation response shape and resultsPath extraction have not been tested.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Authorized document and valid credentials | Requested identifier returned. |
| Expired token / missing API headers | Authorization failure or provider error. |
| Unavailable or unlicensed document | Null result or access-related error. |
| Malformed body or unsupported endpoint | Request or GraphQL validation error. |
| Rate limit / temporary service error | Provider may reject temporarily; verify retry handling. |

### Completion status

Done partiel — documentation and conditional example workflow prepared. Live testing requires the final user’s licensed enterprise API access, approved sample data and confirmation of multi-header authentication support. No actual execution output has been captured.
