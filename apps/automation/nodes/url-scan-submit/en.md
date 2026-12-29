---
node_id: "url-scan-submit"
title: "URLScan Submit URL"
description: "Submit a URL for scanning by URLScan.io"
category: "security-networking"
subcategory: "security-intelligence"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["url-scan-submit"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# URLScan Submit URL

> **Category:** Security & Networking | **Type:** Action Node

Submit a URL for scanning by URLScan.io.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Bind a urlscan.io test key with private-scan access. Enter `https://example.com/`, set Visibility to **Private**, and leave optional inputs blank.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `url` | text | Yes | — | Address of the service to connect to. |
| `visibility` | choice | No | `"public"` | Choices: `public`, `unlisted`, `private`. |
| `tags` | list | No | — | Sets tags. |
| `customAgent` | text | No | — | Sets customAgent. |
| `referer` | text | No | — | Sets referer. |
| `apiKey` | text | Yes | — | Sets apiKey. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Submit one private scan of example.com
```

Bind a urlscan.io test key with private-scan access. Enter `https://example.com/`, set Visibility to **Private**, and leave optional inputs blank.

Log shows the scan ID and visibility. Use URLScan Get Result to retrieve the completed result.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
