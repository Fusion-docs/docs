---
node_id: "flodesk-segments"
title: "Flodesk Segments"
description: "List segments or add a subscriber to a segment."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [flodesk, email, marketing]
related_nodes: [flodesk-subscribers]
---

<!-- SECTION: header -->
# Flodesk Segments

> **Category:** Communication & Messaging → Email | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List segments or add a subscriber to a segment. Copy the segment ID from the list response. Add a subscriber using their ID or email.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a Flodesk API key. Bind it through a credential expression. The default operation is `listSegments`.

| Operation | Inputs |
| --- | --- |
| `listSegments` | No additional fields |
| `addToSegment` | subscriber, segmentId |

[Official API documentation](https://developers.flodesk.com/)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each input triggers one request. Success returns the provider response, including pagination metadata for the first page when available. Empty success responses return `{"success": true}`. Missing inputs and API failures use the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and run the manual trigger to inspect segments.

```fusion-workflow
src: example.workflow.json
title: List Flodesk segments
```
<!-- /SECTION: examples -->
