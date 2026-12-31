---
node_id: "mighty-networks-spaces"
title: "Mighty Networks Spaces"
description: "Look up spaces and manage space membership."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags: [mighty-networks, community, spaces]
related_nodes: [mighty-networks-members]
---

<!-- SECTION: header -->
# Mighty Networks Spaces

> **Category:** Communication & Messaging → Chat & Collaboration | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Look up spaces and manage space membership. Use a user ID for membership changes. Removing a member affects only the selected space.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use an Admin API bearer token in `apiToken` and the numeric `networkId` for the same network.

| Operation | Additional fields |
| --- | --- |
| `listSpaces` | None |
| `getSpace` | `spaceId` |
| `listSpaceMembers` | `spaceId` |
| `addMember` | `spaceId`, `userId` |
| `removeMember` | `spaceId`, `userId` |

[Official setup guide](https://docs.onmighty.com/admin-api)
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
title: List Mighty Networks Spaces
```
<!-- /SECTION: examples -->
