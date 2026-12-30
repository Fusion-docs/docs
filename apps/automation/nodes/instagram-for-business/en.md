---
node_id: "instagram-for-business"
title: "Instagram for Business"
description: "List recent Instagram media or publish a photo with an optional caption."
category: "actions"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: [meta, instagram, business]
related_nodes: [facebook-messenger, facebook-graph]
---

<!-- SECTION: header -->
# Instagram for Business

> **Category:** Web Search & Information → Social Media | **Type:** Action Node
<!-- /SECTION: header -->

<!-- SECTION: overview -->
## Overview

Use the Instagram professional account linked to your Facebook Page. Start with `listMedia` to check the account before publishing.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

| Field | What to enter |
| --- | --- |
| `accessToken` | Facebook Login token with access to the linked account and permission for the selected action. |
| `operation` | Choose `listMedia` (default) or `publishPhoto`. |
| `accountId` | Numeric Instagram business account ID. A username or Facebook Page ID will fail. |
| `limit` | Number of media items to list, from 1 to 100. Defaults to 25. |
| `imageUrl` | Required for publishing. Use a public, direct JPEG URL that Meta can fetch without signing in. |
| `caption` | Optional text to publish with the photo. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Listing returns a `data` array with media IDs, types, URLs, captions when available, permalinks and timestamps. Publishing creates a container, checks its status and publishes once it is ready. The result contains the published media ID. If processing times out, the node stops before publishing.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: examples -->
## Example Workflow

Enter the access token and account ID, select `listMedia` and set the limit to 5. Run the workflow and open a `permalink` from the log to verify the account.

```fusion-workflow
src: example.workflow.json
title: Review recent Instagram posts
```
<!-- /SECTION: examples -->

<!-- SECTION: related -->
## Related

- [Facebook Messenger](/docs/facebook-messenger)
- [Facebook Graph API](/docs/facebook-graph)
<!-- /SECTION: related -->
