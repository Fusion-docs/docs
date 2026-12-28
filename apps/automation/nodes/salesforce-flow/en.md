---
node_id: "salesforce-flow"
title: "Salesforce - Flow"
description: "Invoke Salesforce Flows and list active Flows."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - salesforce
  - crm
  - flow
  - automation
related_nodes:
  - hub-spot
  - odoo
  - gmail
---

<!-- SECTION: header -->
# Salesforce - Flow

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Run a flow of Salesforce from a workflow.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A flow is an automation built in Salesforce with **Flow Builder**. The node can run an autolaunched flow, which is a flow without screens.

### Use Cases

- Start an approval or an update already built in Salesforce.
- Give the data of a workflow to a flow.
- Reuse in Fusion Automation a rule kept in Salesforce.

### How It Works

1. The node connects to your Salesforce org.
2. It runs the chosen operation.
3. The answer leaves on `success`; a refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `authType` | `select` | Yes | `accessToken` | `accessToken` or `usernamePassword` |
| `loginUrl` | `string` | No | `https://login.salesforce.com` | Use `https://test.salesforce.com` for a sandbox |
| `version` | `string` | No | `60.0` | Version of the Salesforce API |
| `instanceUrl` | `string` | With `accessToken` | — | Address of your org, for example `https://yourcompany.my.salesforce.com` |
| `accessToken` | `string` | With `accessToken` | — | Access token of the org |
| `refreshToken` | `string` | No | — | Not used yet: when the access token expires, enter a new one |
| `username` | `string` | With `usernamePassword` | — | Salesforce user name |
| `password` | `string` | With `usernamePassword` | — | Password of the user |
| `securityToken` | `string` | With `usernamePassword` | — | Security token of the user; the node adds it after the password |

### Getting an access token

The [Salesforce CLI](https://developer.salesforce.com/docs/platform/api-rest/guide/quickstart-oauth.html) gives the two values to enter:

```bash
sf org login web --alias my-org
sf org display --target-org my-org
sf org auth show-access-token --target-org my-org
```

Sign in from the page that opens. The second command gives the **Instance Url**, and the third one the access token, which recent versions of the CLI hide in the second.

> **Prefer the access token.** Salesforce turns off the login by user name and password in new orgs, and retires it in the Summer '27 release. See the [Salesforce documentation](https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login.html).

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

`operation` is required. Default: `invoke`.

| Operation | What it does | Required fields |
|-----------|--------------|-----------------|
| `invoke` | Run a flow | `flowApiName` |
| `getAll` | List the active flows. See the remark below | — |

### Running a flow

For `invoke`.

| Parameter | Type | Description |
|-----------|------|-------------|
| `flowApiName` | `string` | API name of the flow, for example `Create_Order` |
| `inputsJson` | `string` | Input variables, as JSON text. Empty: the incoming data is used |

> **`getAll` fails for now.** In our test, Salesforce answered `INVALID_TYPE`: the node asks for the `Flow` object through the standard API, and Salesforce gives this object only through its [Tooling API](https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-flow.html). To see the active flows, open **Flows** in Salesforce Setup, or use the **Salesforce - Search** node, operation `soql`:

```sql
SELECT ApiName, Label, ProcessType FROM FlowDefinitionView WHERE IsActive = true
```

### Preparing the flow

1. In Salesforce Setup, open **Flows** and create an **autolaunched** flow.
2. For each value to receive, create a variable marked **Available for input**. For each value to give back, mark it **Available for output**.
3. Save the flow and **activate** it.

The names in `inputsJson` must be the names of the variables, with the same capital letters.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `any` | The answer of Salesforce for the chosen operation |
| `error` | `Error` | Salesforce refused the call, or a field is missing |

### Output Structure

`invoke` gives the result of the flow and the variables marked **Available for output**.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Run a flow

```json
{
  "operation": "invoke",
  "flowApiName": "Create_Order",
  "inputsJson": "{\"OrderId\": \"{{input.orderId}}\"}"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Run a Salesforce flow
```

The workflow is **Manual Trigger -> Salesforce - Flow -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node. Before the first run, prepare a small flow in a test org, as described in **Preparing the flow**.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `INVALID_TYPE` with `getAll`

This is a limit of the node, not of your account. See the remark in the configuration.

#### The flow is not found

Use its API name, not its label, and check that it is active.

#### The flow cannot be run

Only an autolaunched flow can be run this way. A flow with screens needs a person.

#### A variable is empty in the flow

The variable must be marked **Available for input**, and its name must be the same in `inputsJson`.

#### `Invalid URL`

Check `instanceUrl`: it starts with `https://` and has no space, even at the end. A value copied from a terminal often ends with a space.

#### `INVALID_SESSION_ID`

The access token has expired, or it belongs to another org than `instanceUrl`. Get a new token with the Salesforce CLI.

#### The login by user name and password is refused

Check the security token first. In a recent org, this login is turned off by default: use `accessToken`.

#### `INSUFFICIENT_ACCESS` or a missing field

The Salesforce user behind the token does not have the right on this object or this field. Ask the administrator of the org.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [hub-spot](/docs/hub-spot)
- [odoo](/docs/odoo)
- [gmail](/docs/gmail)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
