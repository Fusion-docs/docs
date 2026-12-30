---
node_id: "beehiiv-subscriptions"
title: "beehiiv Subscriptions"
description: "List, get or create subscriptions for one publication."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags: [beehiiv, email, marketing]
related_nodes: [beehiiv-publications]
---

<!-- SECTION: header -->
# beehiiv Subscriptions

> **Category:** Communication & Messaging → Email | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

List, get or create subscriptions for one publication. All operations require a publication ID. Welcome emails are off by default. Creating a subscription leaves previously unsubscribed readers inactive.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a beehiiv API key. Bind it through a credential expression. The default operation is `listSubscriptions`.

| Operation | Inputs |
| --- | --- |
| `listSubscriptions` | publicationId |
| `getSubscription` | publicationId, subscriptionId |
| `createSubscription` | publicationId, email, optional sendWelcomeEmail |

[Official API documentation](https://developers.beehiiv.com/api-reference/subscriptions)
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Each input triggers one request. Success returns the provider response, including pagination metadata for the first page when available. Empty success responses return `{"success": true}`. Missing inputs and API failures use the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Set the credential and publication ID and run the manual trigger to inspect subscriptions.

```fusion-workflow
src: example.workflow.json
title: List beehiiv subscriptions
```
<!-- /SECTION: examples -->
