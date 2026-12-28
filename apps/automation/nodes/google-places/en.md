---
node_id: "google-places"
title: "Google Places API node"
description: "The Google Places API node retrieves information about geographic places using Google Places services."
category: "Web Search & Information"
subcategory: "Search & Reference"
language: "en"
---

# Google Places API node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Google Places API node retrieves information about geographic places using Google Places services. It supports text-based and nearby search, autocomplete suggestions, place details and place photos.

| Property | Value |
|---|---|
| Package | google |
| Node ID | google-places |
| Documentation status | Partially complete — live execution pending |

### Available operations

| Operation | Purpose |
|---|---|
| autocomplete | Return place predictions for partial search text. |
| searchNearby | Find places within a specified geographic area. |
| searchText | Find places matching a natural-language query. |
| getPlace | Retrieve information about a specific place. |
| getPhoto | Retrieve a photo associated with a place. |

The supplied form displays searchText. Other operation names are confirmed, but their additional fields and actual output formats remain unverified.

### Billing and cost controls

Google Maps Platform normally requires a billing-enabled project for Places API access. Pricing is usage-based and includes monthly no-cost caps for eligible SKUs. For Places API (New), returned fields can affect the applicable SKU. See [Places API usage and billing](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing).

An API key or OAuth token can authorize supported Places (New) requests. The supplied Fusion Automation form uses OAuth credentials; no API-key input is visible. Google offers limited no-cost demo-key prototyping, but compatibility with this node is not established.

### Field mask requirement

Places API (New) requires a response field mask for Text Search, Nearby Search and Place Details. No field-mask control is visible in the supplied form. Confirm whether the backend sends an appropriate field mask; its contents can affect billing. See [Choose fields to return](https://developers.google.com/maps/documentation/places/web-service/choose-fields).

## 2. Configuration

The following fields are visible for searchText. Exact runtime argument mapping and requirements may differ from the UI.

| Parameter | Required in UI | Description / displayed default |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the search task. |
| clientId | Yes | OAuth 2.0 client identifier. |
| clientSecret | Yes | OAuth 2.0 client secret. |
| redirectUri | No | OAuth callback URI. Default: http://localhost. |
| refreshToken | No | Credential used to obtain a new access token. |
| accessToken | No | OAuth credential for authorized requests. |
| operation | Selector | Choose the operation. Displayed: searchText. |
| searchTextQuery | No | Natural-language query. Required by the underlying Text Search API. |
| searchTextData | No | Optional group of search refinements. |

### Text search refinements

| Nested parameter | Description |
|---|---|
| locationBias | Prefer a geographical area; results may fall outside it. |
| locationRestriction | Restrict results to a geographical area. Do not combine with locationBias. |
| includedType | Prefer a supported place type, e.g., museum. |
| maxResultCount | Requested result limit; Google has deprecated this in favor of pageSize. |
| languageCode | Preferred response language, e.g., en. |
| regionCode | Region code for response formatting and search bias, e.g., MA. |
| rankPreference | Ranking preference: RELEVANCE or DISTANCE for categorical searches. |

Parameter details: [Text Search (New) reference](https://developers.google.com/maps/documentation/places/web-service/text-search). The supplied fields support expressions; the node’s expected encoding for location objects and its pagination behavior require validation.

## 3. Example workflow

```fusion-workflow
src: example.workflow.json
```

Objective: retrieve a small list of museums matching a text query in Rabat, Morocco.

### Prerequisites

- A company-approved Google Cloud project with billing enabled and Places API enabled.
- An authorized OAuth client and access token with the appropriate Places scope; refresh token where applicable.
- Approved API quotas and usage budget. Confirm the node’s field mask before running.

Reference: [Set up Places API (New)](https://developers.google.com/maps/documentation/places/web-service/get-api-key).

| Manual Trigger | Google Places API |
|---|---|
| Start execution on demand. | searchText — retrieve matching places. |

### Example configuration

| Field | Value |
|---|---|
| label | Places-Search-Museums |
| description | Search for museums in Rabat. |
| clientId / clientSecret | Authorized OAuth credentials; use secure storage. |
| redirectUri | Authorized OAuth redirect URI. |
| refreshToken / accessToken | Authorized token(s), as applicable. |
| operation | searchText |
| searchTextQuery | Museums in Rabat, Morocco |
| searchTextData.includedType | museum |
| searchTextData.maxResultCount | 5 (legacy field; confirm behavior) |
| searchTextData.languageCode | en |
| searchTextData.regionCode | MA |
| searchTextData.rankPreference | RELEVANCE |
| locationBias / locationRestriction | Leave both empty; city already specified in query. |

### Execution steps

1. Connect a Manual Trigger to the node and select searchText.
2. Configure the approved credentials, query and refinements. Confirm the backend’s field mask.
3. Save and execute once, then inspect results and verify the response fields and result count.

## 4. Validation and error handling

### Expected result

A successful Text Search (New) response may contain matching place records with identifiers, names or addresses, depending on the requested field mask. The actual Fusion Automation output schema, result counts and pagination have not been confirmed.

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid query and credentials | Matching place records or an empty result. |
| Missing / invalid credentials | Authentication error or authorized refresh. |
| Billing disabled / API not enabled | Provider may reject access. |
| Invalid query, filters or missing field mask | Provider may reject the request. |
| Quota exhausted | Rate-limit or quota error. |

### Validation checklist

| Test | Status |
|---|---|
| Text search and count limit | Not run |
| Nearby search and autocomplete | Not run |
| Place details and photos | Not run |
| Auth, billing and quota errors | Not run |
| Field mask and pagination | Not verified |

### Security and data handling

Keep OAuth secrets and tokens out of workflow documentation and logs. Use approved non-sensitive queries. Request only the necessary fields to control billing. Follow applicable Google Maps Platform terms for storage, display and attribution of returned place data and photos.

### Completion status

Done partiel — node overview, visible configuration and proposed example workflow are documented. Live testing is pending on an approved billing-enabled project. Other operation-specific fields, response field masks and the maxResultCount compatibility remain unverified.
