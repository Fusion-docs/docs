---
node_id: "git"
title: "Git"
description: "Work with Git repositories and GitHub from a workflow."
category: "DevOps & Cloud Management"
subcategory: "Version Control"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - git
  - github
  - repository
  - version-control
  - devops
related_nodes:
  - if-else
  - schedule-trigger
---

<!-- SECTION: header -->
# Git

> **Category:** DevOps & Cloud Management | **Subcategory:** Version Control | **Type:** Action Node

Work with Git repositories and GitHub from a workflow.

> ⚠️ **This node was not tested.** Only its form was checked. With `Clone Repository` selected, the form has no field for the address of the repository.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Git** node runs Git actions. You first choose a `resource`: Auth, Repository, Branch, File, Commit, Remote, Tag, Stash, Log or Conflict. The other fields depend on it.

### Use Cases

- Read information about a repository
- Prepare automated actions on a repository

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Repository Resource

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `resource` | `enum` | ✅ Yes | `Repository` | Part of Git to work on |
| `repositoryOperation` | `enum` | ❌ No | `Get Repository Info` | Action on the repository |
| `data.workingDir` | `string` | ❌ No | `./` | Folder of the repository on the server |

| Operation | What it does |
|---|---|
| `Init Repository` | Creates a new repository |
| `Clone Repository` | Copies a remote repository. Not usable from the form, see Troubleshooting |
| `Fork Repository (via API GitHub/GitLab)` | Copies a repository on the provider |
| `Delete Repository (remote API)` | Deletes a remote repository |
| `Get Repository Info` | Reads information about a repository |

> ⚠️ `Delete Repository` removes the remote repository. Check the target before you run it.

The fields of the other resources were not checked.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The result of the Git action |
| `error` | `Error` | The request failed or a setting is wrong |

The content of the answer was not observed.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Repository Information

```json
{
  "resource": "Repository",
  "repositoryOperation": "Get Repository Info",
  "data": {
    "workingDir": "./"
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read information about a repository
```

1. Set `data.workingDir` to a repository that the Fusion server can read.
2. Save, start the workflow and fire the **Manual Trigger**.
3. The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### There is no field for the repository URL

**Cause:** The `Clone Repository` form shows only `workingDir`.

**Solution:** The node needs this field to be added by its developers.

#### The folder is not a repository

**Cause:** `workingDir` does not contain a Git repository.

**Solution:** Point to a folder that contains one.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [If-Else](/docs/if-else) - Check the result
- [Schedule Trigger](/docs/schedule-trigger) - Run at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
