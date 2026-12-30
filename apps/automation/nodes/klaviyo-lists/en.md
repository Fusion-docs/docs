---
node_id: "klaviyo-lists"
title: "Klaviyo Lists"
description: "Browse lists or add a profile to a list."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [klaviyo, email, marketing]
related_nodes: [klaviyo-profiles]
---

<!-- SECTION: header -->
# Klaviyo Lists

> **Category:** Communication & Messaging → Email | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Browse lists or add a profile to a list. Add an existing profile using its ID and the target list ID. List membership alone does not grant marketing consent.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a private API key with read or write scopes for the profiles and lists you use. Bind it through a credential expression. The default operation is `listLists`.

| Operation | Inputs |
| --- | --- |
| `listLists` | No additional fields |
| `addProfileToList` | profileId, listId |

[Official API documentation](https://developers.klaviyo.com/en/reference/get_lists)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each input triggers one request. Success returns the provider response, including pagination metadata for the first page when available. Empty success responses return `{"success": true}`. Missing inputs and API failures use the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect lists.

```fusion-workflow
src: example.workflow.json
title: List Klaviyo lists
```
<!-- /SECTION: examples -->
