---
node_id: "bitbucket"
title: "Bitbucket"
description: "List and create the repositories and pull requests of Bitbucket Cloud."
category: "DevOps & Cloud Management"
subcategory: "Developer Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - bitbucket
  - git
  - repository
  - pull-request
related_nodes:
  - github
  - gitlab
  - http-request
  - function
---

<!-- SECTION: header -->
# Bitbucket

> **Category:** DevOps & Cloud Management | **Subcategory:** Developer Tools | **Type:** Action Node

Work with the repositories and the pull requests of [Bitbucket Cloud](https://bitbucket.org), the code hosting service of Atlassian.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each node does one operation: list the repositories, create a repository, open a pull request, and so on.

A pull request asks the team to review the changes of a branch before they are added to another branch.

### Key Features

- **Repositories:** List, read and create them
- **Pull requests:** List the open ones, read one, and open a new one

### Use Cases

- Send the open pull requests to the team every morning
- Create a repository for each new project
- Open a pull request when a branch is ready

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **Bitbucket** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Bitbucket** node. In **Username**, type the email of your Atlassian account. In **AppPassword**, type your API token. Fill in **Workspace** and keep the operation `listRepositories`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your repositories.

### Get Your API Token

Bitbucket has replaced app passwords with API tokens.

1. Open the [API tokens](https://id.atlassian.com/manage-profile/security/api-tokens) page of your Atlassian account. It is also under **Security** in the account settings.
2. Click **Create API token with scopes**, give it a name and an end date, and choose **Bitbucket**.
3. Choose the scopes below, create the token and copy it immediately.

| Scope | Needed for |
|-------|------------|
| `read:repository:bitbucket` | Listing and reading repositories |
| `admin:repository:bitbucket` | `createRepository` |
| `read:pullrequest:bitbucket` | Listing and reading pull requests |
| `write:pullrequest:bitbucket` | `createPullRequest`, together with `read:pullrequest:bitbucket` |

The scopes of a token cannot be changed later. To add one, create a new token.

### Workspace and Repo Slug

Open the repository in your browser. The address contains both:

```text
https://bitbucket.org/WORKSPACE/REPO_SLUG
```

### Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listRepositories` | List the repositories of the workspace | **Workspace** |
| `getRepository` | Read a repository | **Workspace**, **Repo Slug** |
| `createRepository` | Create an empty repository | **Workspace**, **Repository Data** with **Name** |
| `listPullRequests` | List the open pull requests | **Workspace**, **Repo Slug** |
| `getPullRequest` | Read a pull request, open or closed | **Workspace**, **Repo Slug**, **Pr ID** |
| `createPullRequest` | Open a pull request | **Workspace**, **Repo Slug**, **Pr Data** |

The list also has `listIssues`, `getIssue` and `createIssue`. Do not use them: Atlassian closed the issues of Bitbucket in 2026. Use [Jira](https://www.atlassian.com/software/jira) or another tool for your issues.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Username | `username` | `string` | ✅ Yes | — | The email of your Atlassian account, not your Bitbucket name |
| AppPassword | `appPassword` | `string` | ✅ Yes | — | Your API token |
| Operation | `operation` | `string` | ✅ Yes | `listRepositories` | What to do: see the table above |
| Workspace | `workspace` | `string` | ✅ Yes | — | The workspace, as in the address |
| Repo Slug | `repoSlug` | `string` | See the table above | — | The repository, as in the address. `createRepository` does not use it |
| Repository Data | `repositoryData` | `object` | For `createRepository` | — | The new repository: see below |
| Pr ID | `prId` | `string` | For `getPullRequest` | — | The number of the pull request, such as `1` |
| Pr Data | `prData` | `object` | For `createPullRequest` | — | The new pull request: see below |

### Repository Data

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Name | `name` | `string` | ✅ Yes | — | Small letters, numbers and hyphens, without spaces: `my-project` |
| Is Private | `is_private` | `boolean` | ❌ No | — | Turn it on so that only the people you invite see the repository |
| Description | `description` | `string` | ❌ No | — | A short text about the repository |

### Pr Data

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Title | `title` | `string` | ✅ Yes | — | The title of the pull request |
| Source → Branch → Name | `source.branch.name` | `string` | ✅ Yes | — | The branch with the changes |
| Destination → Branch → Name | `destination.branch.name` | `string` | ❌ No | The main branch | The branch that receives the changes |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Bitbucket |
| `error` | `Error` | A field is missing, or Bitbucket refused the request |

### Output Structure

These examples show the most useful fields. Bitbucket returns more.

**`listRepositories` and `listPullRequests`:** the list is in `values`. It has 10 items at most.

```json
{
  "values": [
    { "id": 1, "title": "Update the README", "state": "OPEN" }
  ],
  "pagelen": 10,
  "size": 1,
  "page": 1
}
```

**`getRepository` and `createRepository`:**

```json
{
  "full_name": "my-workspace/my-project",
  "name": "my-project",
  "slug": "my-project",
  "description": "The website of the company",
  "is_private": true,
  "mainbranch": { "name": "main", "type": "branch" },
  "links": { "html": { "href": "https://bitbucket.org/my-workspace/my-project" } }
}
```

**`getPullRequest` and `createPullRequest`:**

```json
{
  "id": 1,
  "title": "Update the README",
  "state": "OPEN",
  "author": { "display_name": "Sara Alami" },
  "source": { "branch": { "name": "new-readme" } },
  "destination": { "branch": { "name": "main" } },
  "created_on": "2026-12-25T14:25:23.064900+00:00",
  "links": { "html": { "href": "https://bitbucket.org/my-workspace/my-project/pull-requests/1" } }
}
```

| Field | Description |
|-------|-------------|
| `size` | The total number of items, even when the list shows only 10 |
| `slug` | The value to use in **Repo Slug** |
| `id` | The number of the pull request, to use in **Pr ID** |
| `state` | `OPEN`, `MERGED`, `DECLINED` or `SUPERSEDED` |
| `links.html.href` | The page to open in a browser |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Create a Private Repository

| Field | Value |
|-------|-------|
| Operation | `createRepository` |
| Workspace | `my-workspace` |
| Repository Data → Name | `my-project` |
| Repository Data → Is Private | On |

---

### Example: Open a Pull Request

| Field | Value |
|-------|-------|
| Operation | `createPullRequest` |
| Workspace | `my-workspace` |
| Repo Slug | `my-project` |
| Pr Data → Title | `Update the README` |
| Pr Data → Source → Branch → Name | `new-readme` |

**Destination** is empty, so the changes go to the main branch.

---

### Example: Read the Pull Request of an Earlier Step

**Pr ID** needs a text, and the `id` of a pull request is a number. Convert it first:

1. Add a **Function** node after the **Bitbucket** node that opens the pull request:

```javascript
return { id: String(input.id) };
```

2. Add a second **Bitbucket** node with `getPullRequest`. Next to **Pr ID**, click **Expression**, open **Function**, then `success`, and choose `id`.

---

### Example: Get More than 10 Repositories

Use an **HTTP Request** node, with the same email and token:

| Field | Value |
|-------|-------|
| URL | `https://api.bitbucket.org/2.0/repositories/my-workspace?pagelen=50` |
| Method | `GET` |
| Authentication | `basic` |
| Username | Your Atlassian email |
| Password | Your API token |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the open pull requests of a repository
```

Type your own email, token, workspace and repository, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the title, the author and the link of each pull request, and the **Log** node shows them.

### Common Patterns

- **Morning reminder:** Schedule Trigger → Bitbucket (`listPullRequests`) → Function → Slack
- **New project:** Webhook Trigger → Bitbucket (`createRepository`) → message to the team

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A pull request is missing in the list

**Cause:** `listPullRequests` returns only the open ones, 10 at most.

**Solution:** Use `getPullRequest` with its number.

#### The repository is not created

**Cause:** The name has a space or a capital letter, or this repository exists already.

**Solution:** Use a name such as `my-project`, and check it in Bitbucket.

### Error Reference

| Message starts with | Cause | Solution |
|---------------------|-------|----------|
| `Bitbucket API error (401)` | The email or the token is wrong, or the token has expired | Type the Atlassian email in **Username**, and check the token |
| `Bitbucket API error (403)` | The token does not have the scope of this operation | Create a token with the scopes of **Get Your API Token** |
| `Bitbucket API error (404)` | The workspace, the repository or the pull request does not exist, or you cannot see it | Copy the names from the address in your browser |
| `Bitbucket API error (400)` | A branch does not exist, the title is empty, or the name of the repository is not accepted | Check **Pr Data** or **Repository Data** |
| `Bitbucket API error (410)` | The operation uses the issues, which are closed | Use another tool for issues |
| `Workspace is required` | **Workspace** is empty | Fill it in |
| `Workspace and repo slug are required` | **Workspace** or **Repo Slug** is empty | Fill them in |
| `Workspace and repository name are required` | **Name** is empty in **Repository Data** | Type a name |
| `Workspace, repo slug, and PR ID are required` | **Pr ID** is empty | Type the number of the pull request |
| `prId: Invalid string` | The value chosen with **Expression** is a number | Convert it with `String(…)` in a **Function** node |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [GitHub](/docs/github) - Work with GitHub repositories
- [GitLab](/docs/gitlab) - Work with GitLab projects
- [HTTP Request](/docs/http-request) - Call the other parts of the Bitbucket API
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
