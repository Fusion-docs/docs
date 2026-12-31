---
node_id: "confluence-trigger"
title: "Confluence Trigger"
description: "Start a workflow when a Confluence page or blog post is published or updated, or when a comment is added."
category: "triggers"
subcategory: "Confluence"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - confluence
  - atlassian
  - wiki
  - trigger
  - polling
related_nodes:
  - confluence
---

<!-- SECTION: overview -->
# Confluence Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **when a Confluence page or blog post is published or updated, or when a comment is added**, in the whole site or in one space. The node checks Confluence on a timer, so nothing has to be set up in Confluence.

### Use Cases

- **Announcements:** When a blog post is published, share it in the team chat.
- **Documentation changes:** When a page of a space is updated, notify its owners with the version comment.
- **Review:** When a comment is added to a page, create a task for the page's author.
- **Indexing:** Send each new or updated page to a search index or an AI knowledge base.

### How it works

1. **Workflow starts:** The node checks the email and token, then reads the newest pages, blog posts or comments. They are remembered: what exists already never starts the workflow.
2. **Every few minutes:** The node reads the newest items again, up to the first one it has already seen.
3. **The workflow runs** once per new item (or new version, for updates), oldest first.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `siteUrl` | `string` | Yes | Your Confluence Cloud site, e.g. `https://your-company.atlassian.net`. |
| `email` | `string` | Yes | Email address of the Atlassian account the API token belongs to. |
| `apiToken` | `string` | Yes | An Atlassian API token, from **id.atlassian.com → Security → Create and manage API tokens**. |

The trigger only sees what this account can see.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `event` | `enum` | Yes | `newPage` | What starts the workflow (see below). |
| `space` | `string` | No | | For page and blog post events: only in this space (key from the URL `/spaces/ENG/`, or numeric ID). Empty: every space. |
| `pageId` | `string` | No | | For `newComment`: only comments on this page. Empty: comments on every page and blog post. |
| `includeBody` | `boolean` | No | `false` | For page and blog post events: the event carries the body in storage format. |
| `intervalMinutes` | `number` | No | `5` | How often to check Confluence, from 1 to 1440 minutes. |

| Event | When |
|-------|------|
| `newPage` | A page is published. |
| `updatedPage` | A new version of an existing page is saved. |
| `newBlogPost` | A blog post is published. |
| `updatedBlogPost` | A new version of an existing blog post is saved. |
| `newComment` | A comment is added at the bottom of a page or blog post. Inline comments are not included. |

Each version counts once. A page edited several times between two checks gives one event, for its latest version.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One event per new item (see below). |
| `error` | `object` | A check that failed while the workflow was running, as `{ name, message, status }`. Only the first failure of an outage is sent; the next successful check ends it. |

Problems when the workflow starts (wrong email or token, unknown space) are shown as a start error of the workflow.

### Event fields: pages and blog posts

| Field | Description |
|-------|-------------|
| `event` | The event, e.g. `updatedPage`. |
| `id` | ID of the page or blog post, to use with the **Confluence** node. |
| `title` | Its title. |
| `spaceId`, `parentId` | The space and parent page IDs. |
| `version` | Version number (1 for a new item). |
| `versionMessage` | The version comment, or `null`. |
| `authorId`, `updatedBy` | Account IDs of the creator and of the author of this version. |
| `createdAt`, `updatedAt` | When it was created, and when this version was saved. |
| `body` | The body in storage format, with `includeBody` on; otherwise `null`. |
| `url` | Its address in the browser. |
| `page` / `blogPost` | The whole item as Confluence returns it. |

### Event fields: comments

| Field | Description |
|-------|-------------|
| `id` | ID of the comment. |
| `pageId`, `blogPostId` | Where the comment was added. |
| `parentCommentId` | The comment it replies to, or `null`. |
| `body` | The comment in storage format. |
| `authorId`, `createdAt` | Who wrote it, and when. |
| `url` | Its address in the browser. |
| `comment` | The whole comment as Confluence returns it. |

### Output Example

```json
{
  "event": "updatedPage",
  "id": "123456",
  "title": "Onboarding guide",
  "spaceId": "98307",
  "parentId": "65538",
  "version": 4,
  "versionMessage": "Added the VPN section",
  "authorId": "5b10a2844c20165700ede21g",
  "updatedBy": "5b10ac8d82e05b22cc7d4ef5",
  "createdAt": "2026-11-02T08:15:00.000Z",
  "updatedAt": "2026-12-31T09:40:12.000Z",
  "body": null,
  "url": "https://your-company.atlassian.net/wiki/spaces/ENG/pages/123456/Onboarding+guide"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when a Confluence page is published
```

### How it flows

1. **Confluence Trigger:** Starts the workflow when a page is published.
2. **Log Node:** Displays the event.

### Example Configurations

#### Updated pages of a space

```json
{
  "siteUrl": "https://your-company.atlassian.net",
  "email": "bot@your-company.com",
  "apiToken": "{{ secrets.CONFLUENCE_API_TOKEN }}",
  "event": "updatedPage",
  "space": "ENG",
  "intervalMinutes": 5
}
```

#### Comments on one page

```json
{
  "siteUrl": "https://your-company.atlassian.net",
  "email": "bot@your-company.com",
  "apiToken": "{{ secrets.CONFLUENCE_API_TOKEN }}",
  "event": "newComment",
  "pageId": "123456"
}
```

To read the whole page in the next step, pass `{{ input.id }}` to the **Confluence** node's `getPage`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The node only reads: it never changes anything in Confluence.
- At start, it checks that Confluence accepted the email and token; a request treated as anonymous fails the start instead of watching public content only.
- The token is never logged and is replaced by `[REDACTED]` if it shows up in an error.
- When Confluence limits requests, the node waits for the time Confluence gives (or a minute) before checking again.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Confluence Trigger: Confluence did not accept the email and API token ...`
- **Cause:** The token is wrong or revoked, or the email is not the one of the token's account.
- **Solution:** Create a new token at id.atlassian.com and use the same account's email.

#### `Confluence error [404]: ...` when the workflow starts
- **Cause:** The space or page does not exist, or the account cannot see it.
- **Solution:** Check the space key or page ID, and the account's permissions.

#### `Confluence Trigger: could not check for ...: Confluence error [429] ...`
- **Cause:** Confluence is limiting requests.
- **Solution:** The node pauses by itself. If it happens often, raise `intervalMinutes`.

#### A comment did not start the workflow
- **Cause:** It is an inline comment (on selected text), which this trigger does not watch.
- **Solution:** Only comments added at the bottom of the page are included.

#### Old pages did not start the workflow
- **Cause:** Items that exist when the workflow starts are remembered, not sent.
- **Solution:** This is expected: only items that appear after the start run the workflow.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
