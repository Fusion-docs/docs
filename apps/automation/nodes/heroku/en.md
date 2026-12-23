---
node_id: "heroku"
title: "Heroku"
description: "List your Heroku apps, get the details of an app, and restart all the dynos of an app through the Heroku Platform API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - heroku
  - devops
  - deployment
  - dynos
  - paas
related_nodes:
  - digital-ocean-app
  - docker
  - slack
---

<!-- SECTION: overview -->
# Heroku

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Manage **Heroku** apps from a workflow, through the **Heroku Platform API v3**. The node offers **3 operations**:

| Operation | Description |
|-----------|-------------|
| `list_apps` | List the apps the token can access. |
| `get_app_info` | Get the details of one app (URL, region, stack, last release, maintenance mode...). |
| `restart_dynos` | Restart all the dynos of an app. |

### Use Cases

- **Self-healing:** Restart an app's dynos when a monitoring check or an alert reports that it is down.
- **Scheduled restarts:** Restart an app every night with a schedule trigger.
- **Inventory:** List your apps with their region, stack and URL for a report.
- **Status pages:** Read an app's last release time and maintenance mode and post it to a chat.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Heroku API key or authorization token, sent as `Authorization: Bearer <key>`. |

Get a token in one of these ways:

- **Dashboard:** **Account settings → Applications → Authorizations → Create authorization** (recommended: you can give it a description and an expiry, and revoke it alone).
- **Dashboard:** **Account settings → Account → API Key → Reveal** (the account-wide key).
- **CLI:** `heroku authorizations:create` or `heroku auth:token`.

The token acts as your account: it can only see and restart the apps you have access to.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `operation` | `enum` | Yes | `list_apps`, `get_app_info` or `restart_dynos`. Default: `list_apps`. |
| `appName` | `string` | For `get_app_info`, `restart_dynos` | App **name** (e.g. `fusion-demo-api`) or app **ID** (UUID). |

### Operations

| Operation | Request | Notes |
|-----------|---------|-------|
| `list_apps` | `GET https://api.heroku.com/apps` | Returns up to **200** apps (first page). |
| `get_app_info` | `GET https://api.heroku.com/apps/{appName}` | |
| `restart_dynos` | `DELETE https://api.heroku.com/apps/{appName}/dynos` | Heroku's **Restart all dynos**. Heroku answers `202 Accepted` and restarts every dyno of the app (web, worker...). |

> `restart_dynos` restarts **all** the dynos of the app at once, like `heroku ps:restart`. The app can be unavailable for a few seconds while the dynos come back.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use an upstream value in `appName` through an expression, e.g. `{{ input.app }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` / `array` | The Heroku response (`list_apps`, `get_app_info`) or the restart result (`restart_dynos`). |
| `error` | `Error` | `App Name required.` when `appName` is empty for `get_app_info` or `restart_dynos`. |

### Output Examples

IDs, names and dates change on each run.

#### `get_app_info`

```json
{
  "acm": false,
  "archived_at": null,
  "buildpack_provided_description": "Node.js",
  "build_stack": {
    "id": "5c1f2a3b-4d5e-6f70-8192-a3b4c5d6e7f8",
    "name": "heroku-24"
  },
  "created_at": "2026-10-02T09:15:42Z",
  "generation": {
    "id": "9a8b7c6d-5e4f-3a2b-1c0d-ef1234567890",
    "name": "cedar"
  },
  "git_url": "https://git.heroku.com/fusion-demo-api.git",
  "id": "01234567-89ab-cdef-0123-456789abcdef",
  "internal_routing": null,
  "maintenance": false,
  "name": "fusion-demo-api",
  "owner": {
    "email": "dev@example.com",
    "id": "76543210-ba98-fedc-3210-fedcba987654"
  },
  "organization": null,
  "team": null,
  "region": {
    "id": "59accabd-516d-4f0e-83e6-6e3757701145",
    "name": "eu"
  },
  "released_at": "2026-12-20T14:03:11Z",
  "repo_size": null,
  "slug_size": 48213504,
  "space": null,
  "stack": {
    "id": "5c1f2a3b-4d5e-6f70-8192-a3b4c5d6e7f8",
    "name": "heroku-24"
  },
  "updated_at": "2026-12-20T14:03:11Z",
  "web_url": "https://fusion-demo-api-1a2b3c4d5e6f.herokuapp.com/"
}
```

#### `list_apps`

An array of apps, each with the same fields as `get_app_info`:

```json
[
  {
    "id": "01234567-89ab-cdef-0123-456789abcdef",
    "name": "fusion-demo-api",
    "region": {
      "id": "59accabd-516d-4f0e-83e6-6e3757701145",
      "name": "eu"
    },
    "stack": {
      "id": "5c1f2a3b-4d5e-6f70-8192-a3b4c5d6e7f8",
      "name": "heroku-24"
    },
    "web_url": "https://fusion-demo-api-1a2b3c4d5e6f.herokuapp.com/",
    "maintenance": false,
    "released_at": "2026-12-20T14:03:11Z",
    "updated_at": "2026-12-20T14:03:11Z"
  }
]
```

#### `restart_dynos`

```json
{
  "success": true,
  "status": 202
}
```

| Field | Description |
|-------|-------------|
| `success` | `true` when Heroku accepted the restart. |
| `status` | HTTP status from Heroku: `202` when accepted, `401` for a bad token, `403` for missing access, `404` for an unknown app. |

> Check `success` after the node (e.g. with an **If-Else** node) to alert someone if the restart was refused.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Use Heroku in a workflow
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Heroku Node:** Runs the selected operation.
3. **Log Node:** Displays the response.

### Example Configurations

#### List my apps

```json
{
  "apiKey": "{{ secrets.HEROKU_API_KEY }}",
  "operation": "list_apps"
}
```

#### Get the details of an app

```json
{
  "apiKey": "{{ secrets.HEROKU_API_KEY }}",
  "operation": "get_app_info",
  "appName": "fusion-demo-api"
}
```

#### Restart the dynos of an app

```json
{
  "apiKey": "{{ secrets.HEROKU_API_KEY }}",
  "operation": "restart_dynos",
  "appName": "fusion-demo-api"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Prefer an **authorization** token with a description over the account API key: you can revoke it without changing your other tools.
- The token has the same rights as your account. Use a dedicated Heroku account with access only to the apps the workflow manages when possible.
- `restart_dynos` interrupts running requests: avoid triggering it in a loop.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `App Name required.`
- **Cause:** `appName` is empty for `get_app_info` or `restart_dynos`.
- **Solution:** Set the app name (as shown in the Heroku dashboard) or its ID.

#### `restart_dynos` returns `{ "success": false, "status": 401 }`
- **Cause:** The token is wrong, revoked or expired.
- **Solution:** Create a new authorization and update the secret.

#### `restart_dynos` returns `{ "success": false, "status": 404 }` or `403`
- **Cause:** The app name is wrong, or the token's account has no access to the app.
- **Solution:** Check the name with `list_apps`, and the collaborators of the app in the Heroku dashboard.

#### `restart_dynos` returns `{ "success": false, "status": 429 }`
- **Cause:** Heroku API rate limit reached.
- **Solution:** Wait a few minutes and retry.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: list apps, app info, restart all dynos |

<!-- /SECTION: changelog -->
