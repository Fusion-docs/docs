---
node_id: "grafana"
title: "Grafana"
description: "Manage Grafana dashboards, teams, team members, organization users and annotations, list data sources, folders and firing alerts through the Grafana HTTP API."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - grafana
  - monitoring
  - observability
  - dashboards
  - alerting
  - annotations
related_nodes:
  - pagerduty
  - slack
  - http-request
---

<!-- SECTION: overview -->
# Grafana

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with a **Grafana** instance (self-hosted or Grafana Cloud) from a workflow, through the **Grafana HTTP API**. Choose a **category**, then an operation:

| Category | Operations |
|----------|------------|
| `Dashboard` | `Get All`, `Get by UID`, `Create`, `Delete` |
| `Team` | `Get All`, `Get by ID`, `Create`, `Update`, `Delete` |
| `Team Member` | `Get Members`, `Add Member`, `Remove Member` |
| `User` | `Get All`, `Update Role`, `Delete` |
| `Datasource` | `Get All` |
| `Annotation` | `Get All`, `Create` |
| `Alerting` | `Get Alerts` |
| `General` | `Get Organization`, `Get Folders` |

The node can also be used as a tool by an AI agent.

### Use Cases

- **Deployment markers:** Create an annotation on a dashboard each time a CI/CD pipeline deploys, so graphs show when the release happened.
- **Alert routing:** Read the firing alerts and send them to Slack, Teams, email or a ticketing tool.
- **Onboarding:** Create a team for a new project and add its members.
- **Access reviews:** List the organization users and their roles, and change a role or remove a user.
- **Inventory:** List dashboards, folders and data sources for a report or a backup.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `baseUrl` | `string` | Yes | Grafana URL, e.g. `https://grafana.example.com` or `https://<stack>.grafana.net`. The node adds `/api`, so do not include it. A trailing `/` is removed. |
| `apiKey` | `string` | Yes | **Service account token** (starts with `glsa_`), or a legacy API key. Sent as `Authorization: Bearer <token>`. |

Create a token in Grafana: **Administration → Users and access → Service accounts → Add service account**, choose a role, then **Add service account token**. The token is shown only once.

The role of the service account decides which operations work:

| Role | Allows |
|------|--------|
| `Viewer` | Read operations: dashboards, folders, annotations, alerts, organization. |
| `Editor` | Viewer + create and delete dashboards, create annotations. |
| `Admin` | Everything, including teams, team members, organization users and the data source list. |

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `category` | `enum` | Yes | `Dashboard`, `Team`, `Team Member`, `User`, `Datasource`, `Annotation`, `Alerting` or `General`. Default: `Dashboard`. |
| `dashboardOperation`, `teamOperation`, `teamMemberOperation`, `userOperation`, `datasourceOperation`, `annotationOperation`, `alertingOperation`, `generalOperation` | `enum` | Yes (the one of the chosen category) | The operation, shown as **Operation** in the editor. |

Each operation has its own **Parameters** object, shown under the operation.

#### Dashboard

| Operation | Parameters | Request |
|-----------|------------|---------|
| `Get All` | `query` (title filter), `tag`, `limit` (default `100`) | `GET /api/search?type=dash-db&query=&tag=&limit=` |
| `Get by UID` | `uid` (required) | `GET /api/dashboards/uid/{uid}` |
| `Create` | `title` (required), `tags` (comma-separated, e.g. `prod,monitoring`), `folderUid`, `message` (version history note, default `Created via Fusion Platform`) | `POST /api/dashboards/db` |
| `Delete` | `uid` (required) | `DELETE /api/dashboards/uid/{uid}` |

> `Create` makes an **empty** dashboard (no panels) with the given title and tags, in the **General** folder or in `folderUid`. A dashboard with the same title in the same folder makes the call fail: the node never overwrites.

#### Team

| Operation | Parameters | Request |
|-----------|------------|---------|
| `Get All` | `query` (name filter), `limit` (default `100`) | `GET /api/teams/search?perpage=&page=1&query=` |
| `Get by ID` | `teamId` (required) | `GET /api/teams/{teamId}` |
| `Create` | `name` (required), `email` | `POST /api/teams` |
| `Update` | `teamId`, `name` (both required), `email` | `PUT /api/teams/{teamId}` |
| `Delete` | `teamId` (required) | `DELETE /api/teams/{teamId}` |

#### Team Member

| Operation | Parameters | Request |
|-----------|------------|---------|
| `Get Members` | `teamId` (required) | `GET /api/teams/{teamId}/members` |
| `Add Member` | `teamId`, `userId` (both required) | `POST /api/teams/{teamId}/members` with `{ "userId": <number> }` |
| `Remove Member` | `teamId`, `userId` (both required) | `DELETE /api/teams/{teamId}/members/{userId}` |

#### User (organization users)

