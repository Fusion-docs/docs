---
node_id: "beehiiv-publications"
title: "beehiiv Publications"
description: "List publications available to your API key."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [beehiiv, email, marketing]
related_nodes: [beehiiv-subscriptions]
---

<!-- SECTION: header -->
# beehiiv Publications

> **Category:** Communication & Messaging → Email | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List publications available to your API key. Copy the publication ID from the result to work with its subscriptions.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a beehiiv API key. Bind it through a credential expression. No operation selector is needed.

| Operation | Inputs |
| --- | --- |
| `listPublications` | No additional fields |

[Official API documentation](https://developers.beehiiv.com/api-reference/publications/)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each input triggers one request. Success returns the provider response, including pagination metadata for the first page when available. Empty success responses return `{"success": true}`. Missing inputs and API failures use the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect publications.

```fusion-workflow
src: example.workflow.json
title: List beehiiv publications
```
<!-- /SECTION: examples -->
