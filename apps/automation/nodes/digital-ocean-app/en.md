---
node_id: "digital-ocean-app"
title: "DigitalOcean Apps"
description: "List DigitalOcean App Platform apps, start a new deployment (rebuild) and check the status of a deployment."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - digitalocean
  - app-platform
  - deployment
  - devops
related_nodes:
  - docker
  - heroku
  - vercel
---

<!-- SECTION: overview -->
# DigitalOcean Apps

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **DigitalOcean App Platform**: **list** your apps, start a **new deployment** of an app (it rebuilds from source), and read the **status of a deployment**.

### Use Cases

- **CI/CD:** Redeploy an app after a merge or a content update.
- **Monitoring:** Check that the last deployment is `ACTIVE`, and alert if it is `ERROR`.
- **Inventory:** List apps with their live URL.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `token` | `string` | Yes | DigitalOcean personal access token, sent as `Authorization: Bearer <token>`. |

Create it in the DigitalOcean control panel: **API → Tokens → Generate New Token**. Read access is enough for `list_apps` and `get_deployment`; `create_deployment` needs write access (or the `app:update` scope for custom-scoped tokens).

### Parameters

| Parameter | Type | Operation | Required | Description |
|-----------|------|-----------|----------|-------------|
| `operation` | `enum` | all | Yes | `list_apps` (default), `create_deployment` or `get_deployment`. |
| `appId` | `string` | create_deployment, get_deployment | Yes | App ID (from `list_apps`, or the app URL in the control panel). |
| `deploymentId` | `string` | get_deployment | Yes | Deployment ID (from `create_deployment`). |

`create_deployment` always forces a **full rebuild** (`force_build: true`).

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The DigitalOcean answer, as is (see below). |
| `error` | `Error` | Missing ID (`App ID required.`) or a network error. |

> DigitalOcean errors (e.g. a wrong token) also come out on **success**, as `{ "id": "unauthorized", "message": "Unable to authenticate you" }`. Check that the answer has `apps` or `deployment` before using it.

#### list_apps (shortened)

```json
{
  "apps": [
    {
      "id": "6f1d2c3b-8a9e-4b7c-9d0e-1f2a3b4c5d6e",
      "spec": {
        "name": "fusion-landing",
        "region": "ams"
      },
      "default_ingress": "https://fusion-landing-x7k2p.ondigitalocean.app",
      "live_url": "https://fusion-landing-x7k2p.ondigitalocean.app",
      "active_deployment": {
        "id": "a1b2c3d4-...",
        "phase": "ACTIVE"
      },
      "created_at": "2026-09-15T10:00:00Z",
      "updated_at": "2026-12-20T16:45:00Z",
      "region": {
        "slug": "ams",
        "label": "Amsterdam"
      }
    }
  ],
  "links": {},
  "meta": {
    "total": 1
  }
}
```

#### create_deployment

```json
{
  "deployment": {
    "id": "b5c6d7e8-1234-4abc-9def-0123456789ab",
    "cause": "manual",
    "phase": "PENDING_BUILD",
    "progress": {
      "pending_steps": 6,
      "total_steps": 6
    },
    "created_at": "2026-12-24T17:30:00Z",
    "updated_at": "2026-12-24T17:30:00Z"
  }
}
```

#### get_deployment

Same format; `phase` moves through `PENDING_BUILD` → `BUILDING` → `PENDING_DEPLOY` → `DEPLOYING` → `ACTIVE` (or `ERROR`, `CANCELED`, `SUPERSEDED`).

```json
{
  "deployment": {
    "id": "b5c6d7e8-1234-4abc-9def-0123456789ab",
    "cause": "manual",
    "phase": "ACTIVE",
    "progress": {
      "success_steps": 6,
      "total_steps": 6
    },
    "created_at": "2026-12-24T17:30:00Z",
    "updated_at": "2026-12-24T17:34:10Z"
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List App Platform apps
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **DigitalOcean Apps Node:** Lists the apps.
3. **Log Node:** Displays the result.

### Example Configurations

#### List apps

```json
{
  "token": "{{ secrets.DO_TOKEN }}",
  "operation": "list_apps"
}
```

#### Redeploy an app

```json
{
  "token": "{{ secrets.DO_TOKEN }}",
  "operation": "create_deployment",
  "appId": "6f1d2c3b-8a9e-4b7c-9d0e-1f2a3b4c5d6e"
}
```

#### Check a deployment

```json
{
  "token": "{{ secrets.DO_TOKEN }}",
  "operation": "get_deployment",
  "appId": "6f1d2c3b-8a9e-4b7c-9d0e-1f2a3b4c5d6e",
  "deploymentId": "{{ input.deployment.id }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- A full-access token can delete droplets, databases and apps: prefer a custom-scoped token with only the App Platform scopes needed.
- Each `create_deployment` rebuilds the app: avoid running it in loops.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The answer is `{ "id": "unauthorized", ... }`
- **Cause:** Wrong, expired or revoked token.
- **Solution:** Generate a new token in **API → Tokens**.

#### `{ "id": "forbidden", ... }` on `create_deployment`
- **Cause:** The token is read-only or lacks the update scope.
- **Solution:** Use a token with write access.

#### `{ "id": "not_found", ... }`
- **Cause:** Wrong `appId` or `deploymentId`.
- **Solution:** Copy the IDs from `list_apps` / `create_deployment`.

#### Only 20 apps are listed
- **Cause:** The API returns the first page only.
- **Solution:** For more apps, use an HTTP Request node with `?page=2&per_page=...`.

#### An error appears when the workflow is stopped
- **Cause:** The node's stop step is not implemented and throws `Method not implemented.`.
- **Solution:** Ignore it; it does not affect the deployments already started.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
