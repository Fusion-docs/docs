---
node_id: "circle-members"
title: "Circle Members"
description: "List, retrieve or invite community members."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags: [circle, community, members]
related_nodes: [circle-spaces]
---

<!-- SECTION: header -->
# Circle Members

> **Category:** Communication & Messaging → Chat & Collaboration | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List, retrieve or invite community members. Use the community member ID returned by the list. Inviting a member can send an email.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Choose Developers → Tokens in your community and create an Admin API v2 token. Enter it in `apiToken`.

| Operation | Additional fields |
| --- | --- |
| `listMembers` | None |
| `getMember` | `memberId` |
| `inviteMember` | `email`, `name` |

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
title: List Circle Members
```
<!-- /SECTION: examples -->
