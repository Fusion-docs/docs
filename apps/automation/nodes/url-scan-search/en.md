---
node_id: "url-scan-search"
title: "URLScan Search"
description: "Search URLScan.io database with advanced queries"
category: "web-search-information"
subcategory: "search-reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["url-scan-search"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# URLScan Search

> **Category:** Web Search & Information | **Type:** Action Node

Search URLScan.io database with advanced queries.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Bind a urlscan.io key with search access. Enter the query `domain:example.com` and a small Size, such as `1`.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `query` | text | Yes | — | Sets query. |
| `size` | number | No | `100` | Sets size. |
| `offset` | number | No | `0` | Sets offset. |
| `apiKey` | text | No | — | Sets apiKey. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Search for results for example.com
```

Bind a urlscan.io key with search access. Enter the query `domain:example.com` and a small Size, such as `1`.

Log shows matching scan records, or an empty result if none match. The example does not submit a scan.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
