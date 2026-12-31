---
node_id: "circle-spaces"
title: "Circle Spaces"
description: "List spaces or get a space by ID."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags: [circle, community, spaces]
related_nodes: [circle-members]
---

<!-- SECTION: header -->
# Circle Spaces

> **Category:** Communication & Messaging → Chat & Collaboration | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List spaces or get a space by ID. Copy a space ID from the list to retrieve its details.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Choose Developers → Tokens in your community and create an Admin API v2 token. Enter it in `apiToken`.

| Operation | Additional fields |
| --- | --- |
| `listSpaces` | None |
| `getSpace` | `spaceId` |

[Official setup guide](https://api.circle.so/apis/admin-api/quick-start)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Success returns the API response or `{ "success": true }` for an empty response. Lists return the first page. Supply numeric IDs as text. Invalid inputs and failed requests go to Error.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Configure the connection and run the manual trigger to inspect the first page.

```fusion-workflow
src: example.workflow.json
title: List Circle Spaces
```
<!-- /SECTION: examples -->
