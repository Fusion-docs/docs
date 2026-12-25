---
node_id: "azure-databricks"
title: "Azure Databricks"
description: "List, read, create and delete the Databricks workspaces of your Azure subscription."
category: "DevOps & Cloud Management"
subcategory: "Cloud & Hosting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - azure
  - databricks
  - cloud
  - workspace
related_nodes:
  - http-request
  - function
  - azure-active-directory
---

<!-- SECTION: header -->
# Azure Databricks

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting | **Type:** Action Node

Manage the workspaces of [Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/), the Microsoft service to work on big data.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A **workspace** is the place where a team keeps its Databricks notebooks, jobs and data. The node manages the workspaces themselves: it does not start a job or read data inside them.

### Use Cases

- List all the workspaces of your company
- Create a workspace for a new project
- Delete the workspace of a finished project

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **Azure Databricks** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Azure Databricks** node. Fill in **accessToken** and **subscriptionId**. Keep the operation `listWorkspaces`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your workspaces.

### Get Your Access Token

1. Install the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) on your computer, and sign in with `az login`.
2. Run this command:

```bash
az account get-access-token --resource https://management.azure.com/ --query accessToken -o tsv
```

3. Copy the text that it shows.

The token is valid for about one hour. After that, get a new one.

### Get Your Subscription ID

In the [Azure portal](https://portal.azure.com), search for **Subscriptions** and copy the **Subscription ID**.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| accessToken | `accessToken` | `string` | ✅ Yes | — | Your Azure access token |
| subscriptionId | `subscriptionId` | `string` | ✅ Yes | — | The ID of your Azure subscription |
| apiVersion | `apiVersion` | `string` | ❌ No | `2018-04-01` | The version of the Azure API. Leave it empty |
| Operation | `operation` | `string` | ✅ Yes | `listWorkspaces` | What to do: see the table below |
| Resource Group Name | `resourceGroupName` | `string` | All except `listWorkspaces` | — | The Azure group that contains the workspace |
| Workspace Name | `workspaceName` | `string` | All except `listWorkspaces` | — | The name of the workspace, from 3 to 64 characters |
| Workspace Data | `workspaceData` | `object` | For `createOrUpdateWorkspace` | — | The settings of the workspace: see below |

### Operations

| Operation | What it does |
|-----------|--------------|
| `listWorkspaces` | Return all the workspaces of the subscription |
| `getWorkspace` | Return one workspace |
| `createOrUpdateWorkspace` | Create a workspace, or replace the settings of a workspace that exists |
| `deleteWorkspace` | Delete a workspace. You cannot undo it |

### Workspace Data

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `location` | `string` | ✅ Yes | The Azure region: `westeurope` |
| `sku.name` | `string` | ❌ No | The price level: `premium` |
| `properties.managedResourceGroupId` | `string` | ✅ Yes | A group that Databricks creates for its own machines. Choose a name that does not exist yet |
| `tags` | `object` | ❌ No | Your own labels |

A workspace costs money when it runs machines. Check the [prices](https://azure.microsoft.com/en-us/pricing/details/databricks/) before you create one.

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
| `success` | `object` | The answer of Azure |
| `error` | `Error` | A field is missing, the token is too old, or Azure refused the request |

### Output Structure

**`listWorkspaces`:** the workspaces are in `value`.

```json
{
  "value": [
    {
      "id": "/subscriptions/…/resourceGroups/data-team/providers/Microsoft.Databricks/workspaces/sales",
      "name": "sales",
      "location": "westeurope",
      "sku": { "name": "premium" },
      "properties": {
        "provisioningState": "Succeeded",
        "workspaceId": "1234567890123456",
        "workspaceUrl": "adb-1234567890123456.16.azuredatabricks.net"
      }
    }
  ]
}
```

**`getWorkspace` and `createOrUpdateWorkspace`:** one workspace, with the same fields.

**`deleteWorkspace`:**

```json
{ "success": true }
```

| Field | Description |
|-------|-------------|
| `properties.provisioningState` | `Succeeded` when the workspace is ready |
| `properties.workspaceUrl` | The address of the workspace, to open it in your browser |

Azure needs some minutes to create or delete a workspace. Use `getWorkspace` to follow it.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Read One Workspace

| Field | Value |
|-------|-------|
| Operation | `getWorkspace` |
| Resource Group Name | `data-team` |
| Workspace Name | `sales` |

---

### Example: Create a Workspace

Prepare the settings in a **Function** node before the **Azure Databricks** node:

```javascript
const subscription = "YOUR_SUBSCRIPTION_ID";

return {
  workspace: {
    location: "westeurope",
    sku: { name: "premium" },
    properties: {
      managedResourceGroupId: `/subscriptions/${subscription}/resourceGroups/databricks-sales-managed`,
    },
  },
};
```

| Field | Value |
|-------|-------|
| Operation | `createOrUpdateWorkspace` |
| Resource Group Name | `data-team` |
| Workspace Name | `sales` |
| Workspace Data | **Expression** → **Function** → `success` → `workspace` |

The group `data-team` must exist. The group `databricks-sales-managed` must not exist.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the Databricks workspaces
```

Type your token and your subscription ID, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the name, the region, the state and the address of each workspace, and the **Log** node shows them.

### Common Patterns

- **Weekly list:** Schedule Trigger → HTTP Request (get a token) → Azure Databricks → Function → Email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Subscription ID is required` | **subscriptionId** is empty | Fill it in |
| `resource group name, and workspace name are required` | One of these fields is empty | Fill in all of them |
| `Azure Databricks API error (400)` | A value of **Workspace Data** is wrong | Check the region and `managedResourceGroupId` |
| `Azure Databricks API error (401)` | The token is wrong or too old | Get a new token |
| `Azure Databricks API error (403)` | Your account does not have this right | Ask for the **Contributor** role on the group |
| `Azure Databricks API error (404)` | The workspace or the group does not exist | Check the names with `listWorkspaces` |
| `Azure Databricks API error (409)` | Azure is still working on this workspace, or the managed group exists already | Wait, or choose another name for the managed group |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Start a job inside a workspace
- [Function](/docs/function) - Prepare the body of a workspace
- [Azure Active Directory](/docs/azure-active-directory) - Manage the log exports of Azure

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