| Operation | Parameters | Request |
|-----------|------------|---------|
| `Get All` | — | `GET /api/org/users` |
| `Update Role` | `userId`, `role` (`Admin`, `Editor` or `Viewer`) (both required) | `PATCH /api/org/users/{userId}` |
| `Delete` | `userId` (required) | `DELETE /api/org/users/{userId}` |

> `Delete` removes the user from the **current organization** only; the Grafana account itself is kept.

#### Datasource

| Operation | Parameters | Request |
|-----------|------------|---------|
| `Get All` | — | `GET /api/datasources` |

#### Annotation

| Operation | Parameters | Request |
|-----------|------------|---------|
| `Get All` | `from`, `to` (**epoch milliseconds**, e.g. `1797984000000`), `limit` (default `100`), `dashboardUid` | `GET /api/annotations?from=&to=&limit=&dashboardUID=` |
| `Create` | `text` (required), `tags` (comma-separated), `dashboardUid`, `panelId`, `time` (epoch ms, default: now) | `POST /api/annotations` |

> Set `from` and `to` as epoch milliseconds for `Get All`, e.g. `1797984000000` (2026-12-23 00:00 UTC).

> An annotation without `dashboardUid` is an **organization annotation**: it is shown on dashboards that have an annotation query filtering on its tags.

#### Alerting

| Operation | Parameters | Request |
|-----------|------------|---------|
| `Get Alerts` | — | `GET /api/alertmanager/grafana/api/v2/alerts` (Grafana-managed alerts, firing and pending) |

#### General

| Operation | Parameters | Request |
|-----------|------------|---------|
| `Get Organization` | — | `GET /api/org` |
| `Get Folders` | — | `GET /api/folders` |

### Finding IDs

- **Dashboard UID:** in the dashboard URL, `https://grafana.example.com/d/<uid>/<slug>`, or in the `uid` field of `Dashboard → Get All`.
- **Folder UID:** the `uid` field of `General → Get Folders`.
- **Team ID:** the `id` field of `Team → Get All`, or the number in **Administration → Teams → <team>** URL.
- **User ID:** the `userId` field of `User → Get All`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use upstream values (e.g. a version number for an annotation) in the parameters through expressions. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` / `array` | The Grafana API response as JSON (see examples). |
| `error` | `Error` | A missing required field (e.g. `` `createAnnotationParams.text` is required ``), or `Grafana API error (<status>): <response>` when Grafana returns an HTTP error. |

### Output Examples

The examples show the shape of the responses; IDs, UIDs and dates change on each run.

#### `Dashboard → Get All`

```json
[
  {
    "id": 12,
    "uid": "cIBgcSjkk",
    "title": "Production Overview",
    "uri": "db/production-overview",
    "url": "/d/cIBgcSjkk/production-overview",
    "slug": "",
    "type": "dash-db",
    "tags": [
      "prod",
      "monitoring"
    ],
    "isStarred": false,
    "folderUid": "nErXDvCkzz",
    "folderTitle": "Production",
    "sortMeta": 0
  }
]
```

#### `Dashboard → Create`

```json
{
  "id": 13,
  "uid": "aBcD123xYz",
  "url": "/d/aBcD123xYz/release-2026-12",
  "status": "success",
  "version": 1,
  "slug": "release-2026-12"
}
```

#### `Dashboard → Delete`

```json
{
  "title": "Release 2026-12",
  "message": "Dashboard Release 2026-12 deleted",
  "uid": "aBcD123xYz"
}
```

#### `Team → Get All`

```json
{
  "totalCount": 1,
  "teams": [
    {
      "id": 4,
      "orgId": 1,
      "name": "Platform",
      "email": "platform@example.com",
      "avatarUrl": "/avatar/3f49c15916554246daa714b9bd0ee398",
      "memberCount": 3,
      "permission": 0
    }
  ],
  "page": 1,
  "perPage": 100
}
```

#### `Team → Create`

```json
{
  "message": "Team created",
  "teamId": 5,
  "uid": "ee1b2c3d4e5f6"
}
```

#### `Team Member → Get Members`

```json
[
  {
    "orgId": 1,
    "teamId": 4,
    "userId": 7,
    "email": "sara@example.com",
    "login": "sara",
    "avatarUrl": "/avatar/1b3c1a33c4c5b6a2d3e4f5a6b7c8d9e0",
    "labels": [],
    "permission": 0
  }
]
```

#### `Team Member → Add Member`

```json
{
  "message": "Member added to Team"
}
```

#### `User → Get All`

```json
[
  {
    "orgId": 1,
    "userId": 7,
    "email": "sara@example.com",
    "name": "Sara",
    "avatarUrl": "/avatar/1b3c1a33c4c5b6a2d3e4f5a6b7c8d9e0",
    "login": "sara",
    "role": "Editor",
    "lastSeenAt": "2026-12-22T15:04:05Z",
    "lastSeenAtAge": "18h"
  }
]
```

#### `User → Update Role`

```json
{
  "message": "Organization user updated"
}
```

#### `Annotation → Create`

```json
{
  "message": "Annotation added",
  "id": 1
}
```

#### `Annotation → Get All`

```json
[
  {
    "id": 1,
    "dashboardUID": "cIBgcSjkk",
    "panelId": 2,
    "userId": 1,
    "login": "admin",
    "time": 1798020000000,
    "timeEnd": 1798020000000,
    "text": "Deployed v2.4.0",
    "tags": [
      "deployment",
      "prod"
    ],
    "data": {}
  }
]
```

#### `Alerting → Get Alerts`

```json
[
  {
    "labels": {
      "alertname": "High CPU",
      "grafana_folder": "Production",
      "instance": "web-01"
    },
    "annotations": {
      "summary": "CPU above 90% for 5 minutes"
    },
    "startsAt": "2026-12-23T09:41:00Z",
    "endsAt": "2026-12-23T10:46:00Z",
    "generatorURL": "https://grafana.example.com/alerting/grafana/cdv9x2/view",
    "fingerprint": "1f2e3d4c5b6a7980",
    "status": {
      "state": "active",
      "silencedBy": [],
      "inhibitedBy": []
    },
    "receivers": [
      {
        "name": "ops-email"
      }
    ],
    "updatedAt": "2026-12-23T10:42:30Z"
  }
]
```

#### `General → Get Folders`

```json
[
  {
    "id": 3,
    "uid": "nErXDvCkzz",
    "title": "Production"
  }
]
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Use Grafana in a workflow
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Grafana Node:** Runs the selected operation.
3. **Log Node:** Displays the response.

