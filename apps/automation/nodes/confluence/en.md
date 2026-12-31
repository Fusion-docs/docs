---
node_id: "confluence"
title: "Confluence"
description: "Create, read, update and delete Confluence pages and blog posts, add comments, labels and attachments, list spaces and search with CQL."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - confluence
  - atlassian
  - wiki
  - documentation
  - knowledge-base
related_nodes:
  - confluence-trigger
  - jira
  - notion-pages
---

<!-- SECTION: overview -->
# Confluence

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Confluence Cloud**, Atlassian's team wiki, from a workflow: create and update pages and blog posts (replace the body, or add to it), read and list them, comment, label, attach files, list spaces and search with CQL. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Meeting notes:** Create a page from a meeting summary under the team's notes page.
- **Release notes:** Append each merged change to a release page, with a version comment.
- **Reports:** Publish a weekly report as a blog post, with the CSV attached.
- **Knowledge search:** Find the pages that match a CQL query and send them to a chat or an AI step.

### Operations

| Operation | Confluence endpoint | What it does |
|-----------|---------------------|--------------|
| `createPage` | `POST /wiki/api/v2/pages` | Creates a page in a space, optionally under a parent page or as a draft. |
| `getPage` | `GET /wiki/api/v2/pages/{id}` | One page, with its body and labels. |
| `updatePage` | `PUT /wiki/api/v2/pages/{id}` | Changes the title, the body (replace, append or prepend) or the parent of a page. |
| `deletePage` | `DELETE /wiki/api/v2/pages/{id}` | Moves a page to the trash. |
| `listPages` | `GET /wiki/api/v2/pages` | Pages, optionally of one space or with an exact title. |
| `getPageChildren` | `GET /wiki/api/v2/pages/{id}/direct-children` | The direct children of a page. |
| `createBlogPost`, `getBlogPost`, `updateBlogPost`, `deleteBlogPost`, `listBlogPosts` | `/wiki/api/v2/blogposts` | The same for blog posts. |
| `addComment` | `POST /wiki/api/v2/footer-comments` | Adds a comment at the bottom of a page or blog post, or replies to one. |
| `listComments` | `GET /wiki/api/v2/{pages or blogposts}/{id}/footer-comments` | The comments of a page or blog post. |
| `addLabels` | `POST /wiki/rest/api/content/{id}/label` | Adds labels. |
| `removeLabels` | `DELETE /wiki/rest/api/content/{id}/label` | Removes labels. |
| `listLabels` | `GET /wiki/api/v2/{pages or blogposts}/{id}/labels` | The labels of a page or blog post. |
| `uploadAttachment` | `PUT /wiki/rest/api/content/{id}/child/attachment` | Attaches a file (a file with the same name gets a new version). |
| `listAttachments` | `GET /wiki/api/v2/{pages or blogposts}/{id}/attachments` | The attachments, with download links. |
| `listSpaces` | `GET /wiki/api/v2/spaces` | Spaces, optionally by key or type. |
| `getSpace` | `GET /wiki/api/v2/spaces/{id}` | One space. |
| `search` | `GET /wiki/rest/api/search` | A CQL search. |
| `getCurrentUser` | `GET /wiki/rest/api/user/current` | The account the token belongs to. |
| `apiRequest` | any | Any other call under `/wiki/` on your site. |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `siteUrl` | `string` | Yes | Your Confluence Cloud site, e.g. `https://your-company.atlassian.net` (any URL of the site works, and `your-company` alone too). |
| `email` | `string` | Yes | Email address of the Atlassian account the API token belongs to. |
| `apiToken` | `string` | Yes | An Atlassian API token. |

