---
node_id: "scientific-contify-access"
title: "Contify Access node"
description: "The Contify Access node connects to Contify using the final user’s own authorized account."
category: "Web Search & Information"
subcategory: "Scientific Research"
language: "en"
---

# Contify Access node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Contify Access node connects to Contify using the final user’s own authorized account. Contify provides structured business news and market intelligence through its REST News API. The node exposes configurable HTTP requests, authentication, request parameters and result extraction.

| Property | Value |
|---|---|
| Package | peer-only |
| Folder | scientific-research |
| Node ID | scientific-contify-access |
| Documentation status | Partially complete — API entitlement and live validation pending |

### Request methods

| Method | Purpose |
|---|---|
| GET | Retrieve authorized news or reference data from a supported endpoint. |
| POST | Submit structured data to a provider-approved endpoint, if supported. |

No fixed business-operation selector is visible. The configured endpoint and request method determine the action.

### Subscription and API access

Contify offers commercial News API subscriptions with access and rate limits depending on the subscription tier. It also advertises a seven-day trial, subject to availability and onboarding. See the [Contify News API](https://www.contify.com/news-api/) and [trial information](https://www.contify.com/resources/blog/top-business-news-apis-driven-saas-features/). The supplied node requires the user’s own API credentials; the node does not grant API entitlement.

### Authentication compatibility

The full [Contify developer reference](https://developer.contify.com/) was not accessible publicly during documentation. A third-party API profile reports that the v4.1 News API uses APPID and APPSECRET headers simultaneously. See [APIs.io authentication profile](https://apis.io/security/contify/contify-authentication/). Confirm these requirements against the account documentation. The supplied node has one auth-mode selector and no visible arbitrary-header configuration.

### Use cases

- Retrieve business news updates for an internal monitoring workflow.
- Track authorized company, industry or topic feeds.
- Organize licensed results for approved dashboards and alerts.

## 2. Configuration

The following parameter names, selector choices and defaults are taken from the supplied form. Runtime behavior is not independently verified.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the connection task. |
| apiBaseUrl | Yes | Approved Contify API base URL. |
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

- The user’s own authorized Contify API subscription or approved trial and current credentials.
- Account-approved API reference, endpoint and supported filters.
- Confirmation that the Fusion Automation backend can send all required headers and handle rate limits.

### Example workflow — conditional news retrieval

Objective: retrieve a small, authorized set of business news updates using a read-only GET request.

| Manual Trigger | Contify Access |
|---|---|
| Start execution on demand. | GET — retrieve authorized business news updates. |

### Proposed request configuration

| Field | Value |
|---|---|
| label | Contify-News-Updates |
| description | Retrieve business news for a test feed. |
| apiBaseUrl | https://api.contify.com (candidate; verify against account reference) |
| endpointPath | /v4.1/updates (candidate endpoint) |
| method | GET |
| authType | Provider-required header mode; verify multi-header support first. |
| apiKey / accessToken | Use approved stored credentials; never include them in URL. |
| query / queryParamName | Leave blank initially; use documented endpoint-specific filters. |
| limit / limitParamName | Use the documented page-size parameter and a small test count. |
| additionalParamsJson | Only approved filters, if applicable. |
| bodyJson / resultsPath | Leave blank for initial GET and full-response inspection. |

The example uses a candidate endpoint reported by APIs.io, not a verified account endpoint. The APPID and APPSECRET pairing must be supported by the node before it can run successfully.

## 4. Execution and validation

### Execution steps — after prerequisites are met

1. Connect a Manual Trigger to Contify Access. Confirm the account endpoint, supported query parameters and method.
2. Configure provider-approved authentication using stored secrets. Confirm that required headers can all be supplied and that any default query or limit fields are supported.
3. Run a single authorized read-only request. Inspect the status, returned records and pagination metadata; capture the actual node output.

### Expected result

The provider describes structured business news results with filters for companies, topics, source types and related attributes. A valid request should retrieve matching news data or an empty collection. Exact fields, pagination, authorized scope and resultsPath syntax are unverified. See [Contify News API endpoint and parameter overview](https://www.contify.com/resources/blog/why-contify-has-the-cleanest-and-the-most-granular-news-api/).

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid credentials and endpoint | Authorized news records or empty result. |
| Missing or invalid required headers | Access rejected. |
| Unsupported API version / endpoint | Provider rejects the request. |
| Invalid filter or pagination parameter | Provider validation error. |
| Subscription limit or rate limit | Provider may reject or throttle the request. |
| Temporary service failure | Verify retry timing and handling without overusing quota. |

### Security and licensing

Store API credentials securely. Never send them to an unverified host or include them in query strings unless the provider requires that mechanism. Restrict retrieval and redistribution to content permitted by the user’s Contify license. Verify retry behavior before using POST endpoints that can change remote state.

### Completion status

Done partiel — documentation and conditional example workflow prepared. Live testing requires the user’s own authorized Contify API access, account-specific documentation and confirmation of multiple authentication headers. No actual API response has been captured.
