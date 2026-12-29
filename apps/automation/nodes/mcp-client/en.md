---
node_id: "mcp-client"
title: "MCP Client"
description: "Connect to a Model Context Protocol (MCP) server to list its tools or call one."
category: "Security & Networking"
subcategory: "APIs & Protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
---

<!-- SECTION: header -->
# MCP Client

> **Category:** Security & Networking | **Subcategory:** APIs & Protocols | **Type:** Action Node

Connect to a Model Context Protocol (MCP) server to list its tools or call one.

<!-- /SECTION: header -->

<!-- SECTION: configuration -->
## Configuration

| Setting | Description |
| --- | --- |
| URL | Enter the MCP server endpoint. |
| Transport Type | Choose HTTP, Server-Sent Events (SSE), or WebSocket to match the server. |
| List Tools Only | Turn on to list tools without calling one. |
| Tool name and arguments | To call a tool, turn off List Tools Only, select the tool by name, and supply a JSON object matching its input schema. |

<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts the operation with the configured settings. |
| Success | Returns the advertised tools or the selected tool’s result. |
| Error | Reports invalid settings or a request failure. |

<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Integration

```fusion-workflow
src: example.workflow.json
title: List tools from Microsoft Learn
```

1. In MCP Client, choose **HTTP** and enter `https://learn.microsoft.com/api/mcp`.
2. Turn on **List Tools Only**. This public endpoint does not require a key for listing.
3. Start the workflow. Log displays the available tools without invoking one.

<!-- /SECTION: workflow-example -->