To get a token: open **id.atlassian.com → Security → Create and manage API tokens → Create API token** (the classic token, without scopes). The node can do what that account can do in Confluence.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `createPage` | One of the operations above. |
| `space` | `string` | create, lists, getSpace | | Space key (`ENG`, from the URL `/spaces/ENG/`) or numeric space ID. Required to create and for `getSpace`; for lists, limits them to this space. |
| `contentId` | `string` | single-item operations, comments, labels, attachments | | Numeric ID of the page or blog post, from its URL (`.../pages/123456/...`) or from create and list operations. |
| `contentType` | `enum` | comments, labels, attachments | `page` | `page` or `blogpost`: what `contentId` is. |
| `title` | `string` | create, update, listPages, listBlogPosts | | Required to create; empty on update keeps the current title; on lists, only items with exactly this title. |
| `content` | `string` | create, update, addComment | | The body, in `contentFormat`. Required for a comment; empty on update keeps the body. |
| `contentFormat` | `enum` | create, update, addComment | `storage` | `storage` (Confluence's HTML-like format: `<p>`, `<h2>`, `<ul>`, `<table>`), `text` (plain text, kept as typed), `wiki` (wiki markup: `h1. Title`, `*bold*`) or `atlas_doc_format` (an ADF JSON document). |
| `updateMode` | `enum` | updatePage, updateBlogPost | `replace` | `replace`: the content replaces the body. `append` or `prepend`: added after or before the current body (`storage` or `text` only). |
| `versionMessage` | `string` | updatePage, updateBlogPost | | Note saved with the new version, shown in the page history. |
| `parentId` | `string` | createPage, updatePage | | Parent page ID. Empty on create: under the space's home page. On update: moves the page. |
| `draft` | `boolean` | createPage, createBlogPost | `false` | On: saved as a draft, not published. |
| `parentCommentId` | `string` | addComment | | ID of a comment to reply to. |
| `labels` | `string` | addLabels, removeLabels | | A label, or several separated by commas. Lowercase, no spaces. |
| `fileUrl` | `string` | uploadAttachment | | Direct `https` link to the file (redirects are not followed), up to 20 MB. |
| `fileContent` | `string` | uploadAttachment | | The file in base64, up to 20 MB, instead of `fileUrl`. |
| `fileName` | `string` | uploadAttachment | | Name of the attachment, e.g. `report.pdf`. Required with `fileContent`; with `fileUrl`, empty takes the name from the URL. |
| `attachmentComment` | `string` | uploadAttachment | | Short description saved with the attachment. |
| `bodyFormat` | `enum` | get, lists, listComments | `storage` | Format of the returned bodies: `storage`, `atlas_doc_format`, `view` (rendered HTML, single page or blog post only) or `none` (faster lists). |
| `sort` | `enum` | lists, getPageChildren | `-modified-date` | `-modified-date`, `modified-date`, `-created-date`, `created-date`, `title`, `-title`, `id`, `-id`; `child-position` and `-child-position` for child pages. A leading `-` means newest or last first. |
| `spaceKeys` | `string` | listSpaces | | Only these spaces, e.g. `ENG,HR`. |
| `spaceType` | `enum` | listSpaces | `any` | `global`, `personal`, `collaboration`, `knowledge_base` or `any`. |
| `cql` | `string` | search | | A CQL query, e.g. `type = page AND space = ENG AND text ~ "release" ORDER BY lastmodified DESC`. |
| `limit` | `number` | lists, search | `25` | Items to return, from 1 to 250 (search: at most 100). |
| `cursor` | `string` | lists, search | | For the next page: the `nextCursor` of the previous run. |
| `method` | `enum` | apiRequest | `GET` | `GET`, `POST`, `PUT` or `DELETE`. |
| `path` | `string` | apiRequest | | Path under `/wiki/`, e.g. `/wiki/api/v2/tasks`. |
| `query` | `object` | apiRequest | | Query parameters; a list becomes comma-separated values. |
| `body` | `object` | apiRequest | | JSON body for `POST` and `PUT`. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Confluence, from 1000 to 300000 ms. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.summary }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result described below, or Confluence's answer. |
| `error` | `object` | The error, as `{ name, message, status }` (`status` is the HTTP status from Confluence, when there is one). |

### Output Examples

#### createPage, updatePage, getPage

The page as Confluence returns it, plus `url`, its address in the browser:

```json
{
  "id": "123456",
  "status": "current",
  "title": "Weekly notes 2026-12-31",
  "spaceId": "98307",
  "parentId": "65538",
  "version": { "number": 2, "message": "Added action items" },
  "url": "https://your-company.atlassian.net/wiki/spaces/ENG/pages/123456/Weekly+notes+2026-12-31"
}
```

