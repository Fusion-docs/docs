---
node_id: "azure-stack"
title: "Azure Stack"
description: "List, read, create, update and delete Azure Stack registrations."
category: "DevOps & Cloud Management"
subcategory: "Cloud & Hosting"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - azure
  - azure-stack
  - cloud
  - registration
  - devops
related_nodes:
  - blob-storage
  - azure-sql-database-admin
  - http-request
---

<!-- SECTION: header -->
# Azure Stack

> **Category:** DevOps & Cloud Management | **Subcategory:** Cloud & Hosting | **Type:** Action Node

Manage Azure Stack registrations, which link an Azure Stack system to an Azure subscription.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node calls the Azure management API to work with the registrations of a resource group.

### Use Cases

- List the registered Azure Stack systems
- Check the details of a registration
- Automate the registration of a new system

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessToken` | `string` | Yes | — | Azure OAuth access token |
| `operation` | `enum` | Yes | `listRegistrations` | Action to run. See *Operations* |
| `subscriptionId` | `string` | No | — | Azure subscription ID |
| `resourceGroup` | `string` | No | — | Resource group that holds the registration |
| `registrationName` | `string` | Conditional | — | Name of the registration |
| `registrationData` | `object` | Conditional | — | Body of the registration, as in the Azure REST API |
| `apiVersion` | `string` | No | `2017-06-01` | API version |

Registrations belong to a subscription and a resource group, so fill in `subscriptionId` and `resourceGroup`.

### Operations

| Operation | What it does | Also needs |
|-----------|--------------|------------|
| `listRegistrations` | List the registrations | — |
| `getRegistration` | Read one registration | `registrationName` |
| `createOrUpdateRegistration` | Create or update a registration | `registrationName`, `registrationData` |
| `deleteRegistration` | Delete a registration | `registrationName` |

### Access Token

With the Azure CLI, sign in and run:

```bash
az account get-access-token --resource https://management.azure.com/
```

The token expires after a short time. Store it as a secret and never commit it in a workflow file.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | Response of the Azure API |
| `error` | `Error` | The request failed |

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### List Registrations

```json
{
  "accessToken": "{{secrets.azureToken}}",
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "operation": "listRegistrations",
  "resourceGroup": "my-resource-group"
}
```

### Create a Registration

```json
{
  "accessToken": "{{secrets.azureToken}}",
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "operation": "createOrUpdateRegistration",
  "resourceGroup": "my-resource-group",
  "registrationName": "my-registration",
  "registrationData": {
    "location": "global",
    "properties": {
      "registrationToken": "{{secrets.registrationToken}}"
    }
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
title: List Azure Stack resources
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### Error `401`

The access token is missing, wrong or expired. Get a new one.

#### Error `403`

The account behind the token does not have permission on the resource group.

#### Error `404`

Check the subscription ID, the resource group and the registration name.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Azure SQL Database Admin](/docs/azure-sql-database-admin) - Manage Azure SQL databases
- [HTTP Request](/docs/http-request) - Call other Azure APIs
- [Azure Stack registrations](https://learn.microsoft.com/azure/templates/microsoft.azurestack/registrations) - Official reference

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation |

<!-- /SECTION: changelog -->
