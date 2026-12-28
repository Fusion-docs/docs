---
node_id: "git"
title: "Git"
description: "The Git action provides Git and GitHub integration."
category: "DevOps & Cloud Management"
subcategory: "Version Control"
language: "en"
---

# Git

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Git action provides Git and GitHub integration. The resource selector exposes Auth, Repository, Branch, File, Commit, Remote, Tag, Stash, Log and Conflict. The available operation and configuration depend on the selected resource.

| Property | Value |
|---|---|
| Node ID | git |
| Type | Action node |

### Repository configuration

The following fields were visible in the supplied Repository configuration.

| Parameter | Type | Required / default | Description |
|---|---|---|---|
| label | String | Yes | Display name. |
| description | String | Yes | Purpose of the action. |
| resource | Enum | Repository | Selects the Git resource. |
| repositoryOperation | Enum | Get Repository Info | Selects the repository operation. |
| data.workingDir | String | ./ | Working directory used for repository operations. |

### Repository operations

| Operation | Purpose |
|---|---|
| Init Repository | Initialize a local Git repository. |
| Clone Repository | Create a local copy of a remote repository. |
| Fork Repository (via API GitHub/GitLab) | Create a fork using the remote provider API. |
| Delete Repository (remote API) | Delete a remote repository; requires appropriate access. |
| Get Repository Info | Retrieve information about an existing repository. |

Remote operations may require credentials, permissions and service-specific configuration. Additional operation-specific fields have not been confirmed.

## 2. Basic workflow example

```fusion-workflow
src: example.workflow.json
```

Manual Trigger → Git (Clone Repository)

This example is intended to demonstrate cloning a public Git repository without credentials. Select Repository as the resource and Clone Repository as the operation. A repository URL and a writable destination are needed for a complete clone configuration.

### Visible example configuration

```json
{
  "resource": "Repository",
  "repositoryOperation": "Clone Repository",
  "data": {
    "workingDir": "./"
  }
}
```

### Configuration limitation

When Clone Repository was selected, the form continued to display only the Working Directory field in the Data section. No Repository URL field was visible, including after reopening the configuration. Consequently, the remote repository cannot be specified through the observed form. The example above records the visible parameters only and is not a complete executable clone configuration.

To use this example, the node must expose the repository URL or document an alternative supported way to supply it. A writable destination is also required. No execution output is available for this example.

### Input and outputs

| Port | Description |
|---|---|
| Input | Receives a trigger event or upstream workflow data. |
| Success | Designed to return the result of the selected Git operation; exact output fields have not been observed. |
| Error | Designed to return failure information; no error output was captured for this configuration. |