#### List operations

```json
{
  "pages": [{ "id": "123456", "title": "Weekly notes 2026-12-31", "url": "https://your-company.atlassian.net/wiki/spaces/ENG/pages/123456" }],
  "count": 1,
  "hasMore": true,
  "nextCursor": "eyJpZCI6IjEyMzQ1NiJ9"
}
```

The list key is `pages`, `blogPosts`, `children`, `comments`, `labels`, `attachments` (each with a `downloadUrl`), `spaces` or, for `search`, `results` (with `totalSize`). Put `nextCursor` in `cursor` to read the next page.

#### Other operations

- `deletePage`, `deleteBlogPost`: `{ "id", "deleted": true }`.
- `addLabels`: `{ "id", "added": [...], "labels": [...] }`; `removeLabels`: `{ "id", "removed": [...] }`.
- `uploadAttachment`: `{ "id", "fileName", "size", "attachment", "attachments" }`.
- `getSpace`, `getCurrentUser`, `addComment` and `apiRequest` return Confluence's answer (with `url` when it has one).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a Confluence page
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **Confluence:** Creates the page.
3. **Log Node:** Displays the new page and its link.

### Example Configurations

#### Meeting notes under a parent page

```json
{
  "siteUrl": "https://your-company.atlassian.net",
  "email": "bot@your-company.com",
  "apiToken": "{{ secrets.CONFLUENCE_API_TOKEN }}",
  "operation": "createPage",
  "space": "ENG",
  "parentId": "65538",
  "title": "Meeting notes {{ input.date }}",
  "content": "{{ input.summary }}",
  "contentFormat": "text"
}
```

#### Append to a release page

```json
{
  "siteUrl": "https://your-company.atlassian.net",
  "email": "bot@your-company.com",
  "apiToken": "{{ secrets.CONFLUENCE_API_TOKEN }}",
  "operation": "updatePage",
  "contentId": "123456",
  "content": "<p>{{ input.change }}</p>",
  "updateMode": "append",
  "versionMessage": "Added {{ input.change }}"
}
```

#### Pages updated this week in a space

```json
{
  "siteUrl": "https://your-company.atlassian.net",
  "email": "bot@your-company.com",
  "apiToken": "{{ secrets.CONFLUENCE_API_TOKEN }}",
  "operation": "search",
  "cql": "type = page AND space = ENG AND lastmodified >= now(\"-7d\") ORDER BY lastmodified DESC",
  "limit": 50
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows. Prefer the token of a dedicated account that can only reach the spaces the workflow needs.

- The node only calls your site in HTTPS, and never follows a redirect, so the token cannot be sent anywhere else.
- IDs are checked before the request is built, and `apiRequest` only accepts paths under `/wiki/` on your site.
- The token is never logged and is replaced by `[REDACTED]` if it shows up in an error.
- An update reads the current version first and saves the next one, so Confluence refuses it (`409`) instead of overwriting a change made in between.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Confluence error [401]: ... Check the email and the API token ...`
- **Cause:** The token is wrong or revoked, or the email is not the one of the token's account.
- **Solution:** Create a new token at id.atlassian.com and use the same account's email.

#### `Confluence error [403]: ...`
- **Cause:** The account cannot see or edit this space or content.
- **Solution:** Ask a space admin for permission, or use an account that has it.

#### `Confluence error [404]: ...`
- **Cause:** The ID is wrong, or the account cannot see the content (Confluence answers `404` for hidden content too).
- **Solution:** Check the ID in the page's URL and the account's permissions.

#### `Confluence error [400]: A page with this title already exists ...`
- **Cause:** Page titles must be unique within a space.
- **Solution:** Use another title, or update the existing page.

#### `Confluence error [409]: ...`
- **Cause:** The page changed while the node was updating it.
- **Solution:** Run again.

#### `Confluence error [429]: ...`
- **Cause:** Confluence is limiting requests.
- **Solution:** Wait a moment and space out the runs.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