### Example Configurations

#### Mark a deployment on a dashboard

```json
{
  "baseUrl": "https://grafana.example.com",
  "apiKey": "{{ secrets.GRAFANA_TOKEN }}",
  "category": "Annotation",
  "annotationOperation": "Create",
  "createAnnotationParams": {
    "text": "Deployed {{ input.version }}",
    "tags": "deployment,prod",
    "dashboardUid": "cIBgcSjkk"
  }
}
```

#### List the firing alerts

```json
{
  "baseUrl": "https://grafana.example.com",
  "apiKey": "{{ secrets.GRAFANA_TOKEN }}",
  "category": "Alerting",
  "alertingOperation": "Get Alerts"
}
```

#### Search dashboards by tag

```json
{
  "baseUrl": "https://grafana.example.com",
  "apiKey": "{{ secrets.GRAFANA_TOKEN }}",
  "category": "Dashboard",
  "dashboardOperation": "Get All",
  "getDashboardsParams": {
    "tag": "prod",
    "limit": 50
  }
}
```

#### Add a user to a team

```json
{
  "baseUrl": "https://grafana.example.com",
  "apiKey": "{{ secrets.GRAFANA_TOKEN }}",
  "category": "Team Member",
  "teamMemberOperation": "Add Member",
  "addTeamMemberParams": {
    "teamId": "4",
    "userId": "7"
  }
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the service account token in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Give the service account the lowest role the workflow needs: `Viewer` to read, `Editor` for dashboards and annotations, `Admin` only for teams and users.
- `Dashboard → Delete`, `Team → Delete`, `Team Member → Remove Member` and `User → Delete` cannot be undone from the node: check the IDs before running them.
- Use `https` for `baseUrl` so the token is not sent in clear text.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Grafana API error (401): {"message":"Invalid API key"}` / `Unauthorized`
- **Cause:** Wrong, expired or deleted token.
- **Solution:** Create a new service account token and paste it without the `Bearer` prefix.

#### `Grafana API error (403): {"message":"Permission denied"}` / `Access denied`
- **Cause:** The service account role is too low for the operation (e.g. `Viewer` creating a team).
- **Solution:** Raise the role of the service account (see the role table), or use another token.

#### `Grafana API error (404): ...`
- **Cause:** Wrong UID or ID, or `baseUrl` already contains `/api`.
- **Solution:** Check the IDs (see **Finding IDs**) and set `baseUrl` without `/api`.

#### `Grafana API error (412): {"message":"A dashboard with the same name in the folder already exists","status":"name-exists"}`
- **Cause:** `Dashboard → Create` with a title already used in that folder.
- **Solution:** Use another title or another `folderUid`.

#### `Grafana API error (409): {"message":"Team name taken"}`
- **Cause:** `Team → Create` or `Update` with a name already used.
- **Solution:** Use a unique team name.

#### `Grafana API error (400): ...` on `Annotation → Get All`
- **Cause:** `from` or `to` is not an epoch timestamp in milliseconds.
- **Solution:** Set both as numbers in milliseconds, e.g. `1797984000000`.

#### `` `<operation>Params.<field>` is required ``
- **Cause:** A required field of the operation is empty.
- **Solution:** Fill in the field named in the message.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: dashboards, teams, team members, organization users, data source list, annotations, alerts, organization and folders |

<!-- /SECTION: changelog -->
