---
node_id: "google-places"
title: "Google Places API"
description: "Search places and read their details with Google Places."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google
  - places
  - maps
  - search
  - location
related_nodes:
  - tripadvisor-search
  - open-street-map
  - split-out
---

<!-- SECTION: header -->
# Google Places API

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Search places and read their details with Google Places.

> ⚠️ **This node was not tested.** The Places API needs a Google Cloud project with billing enabled, which we did not have. The settings below come from the node form, and no result from Fusion is shown.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Places API** node searches places by text or by area, suggests places while you type, and reads the details and photos of a place.

### Use Cases

- Find businesses of one type in a city
- Complete an address list
- Read the details of a place

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clientId` | `string` | ✅ Yes | — | OAuth 2.0 client ID |
| `clientSecret` | `string` | ✅ Yes | — | OAuth 2.0 client secret |
| `redirectUri` | `string` | ❌ No | `http://localhost` | Redirect address saved in your OAuth client |
| `refreshToken` | `string` | ⚠️ Depends | — | Token used to get new access tokens |
| `accessToken` | `string` | ⚠️ Depends | — | Token used to call the API |

Fill in `refreshToken` or `accessToken`. To get them, follow [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2/web-server) with an account that has the needed permissions.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### Operation

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ❌ No | `searchText` | `autocomplete`, `searchNearby`, `searchText`, `getPlace` or `getPhoto` |
| `searchTextQuery` | `string` | ⚠️ Depends | — | What to search for. Needed by `searchText` |
| `searchTextData` | `object` | ❌ No | — | Options of the search |

### Search Options

| Field | Description |
|---|---|
| `locationBias` | Prefer an area |
| `locationRestriction` | Keep only results inside an area. Do not use it with `locationBias` |
| `includedType` | Type of place, e.g. `museum` |
| `maxResultCount` | Maximum number of results. Google has replaced it with `pageSize` |
| `languageCode` | Language of the answer, e.g. `en` |
| `regionCode` | Region, e.g. `MA` |
| `rankPreference` | `RELEVANCE` or `DISTANCE` |

See the [Text Search reference](https://developers.google.com/maps/documentation/places/web-service/text-search) and the [prices](https://developers.google.com/maps/documentation/places/web-service/usage-and-billing).

> ⚠️ Google requires a [field mask](https://developers.google.com/maps/documentation/places/web-service/choose-fields) for searches and details. The form has no field for it, and we could not check what the node sends.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The places found |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked. Use the **Log** node to see it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Museums in Rabat

```json
{
  "operation": "searchText",
  "searchTextQuery": "Museums in Rabat, Morocco",
  "searchTextData": {
    "includedType": "museum",
    "maxResultCount": 5,
    "languageCode": "en",
    "regionCode": "MA",
    "rankPreference": "RELEVANCE"
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search museums in Rabat
```

1. Enable the Places API (New) in your project.
2. Open the node and fill in `clientId`, `clientSecret` and `refreshToken` or `accessToken`.
3. Save, start the workflow and fire the **Manual Trigger**.
4. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The request is refused for authentication

**Cause:** A token is missing, expired or revoked, or the account lacks a permission.

**Solution:** Create a new token and check the roles of the account.

#### The request is refused

**Cause:** Billing or the API is not enabled, or the field mask is missing.

**Solution:** Check the project settings. See [Set up the Places API](https://developers.google.com/maps/documentation/places/web-service/get-api-key).

#### Quota error

**Cause:** You reached the limit of your project.

**Solution:** Wait, or raise the quota.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Tripadvisor Search](/docs/tripadvisor-search) - Search places on Tripadvisor
- [OpenStreetMap](/docs/open-street-map) - Open map data
- [Split Out](/docs/split-out) - Handle the places one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
