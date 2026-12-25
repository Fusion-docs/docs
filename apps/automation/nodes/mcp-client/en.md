---
node_id: "mcp-client"
title: "MCP Client"
description: "Connects to an MCP server to list or call its tools."
category: "Security & Networking"
subcategory: "APIs & Protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
---

<!-- SECTION: header -->
# MCP Client

> **Category:** Security & Networking | **Subcategory:** APIs & Protocols | **Type:** Action Node

Connects to a server that provides tools through the Model Context Protocol (MCP). The node can list those tools or call one.
<!-- /SECTION: header -->

---

<!-- SECTION: configuration -->
## Configuration

| Setting | Example |
| --- | --- |
| URL | `https://learn.microsoft.com/api/mcp` |
| Transport Type | HTTP |
| List Tools Only | On |
<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Port | Description |
| --- | --- |
| Input | Starts the example with the settings shown above. |
| Success | Returns the list of available tools when List Tools Only is on, or the tool response when a tool is called. |
| Error | Receives failures such as an unavailable service. |
<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

```fusion-workflow
src: example.workflow.json
title: MCP Client
```

Once starts the workflow. The MCP Client connects to Microsoft Learn’s public server without an API key. Log lists the tools available at the time of the run, including “microsoft_docs_search”. The example does not invoke a tool.
<!-- /SECTION: workflow-example -->
