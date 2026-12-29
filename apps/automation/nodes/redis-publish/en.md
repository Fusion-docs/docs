---
node_id: "redis-publish"
title: "Redis Publish"
description: "Publish a message to a Redis pub/sub channel"
category: "databases-memory"
subcategory: "cache-memory"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["redis-publish"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# Redis Publish

> **Category:** Databases & Memory | **Type:** Action Node

Publish a message to a Redis pub/sub channel.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an isolated Redis instance reachable by the Fusion worker. Configure the connection, run a test subscriber, and set the channel to `example-events` and message to `hello`.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `host` | text | Yes | `"localhost"` | Address of the service to connect to. |
| `port` | number | Yes | `6379` | Sets port. |
| `username` | text | No | — | Sets username. |
| `password` | text | No | — | Connection credential. Bind securely through Fusion Secrets. |
| `db` | number | Yes | `0` | Sets db. |
| `channel` | text | Yes | — | Sets channel. |
| `message` | text | Yes | — | Sets message. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Publish a message to a test Redis channel
```

Use an isolated Redis instance reachable by the Fusion worker. Configure the connection, run a test subscriber, and set the channel to `example-events` and message to `hello`.

Log shows the publish response. The test subscriber receives `hello` on `example-events`.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
