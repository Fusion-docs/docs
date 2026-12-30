---
node_id: "klaviyo-profiles"
title: "Klaviyo Profiles"
description: "List, retrieve, create or update Klaviyo profiles."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [klaviyo, email, marketing]
related_nodes: [klaviyo-lists]
---

<!-- SECTION: header -->
# Klaviyo Profiles

> **Category:** Communication & Messaging → Email | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List, retrieve, create or update Klaviyo profiles. The upsert operation matches profiles by email. Use the returned profile ID for list membership.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a private API key with read or write scopes for the profiles and lists you use. Bind it through a credential expression. The default operation is `listProfiles`.

| Operation | Inputs |
| --- | --- |
| `listProfiles` | No additional fields |
| `getProfile` | profileId |
| `upsertProfile` | email, optional firstName and lastName |

[Official API documentation](https://developers.klaviyo.com/en/reference/create_or_update_profile)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each input triggers one request. Success returns the provider response, including pagination metadata for the first page when available. Empty success responses return `{"success": true}`. Missing inputs and API failures use the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect profiles.

```fusion-workflow
src: example.workflow.json
title: List Klaviyo profiles
```
<!-- /SECTION: examples -->
