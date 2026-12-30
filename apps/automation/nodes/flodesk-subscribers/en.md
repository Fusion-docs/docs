---
node_id: "flodesk-subscribers"
title: "Flodesk Subscribers"
description: "List, retrieve, create or update Flodesk subscribers."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [flodesk, email, marketing]
related_nodes: [flodesk-segments]
---

<!-- SECTION: header -->
# Flodesk Subscribers

> **Category:** Communication & Messaging → Email | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List, retrieve, create or update Flodesk subscribers. Look up a subscriber by ID or email. The upsert operation uses the email to create a subscriber or update an existing record.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a Flodesk API key. Bind it through a credential expression. The default operation is `listSubscribers`.

| Operation | Inputs |
| --- | --- |
| `listSubscribers` | No additional fields |
| `getSubscriber` | subscriber |
| `upsertSubscriber` | email, optional firstName and lastName |

[Official API documentation](https://developers.flodesk.com/)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each input triggers one request. Success returns the provider response, including pagination metadata for the first page when available. Empty success responses return `{"success": true}`. Missing inputs and API failures use the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect subscribers.

```fusion-workflow
src: example.workflow.json
title: List Flodesk subscribers
```
<!-- /SECTION: examples -->
