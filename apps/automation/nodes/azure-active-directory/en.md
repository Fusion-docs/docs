---
node_id: "azure-active-directory"
title: "Azure Active Directory"
description: "List, read, create, update and delete the diagnostic settings of Microsoft Entra ID (Azure AD), which send its sign-in and audit logs to Log Analytics, Storage or Event Hubs."
category: "integrations"
subcategory: "azure"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - azure
  - entra-id
  - active-directory
  - diagnostic-settings
  - logs
related_nodes:
  - azure-document-intelligence
  - azure-blockchain
  - http-request
---

<!-- SECTION: overview -->
# Azure Active Directory

> **Category:** Azure Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage the **diagnostic settings** of **Microsoft Entra ID** (formerly Azure Active Directory). A diagnostic setting decides where Entra ID sends its logs (**sign-in logs, audit logs**, provisioning logs…): a Log Analytics workspace, a Storage account or an Event Hub.

> This node manages **log export settings only**. It does not manage users, groups or apps (use Microsoft Graph for that).

### Use Cases

- **Compliance:** Check that sign-in and audit logs are always exported.
- **Automation:** Create the same log export on several tenants.
- **Audit:** List the current settings and report changes.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `accessToken` | `string` | Yes | Azure Resource Manager access token (OAuth 2.0 bearer token for `https://management.azure.com/`). |

Get a token with the Azure CLI: `az account get-access-token --resource https://management.azure.com/ --query accessToken -o tsv`, or with a service principal (client credentials flow, scope `https://management.azure.com/.default`). Tokens expire after about **1 hour**: generate a new one before each run (e.g. with an HTTP Request node). The account needs the **Security Administrator** or **Global Administrator** role in Entra ID to change diagnostic settings.

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `listDiagnosticSettings` (default), `getDiagnosticSetting`, `createOrUpdateDiagnosticSetting` or `deleteDiagnosticSetting`. |
| `settingName` | `string` | get, createOrUpdate, delete | Yes | Name of the diagnostic setting. |
| `settingData` | `object` | createOrUpdate | Yes | Body of the setting, as in the Azure REST API (see example). |
| `apiVersion` | `string` | all | No | API version. Default `2017-04-01`. |
| `subscriptionId` | `string` | — | No | Not used by this node (Entra ID settings are at tenant level). |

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
| `success` | `object` | The Azure answer (see below). |
| `error` | `Error` | `Azure AD API error (<status>): <status text>`. |

#### listDiagnosticSettings

```json
{
  "value": [
    {
      "id": "/providers/microsoft.aadiam/diagnosticSettings/send-to-log-analytics",
      "name": "send-to-log-analytics",
      "properties": {
        "workspaceId": "/subscriptions/<sub-id>/resourceGroups/monitoring/providers/Microsoft.OperationalInsights/workspaces/fusion-logs",
        "logs": [
          {
            "category": "AuditLogs",
            "enabled": true
          },
          {
            "category": "SignInLogs",
            "enabled": true
          }
        ]
      }
    }
  ]
}
```

#### getDiagnosticSetting / createOrUpdateDiagnosticSetting

One setting, in the same format as an item of `value`.

#### deleteDiagnosticSetting

```json
{
  "success": true
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List Entra ID diagnostic settings
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Azure Active Directory Node:** Lists the diagnostic settings.
3. **Log Node:** Displays them.

### Example Configurations

#### List the settings

```json
{
  "accessToken": "{{ secrets.AZURE_ARM_TOKEN }}",
  "operation": "listDiagnosticSettings"
}
```

#### Export sign-in and audit logs to Log Analytics

```json
{
  "accessToken": "{{ secrets.AZURE_ARM_TOKEN }}",
  "operation": "createOrUpdateDiagnosticSetting",
  "settingName": "send-to-log-analytics",
  "settingData": {
    "properties": {
      "workspaceId": "/subscriptions/<sub-id>/resourceGroups/monitoring/providers/Microsoft.OperationalInsights/workspaces/fusion-logs",
      "logs": [
        {
          "category": "AuditLogs",
          "enabled": true
        },
        {
          "category": "SignInLogs",
          "enabled": true
        }
      ]
    }
  }
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault, and prefer a service principal with only the needed role.

- Turning off a diagnostic setting stops the export of security logs: protect this workflow and log who runs it.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Azure AD API error (401)`
- **Cause:** The token is missing, expired (about 1 hour) or for the wrong resource.
- **Solution:** Get a new token for `https://management.azure.com/`.

#### `Azure AD API error (403)`
- **Cause:** The account lacks the needed Entra ID role.
- **Solution:** Use an account with Security Administrator or Global Administrator.

#### `Azure AD API error (400)`
- **Cause:** `settingData` is not valid (wrong category name or destination ID).
- **Solution:** Check the body against the Azure REST API reference for `microsoft.aadiam/diagnosticSettings`.

#### Delete reports an error but the setting is gone
- **Cause:** Azure answers the delete with an empty body, which the node fails to read.
- **Solution:** Check with `listDiagnosticSettings`; the setting is deleted.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
