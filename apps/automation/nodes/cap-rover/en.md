---
node_id: "cap-rover"
title: "CapRover"
description: "List the apps of your CapRover server and deploy a Docker image to an app."
category: "DevOps & Cloud Management"
subcategory: "Developer Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - caprover
  - deploy
  - docker
  - server
related_nodes:
  - docker
  - http-request
  - function
---

<!-- SECTION: header -->
# CapRover

> **Category:** DevOps & Cloud Management | **Subcategory:** Developer Tools | **Type:** Action Node

Manage the apps of [CapRover](https://caprover.com), a free tool that runs apps on your own server with Docker.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node does one of two operations: list the apps of the server, or deploy a new version of an app from a Docker image.

A Docker image is a package that contains an app and all that it needs to run, such as `nginx:1.27-alpine`.

### Use Cases

- Check every morning which version of each app is running
- Deploy a new version when an image is ready
- Go back to an earlier version by deploying its image

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

You need a CapRover server that is already installed: see [Get started](https://caprover.com/docs/get-started.html).

1. Drag a **Manual Trigger**, a **CapRover** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **CapRover** node. In **captainUrl**, type the address of your CapRover dashboard. In **password**, type the password that you use to open it. Keep the operation `list_apps`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your apps.

The password gives access to the whole server. Keep it secret.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| captainUrl | `captainUrl` | `string` | ✅ Yes | — | The address of the dashboard, with `https://`: `https://captain.apps.example.com` |
| password | `password` | `string` | ✅ Yes | — | The password of the dashboard |
| Operation | `operation` | `string` | ✅ Yes | `list_apps` | `list_apps` or `deploy_app` |
| appName | `appName` | `string` | For `deploy_app` | — | The name of the app. Create the app in CapRover first |
| imageName | `imageName` | `string` | For `deploy_app` | — | The Docker image with its version: `nginx:1.27-alpine` |

### Two-Factor Login

The node signs in with the password only. It does not work with an account that also asks for a code.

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
| `success` | `object` | The answer of CapRover |
| `error` | `Error` | A field is missing, the password is wrong, or the server does not answer |

### Output Structure

**`list_apps`:** the apps are in `data.appDefinitions`. This example shows the most useful fields.

```json
{
  "status": 100,
  "description": "App definitions are retrieved.",
  "data": {
    "appDefinitions": [
      {
        "appName": "my-website",
        "instanceCount": 1,
        "deployedVersion": 1,
        "versions": [
          { "version": 0, "timeStamp": "2026-12-25T16:49:38.540Z", "deployedImageName": "caprover/caprover-placeholder-app:latest" },
          { "version": 1, "timeStamp": "2026-12-25T16:49:40.587Z", "deployedImageName": "nginx:1.27-alpine" }
        ],
        "envVars": [],
        "forceSsl": false,
        "isAppBuilding": false
      }
    ],
    "rootDomain": "apps.example.com"
  }
}
```

**`deploy_app`:**

```json
{
  "status": 100,
  "description": "Deploy is done",
  "data": {}
}
```

| Field | Description |
|-------|-------------|
| `status` | `100` when the operation worked. Another number means that CapRover refused it |
| `description` | What CapRover did, or why it refused |
| `deployedVersion` | The number of the version that is running. Find it in `versions` |
| `instanceCount` | How many copies of the app are running. `0` means that the app is stopped |
| `envVars` | The settings of the app. They can contain passwords, so do not send the full result to other people |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Deploy a New Version

| Field | Value |
|-------|-------|
| captainUrl | `https://captain.apps.example.com` |
| password | Your password |
| Operation | `deploy_app` |
| appName | `my-website` |
| imageName | `nginx:1.27-alpine` |

The app `my-website` must exist in CapRover. The new version replaces the one that is running.

---

### Example: Stop the Workflow when CapRover Refuses

A refusal can also go to the `success` output, with another `status`. Add a **Function** node after the **CapRover** node:

```javascript
if (input.status !== 100) {
  throw new Error(input.description);
}

return input;
```

The next steps then run only when the operation worked.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the apps of CapRover
```

Type the address and the password of your CapRover, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the name, the image, the date and the number of copies of each app, and the **Log** node shows them.

### Common Patterns

- **Automatic deploy:** Webhook Trigger → CapRover (`deploy_app`) → Function → message to the team
- **Daily check:** Schedule Trigger → CapRover (`list_apps`) → Function → Email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The new version is the same as the old one

**Cause:** An image name such as `my-app:latest` does not say which version you want.

**Solution:** Give each version its own name, such as `my-app:1.4.0`.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `CapRover Login Failed` | The password is wrong, the account asks for a code, or there were too many wrong passwords | Check the password in the dashboard. After several wrong passwords, wait 30 seconds |
| `fetch failed` | The address is wrong, `https://` is missing, or the server is stopped | Open the same address in your browser |
| `Unexpected end of JSON input`, `is not valid JSON` | The address is not a CapRover dashboard | Use the address that starts with `captain.` |
| `App Name and Image Name required` | **appName** or **imageName** is empty | Fill in both |
| `could not be found. Make sure that you have created the app` | The app does not exist. This text is in `description` | Create the app in CapRover, with the same name |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Docker](/docs/docker) - Manage Docker containers and images
- [HTTP Request](/docs/http-request) - Call another service
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
