---
node_id: "google-sts"
title: "Google STS (Security Token Service)"
description: "Exchange and check tokens with the Google Security Token Service."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google-sts
  - security
  - tokens
  - authentication
  - google-cloud
related_nodes:
  - http-request
  - google-big-query-query
---

<!-- SECTION: header -->
# Google STS (Security Token Service)

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Exchange a token of another identity provider for a Google Cloud token, or check a token, with the Security Token Service.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The Security Token Service is used by companies that let an outside identity, such as an AWS, Azure or OpenID Connect account, work on Google Cloud without a service account key. This is called [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation).

Most workflows do not need this node: the other Google nodes get their access token on their own from a refresh token.

### Use Cases

- Get a short-lived Google Cloud token from the token of another provider.
- Check whether a token is still active.

### How It Works

1. The node reads the request written as JSON text.
2. It sends it to the Security Token Service.
3. The answer leaves on `success`; a refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | `string` | Yes | — | OAuth client id |
| `clientSecret` | `string` | Yes | — | OAuth client secret |
| `redirectUri` | `string` | No | `http://localhost` | Redirect URI of the OAuth client |
| `refreshToken` | `string` | No | — | OAuth refresh token |
| `accessToken` | `string` | No | — | OAuth access token |

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `token` | `token`, `introspect` or `oauthtoken` |
| `tokenRequest` | `string` | No | — | The exchange request, for `token` |
| `introspectRequest` | `string` | No | — | The token to check, for `introspect` |
| `oauthTokenRequest` | `string` | No | — | The OAuth exchange request, for `oauthtoken` |

The three request fields take **JSON text**. Their content is described in the [Security Token Service API](https://cloud.google.com/iam/docs/reference/sts/rest).

### Before you start

An administrator must create a workload identity pool and a provider in Google Cloud. Without them, `token` has nothing to exchange.

Tokens are secrets. Do not leave them in a **Log** node, and never put them in an example workflow or in a repository.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Google for the chosen operation |
| `error` | `Error` | Google refused the call, or a field is missing |

### Output Structure

`token` and `oauthtoken` give the new token and its lifetime. `introspect` tells whether the token is active.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Exchange a token

```json
{
  "operation": "token",
  "tokenRequest": "{\"grantType\":\"urn:ietf:params:oauth:grant-type:token-exchange\",\"audience\":\"//iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/POOL_ID/providers/PROVIDER_ID\",\"scope\":\"https://www.googleapis.com/auth/cloud-platform\",\"requestedTokenType\":\"urn:ietf:params:oauth:token-type:access_token\",\"subjectTokenType\":\"urn:ietf:params:oauth:token-type:jwt\",\"subjectToken\":\"{{input.token}}\"}"
}
```

`PROJECT_NUMBER` is the number of the project, not its id.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Exchange a token with Google STS
```

The workflow is **Manual Trigger -> Google STS (Security Token Service) -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `Request contains an invalid argument`

Google received the request but refused its content. Check that the JSON text holds real values: a made-up token, a wrong `audience` or a missing field gives this error.

#### `invalid_grant` or an invalid subject token

The token to exchange has expired, or it does not come from the provider named in `audience`.

#### An invalid audience

Check the whole path: it starts with `//iam.googleapis.com/`, and uses the project number.

#### The request is not valid JSON

The field takes text. Check the quotes and the commas, and keep the whole request in one JSON object.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [http-request](/docs/http-request)
- [google-big-query-query](/docs/google-big-query-query)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
