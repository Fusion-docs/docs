---
node_id: "azure-blockchain"
title: "Azure Blockchain"
description: "List, read, create, update and delete Azure Blockchain Service members (service retired by Microsoft on 10 September 2021)."
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - azure
  - blockchain
  - quorum
  - arm
related_nodes:
  - azure-active-directory
  - azure-document-intelligence
  - blockchain-info
---

<!-- SECTION: overview -->
# Azure Blockchain

> **Category:** Azure Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage **members** of **Azure Blockchain Service** (Quorum consortium networks) through the Azure Resource Manager API: list, read, create or update, and delete them.

> **Warning:** Microsoft **retired Azure Blockchain Service on 10 September 2021**. The `Microsoft.Blockchain` resources no longer exist, so this node cannot work with current Azure subscriptions. Microsoft recommends ConsenSys **Quorum Blockchain Service** as a replacement.

### Use Cases (historical)

- **Inventory:** List blockchain members of a resource group.
- **Provisioning:** Create members with the same settings.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `accessToken` | `string` | Yes | Azure Resource Manager access token (OAuth 2.0 bearer token for `https://management.azure.com/`). |

Get a token with the Azure CLI: `az account get-access-token --resource https://management.azure.com/ --query accessToken -o tsv`, or with a service principal (client credentials flow, scope `https://management.azure.com/.default`). Tokens expire after about **1 hour**: generate a new one before each run (e.g. with an HTTP Request node).

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `listBlockchainMembers` (default), `getBlockchainMember`, `createOrUpdateBlockchainMember` or `deleteBlockchainMember`. |
| `subscriptionId` | `string` | all | Yes | Azure subscription ID. |
| `resourceGroupName` | `string` | all | Yes | Resource group of the members. |
| `blockchainMemberName` | `string` | get, createOrUpdate, delete | Yes | Name of the member. |
| `memberData` | `object` | createOrUpdate | Yes | Body of the member, as in the Azure REST API (`location`, `sku`, `properties`). |
| `apiVersion` | `string` | all | No | API version. Default `2018-06-01-preview`. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.userId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The Azure answer: `value` (list) or one member (`id`, `name`, `location`, `sku`, `properties`); `{ "success": true }` for delete. |
| `error` | `Error` | `Azure Blockchain API error (<status>): <status text>`. |

Format of `listBlockchainMembers` (when the service existed):

```json
{
  "value": [
    {
      "id": "/subscriptions/<sub-id>/resourceGroups/chain-rg/providers/Microsoft.Blockchain/blockchainMembers/member1",
      "name": "member1",
      "type": "Microsoft.Blockchain/blockchainMembers",
      "location": "westeurope",
      "sku": {
        "name": "S0",
        "tier": "Standard"
      },
      "properties": {
        "protocol": "Quorum",
        "provisioningState": "Succeeded",
        "consortium": "fusion-consortium"
      }
    }
  ]
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List blockchain members
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Azure Blockchain Node:** Lists the members.
3. **Log Node:** Displays them.

### Example Configuration

#### List members of a resource group

```json
{
  "accessToken": "{{ secrets.AZURE_ARM_TOKEN }}",
  "operation": "listBlockchainMembers",
  "subscriptionId": "00000000-0000-0000-0000-000000000000",
  "resourceGroupName": "chain-rg"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Azure Blockchain API error (400)` / `(404)`, e.g. provider not registered or not found
- **Cause:** Azure Blockchain Service was retired on 10 September 2021; the `Microsoft.Blockchain` provider no longer exists.
- **Solution:** Use another blockchain service (e.g. Quorum Blockchain Service) through an HTTP Request node.

#### `Azure Blockchain API error (401)`
- **Cause:** Missing or expired token.
- **Solution:** Get a new token for `https://management.azure.com/`.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
