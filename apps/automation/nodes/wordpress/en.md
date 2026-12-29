---
node_id: "wordpress"
title: "WordPress"
description: "Automate WordPress operations including creating, retrieving, updating, and managing posts, pages, and users"
category: "business-commerce"
subcategory: "cms-publishing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags: ["wordpress"]
related_nodes: [log]
---

<!-- SECTION: overview -->
# WordPress

> **Category:** Business & Commerce | **Type:** Action Node

Automate WordPress operations including creating, retrieving, updating, and managing posts, pages, and users.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

Use a disposable WordPress site containing the default published sample post. Set Site URL and the REST authentication value for that site; select Post, GetAll, and search for `Hello world`.

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `siteUrl` | text | Yes | — | Base URL of your WordPress instance (e.g., https://example.com) |
| `authToken` | text | Yes | — | WordPress REST API authentication token (Basic Auth or Application Password) |
| `operationType` | choice | Yes | `"Post"` | Choose the entity type to operate on: Post, Page, or User Choices: `Post`, `Page`, `User`. |
| `action` | choice | Yes | `"Get"` | CRUD operation to perform Choices: `Create`, `Get`, `GetAll`, `Update`, `Delete`. |
| `id` | text | No | — | Post, Page, or User ID (required for Get, Update, Delete operations) |
| `title` | text | No | — | Title of the post/page |
| `content` | text | No | — | HTML content for post/page |
| `excerpt` | text | No | — | Short excerpt or description |
| `status` | choice | No | `"draft"` | Publication status Choices: `publish`, `draft`, `pending`. |
| `author` | number | No | — | Author user ID |
| `featuredMedia` | number | No | — | Featured image/media ID |
| `categories` | list | No | — | Array of category IDs (Posts only) |
| `tags` | list | No | — | Array of tag IDs (Posts only) |
| `parentPageId` | number | No | — | Parent page ID (Pages only) |
| `menuOrder` | number | No | — | Menu order for page (Pages only) |
| `username` | text | No | — | Username (required for user creation) |
| `email` | text | No | — | Email address |
| `password` | text | No | — | User password (for user creation/update) |
| `firstName` | text | No | — | First name |
| `lastName` | text | No | — | Last name |
| `userRoles` | list | No | — | User roles (e.g., ['subscriber', 'editor']) |
| `page` | number | No | `1` | Page number for pagination |
| `perPage` | number | No | `10` | Items per page (max 100) |
| `search` | text | No | — | Search query |
| `orderBy` | choice | No | — | Field to order results by Choices: `date`, `id`, `title`, `author`. |
| `orderDirection` | choice | No | `"desc"` | Sort order (ascending or descending) Choices: `asc`, `desc`. |
| `roles` | list | No | — | Filter users by roles |
| `forceDelete` | boolean | No | `false` | Skip trash and force permanent deletion |
| `reassignUserId` | number | No | — | User ID to reassign content when deleting a user |
| `meta` | record | No | — | Custom metadata fields |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

Connect a trigger or an upstream action to **Input**. **Success** provides the result or event. Connect **Error** to a separate path to handle rejected requests or connection failures.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Find a published sample post
```

Use a disposable WordPress site containing the default published sample post. Set Site URL and the REST authentication value for that site; select Post, GetAll, and search for `Hello world`.

Log shows the published sample post that matches the search. This example doesn’t change or publish anything.
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [Log](/docs/log): Inspect the data emitted by this node.
<!-- /SECTION: related -->
