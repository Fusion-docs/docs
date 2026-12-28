---
node_id: "scientific-alpha-sense-access"
title: "AlphaSense Access"
description: "Send requests to the AlphaSense API with your own account."
category: "Web Search & Information"
subcategory: "Scientific Research"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - alphasense
  - market-research
  - graphql
  - research
  - enterprise
related_nodes:
  - scientific-google-patents-access
  - split-out
---

<!-- SECTION: header -->
# AlphaSense Access

> **Category:** Web Search & Information | **Subcategory:** Scientific Research | **Type:** Action Node

Send requests to the AlphaSense API with your own account.

> ⚠️ **This node was not tested.** AlphaSense needs an enterprise subscription with API access, which we did not have. The settings below come from the node form, and no result from Fusion is shown. The public AlphaSense example sends three headers (bearer token, `x-api-key` and `clientid`), but the node can send only one credential.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AlphaSense Access** node sends an HTTP request to the AlphaSense API. You choose the address, the method and the body. The node does not give you a subscription.

### Use Cases

- Read the metadata of research documents
- Connect an approved AlphaSense endpoint to a workflow

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get Access

Ask your AlphaSense account team to enable the API. See [API getting started](https://developer.alpha-sense.com/api/getting-started) and [pricing](https://www.alpha-sense.com/pricing/).

### Request

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `apiBaseUrl` | `string` | ✅ Yes | — | Address of the AlphaSense API |
| `endpointPath` | `string` | ❌ No | — | Path of the request |
| `method` | `enum` | ❌ No | `GET` | `GET` or `POST` |
| `query` | `string` | ❌ No | — | Words to search for |
| `limit` | `number` | ❌ No | `10` | Number of results asked for |
| `queryParamName` | `string` | ❌ No | `q` | Name of the search parameter |
| `limitParamName` | `string` | ❌ No | `limit` | Name of the limit parameter |
| `additionalParamsJson` | `string` | ❌ No | — | Other parameters, as JSON |
| `bodyJson` | `string` | ❌ No | — | Body of a `POST`, as JSON |
| `resultsPath` | `string` | ❌ No | — | Place of the results in the answer |

### Authentication

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `authType` | `enum` | ❌ No | `bearer` | How to send the credential, see below |
| `accessToken` | `string` | ❌ No | — | Access token |
| `apiKey` | `string` | ❌ No | — | API key |
| `authHeaderName` | `string` | ❌ No | `Authorization` | Name of the header |
| `authQueryName` | `string` | ❌ No | `api_key` | Name of the address parameter |

| authType | What it does |
|---|---|
| `none` | Sends no credential |
| `bearer` | Sends a bearer token |
| `apiKeyHeader` | Sends the key in a header |
| `apiKeyQuery` | Sends the key in the address |
| `customHeader` | Sends it in a header with your own name |

> ⚠️ Keep your credentials private, and send them only to addresses given by your provider.

### Retries

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `retryAttempts` | `number` | ❌ No | `4` | Number of attempts |
| `retryBaseDelayMs` | `number` | ❌ No | `3000` | First waiting time between attempts, in milliseconds |
| `retryMaxDelayMs` | `number` | ❌ No | `30000` | Longest waiting time, in milliseconds |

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
| `success` | `object` | The answer of the API |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer could not be checked. Use the **Log** node to see it. A GraphQL API can return errors inside a successful answer.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Read One Document ID

Replace `TEST_DOCUMENT_ID` with a document you have access to. See the [query reference](https://developer.alpha-sense.com/api/graphql/graph-ql-types/queries/search-by-doc-id).

```json
{
  "apiBaseUrl": "https://api.alpha-sense.com",
  "endpointPath": "/gql",
  "method": "POST",
  "authType": "bearer",
  "bodyJson": "{\"query\": \"query { searchByDocId(id: \\\"TEST_DOCUMENT_ID\\\") { id } }\"}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Look up one AlphaSense document
```

1. Check the address and the required headers with your provider.
2. Open the node and enter your credential in `apiKey` or `accessToken`.
3. Replace `TEST_DOCUMENT_ID` in `bodyJson`.
4. Save, start the workflow and fire the **Manual Trigger**.
5. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Access is refused

**Cause:** The key or token is wrong, or your account has no API access.

**Solution:** Check the credential and ask your provider about your access.

#### Headers are missing

**Cause:** Your AlphaSense API needs several headers.

**Solution:** The node sends only one credential. Ask its developers for more headers.

#### The results are empty or not where you expect

**Cause:** `resultsPath` or a parameter name does not match the API.

**Solution:** Leave `resultsPath` empty, read the full answer in the **Log** node, then set it.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Patents Access](/docs/scientific-google-patents-access) - Search patents
- [Split Out](/docs/split-out) - Handle the results one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
