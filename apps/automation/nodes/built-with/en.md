---
node_id: "built-with"
title: BuiltWith Tech Lookup
description: Retrieve technology-stack information for a website or domain using the BuiltWith API.
category: security-nodes
subcategory: security-intelligence
version: 1.0.0
language: en
last_updated: '2026-12-29'
author: Fusion Team
tags:
- builtwith
- web
- technology
- lookup
related_nodes:
- http-fingerprint
- ip-geolocation
- what-cms
---


<!-- SECTION: header -->

# BuiltWith Tech Lookup

> **Category:** Security Intelligence | **Type:** Action Node

Retrieve available information about a website's technology stack, such as web servers, frameworks and other technologies, from BuiltWith's existing technology data. The node performs a provider lookup rather than directly scanning the target website.

<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->

## Configuration

### Prerequisites

- A BuiltWith account and valid API key with entitlement to the API endpoint used by the node.
- A public domain suitable for a technology lookup, such as a domain you own or an example domain.
- Sufficient API credits or applicable free access; the detailed Domain API may require paid credits. BuiltWith also offers a separate, limited Free API. The exact endpoint and entitlement required by this node could not be verified live.

### Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `domain` | string | No (UI) | — | Website domain to look up. Provide a domain explicitly for the example. |
| `apiKey` | string | Yes | — | Valid BuiltWith API key. Use a secret reference and do not expose it in exports or logs. |

### Outputs

The Success port is expected to return JSON containing available website technology information. This data is based on provider observations and may not reflect every technology or the current live state of a domain. The Error port reports request or authentication failures. The exact output schema was not confirmed.

<!-- /SECTION: configuration -->

---

<!-- SECTION: workflow-example -->

## Example Workflow

### Look up the technology stack of an example domain

```fusion-workflow
src: example.workflow.json
title: Look up website technologies with BuiltWith
```

1. Connect Manual Trigger to BuiltWith Tech Lookup.
2. Set Domain to `example.com`.
3. Supply an authorized BuiltWith API key with access to the required lookup endpoint. Store the key securely.
4. Connect Success to Log to inspect the returned technology information.

Expected behavior: a JSON response with available technology information for the example domain. No actual technologies are asserted for this domain. The workflow was prepared but not executed because authorized API access was unavailable. Confirm the endpoint, entitlement and response format before running.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: related -->

## Related

- [HTTP Header Fingerprint](/docs/http-fingerprint) – Identify technologies exposed by HTTP headers.
- [IP Geolocation](/docs/ip-geolocation) – Retrieve approximate IP location information.
- [What CMS](/docs/what-cms) – Identify a website's content management system.

See the [BuiltWith Domain API documentation](https://api.builtwith.com/domain-api) and [BuiltWith Free API documentation](https://api.builtwith.com/free-api) for access requirements.

<!-- /SECTION: related -->
