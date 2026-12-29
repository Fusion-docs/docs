---
node_id: "nextcloud-update-user"
title: "Nextcloud - Update User"
description: "Update user details via Nextcloud OCS Users API"
category: "storage-files"
subcategory: "cloud-drives"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["nextcloud-update-user"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# Nextcloud - Update User

> **Category:** Storage & Files | **Type:** Action Node

Update user details via Nextcloud OCS Users API.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an isolated Nextcloud instance and an account authorized to update a disposable test user. Set the OCS connection, the test user ID, and a new sample display name. Leave unrelated fields unchanged.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `connection` | object | Yes | — | Object with properties: baseUrl, username, password |
| `connection.baseUrl` | text | Yes | — | Address of the service to connect to. |
| `connection.username` | text | Yes | — | Sets username. |
| `connection.password` | text | Yes | — | Connection credential. Bind securely through Fusion Secrets. |
| `userId` | text | Yes | — | Sets userId. |
| `password` | text | No | — | Connection credential. Bind securely through Fusion Secrets. |
| `displayName` | text | No | — | Sets displayName. |
| `email` | text | No | — | Sets email. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Change the display name of a demo account
```

Use an isolated Nextcloud instance and an account authorized to update a disposable test user. Set the OCS connection, the test user ID, and a new sample display name. Leave unrelated fields unchanged.

Log shows the OCS response; the demo account shows the updated display name.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
