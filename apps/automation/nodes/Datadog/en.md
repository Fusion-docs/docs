---
node_id: "datadog"
title: "Datadog"
description: "Send logs, metrics, events and service checks to Datadog, search logs and events, query metrics, and manage monitors and downtimes."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - datadog
  - monitoring
  - observability
  - logs
  - metrics
  - alerting
related_nodes:
  - grafana
  - pagerduty
  - sentryio
  - splunk
---

<!-- SECTION: overview -->
# Datadog

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Datadog** from a workflow: send logs, metrics, events and service checks, search logs and events, query metrics, and manage monitors and downtimes. Pick a **Resource**, then one of the operations that resource supports; only the fields of that operation are shown.

### Use Cases

- **Observability for workflows:** Send a log or a metric at the end of a run, or an event when something important happens (a deploy, a failed payment, a config change).
- **Health checks:** Report the result of a check as a Datadog service check, so a monitor can alert on it.
- **Maintenance windows:** Schedule a downtime before a deploy and cancel it afterwards.
- **Reporting and triage:** Search error logs or recent events, or query a metric, and pass the result to an AI node or a message.
- **Monitors as code:** Create or update monitors from a workflow.

### Resources and operations

| Resource | Operations | Application key needed |
|----------|------------|------------------------|
| `log` | `send`, `search` | `search` only |
| `metric` | `submit`, `query` | `query` only |
| `event` | `create`, `getAll`, `get` | `getAll`, `get` |
| `monitor` | `getAll`, `get`, `create`, `update`, `delete` | yes |
| `downtime` | `getAll`, `get`, `create`, `cancel` | yes |
| `serviceCheck` | `submit` | no |
| `host` | `getAll` | yes |
| `credentials` | `validate` (checks the API key) | no |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Datadog **API key**, sent as `DD-API-KEY`. 32 characters, no prefix. |
| `applicationKey` | `string` | For reads and management | Datadog **Application key** (starts with `ddapp_`), sent as `DD-APPLICATION-KEY`. |
| `site` | `enum` | Yes | Your Datadog site (default `datadoghq.com`). |

Both keys are in **Organization Settings**: **API Keys** and **Application Keys**. Personal Access Tokens (`ddpat_`) are not used by this node. If the Application key is **scoped**, give it the scopes the workflow needs, e.g. `logs_read_data`, `events_read`, `metrics_read`, `monitors_read`, `monitors_write`, `monitors_downtime`, `hosts_read`.

The site is the domain you log in to, without `app.`: `app.datadoghq.com` → `datadoghq.com`, `app.datadoghq.eu` → `datadoghq.eu`. Choices: `datadoghq.com`, `us3.datadoghq.com`, `us5.datadoghq.com`, `datadoghq.eu`, `ap1.datadoghq.com`, `ap2.datadoghq.com`, `uk1.datadoghq.com`, `ddog-gov.com`, `us2.ddog-gov.com`.

### Resource and operation

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `resource` | `enum` | Yes | What to work on (default `log`). |
| `<resource>Operation` | `enum` | Yes | The operation for that resource, e.g. `monitorOperation`. Each resource only lists its own operations. |
| `id` | `string` | get, update, delete, cancel | ID of the monitor or downtime. For events, the event **UID** (the `uid` field of Event → create and getAll). |

### Time ranges

`from`, `to`, `timestamp`, `start` and `end` accept a relative time (`now`, `now-15m`, `now-1h`, `now-2d`, `now+1h`), an ISO date-time (`2026-12-28T10:00:00Z`) or a Unix time in seconds or milliseconds. Defaults: `from` = `now-15m` (`now-1h` for metric query), `to` = `now`.

### Lists

`log search` and every `getAll` have `returnAll` (read every page) and `limit` (default `50`). Log and event searches also have `sort` (`newest` or `oldest`).

### Fields by operation

| Resource → operation | Fields |
|----------------------|--------|
| log → send | `message` (required), `status` (`info` default, `debug`, `notice`, `warning`, `error`, `critical`, `alert`, `emergency`), `service`, `source`, `hostname`, `tags`, `attributesJson` |
| log → search | `searchQuery` (Datadog search syntax, empty = all), `from`, `to`, `indexes`, `sort` |
| metric → submit | `metricName` (required), `value` (required), `metricType` (`gauge` default, `count`, `rate`, `unspecified`), `timestamp`, `interval` (count and rate), `unit`, `tags`, `hostname` |
| metric → query | `metricQuery` (required, e.g. `avg:system.cpu.user{env:prod} by {host}`), `from`, `to` |
| event → create | `title` (required), `textBody` (message), `category` (`alert` or `change`), `tags`, `hostname`, `aggregationKey`, `eventAttributesJson` |
| event → create, alert | `eventStatus` (`error`, `warn`, `ok`), `eventPriority` (1 to 5) |
| event → create, change | `changedResource` (required), `changedResourceType` (`configuration` or `feature_flag`), `authorName` |
| event → getAll | `searchQuery`, `from`, `to`, `sort` |
| monitor → getAll | `nameFilter`, `scopeTags`, `monitorTags` |
| monitor → create / update | `monitorName`, `monitorType` (create only, default `metric alert`), `monitorQuery`, `message`, `tags`, `monitorPriority`, `optionsJson`. Name and query are required to create; update only sends the fields you fill. |
| downtime → getAll | `currentOnly` |
| downtime → create | `scope` (required, e.g. `env:prod` or `*`), `monitorId` **or** `downtimeMonitorTags` (default `*`, all monitors), `start` (default now), `end` (empty = until canceled), `message`, `timezone`, `muteFirstRecovery` |
| serviceCheck → submit | `checkName` (required), `hostname` (required), `checkStatus` (`ok`, `warning`, `critical`, `unknown`), `message`, `tags`, `timestamp` |
| host → getAll | `hostFilter` |

`tags` is a comma-separated list, e.g. `env:prod,team:ops`. `attributesJson`, `eventAttributesJson` and `optionsJson` take a JSON object.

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
| `success` | `object` | `{ success, resource, operation, data }`, plus `count` for lists (and `total` for hosts). |
| `error` | `Error` | Missing field, bad JSON or time, or the Datadog error (e.g. `Datadog API error (403): Forbidden`). |

Send operations return what was sent (`{ sent: true, log }`, `{ submitted: true, series }`, `{ submitted: true, check }`). Other operations return the Datadog record or list. Events in `create` and `getAll` get a `uid` field at the top, to use with Event → get.

#### Log → search (shortened)

```json
{
  "success": true,
  "resource": "log",
  "operation": "search",
  "count": 1,
  "data": [
    {
      "id": "AwAAAZ...",
      "type": "log",
      "attributes": {
        "service": "billing",
        "status": "error",
        "message": "Payment failed for order 42",
        "timestamp": "2026-12-28T16:40:12.000Z",
        "tags": [
          "env:prod"
        ]
      }
    }
  ]
}
```

#### Event → create (alert)

```json
{
  "success": true,
  "resource": "event",
  "operation": "create",
  "data": {
    "uid": "AaK9l8upAABpihZc7pvp2wAA",
    "type": "event",
    "id": "_",
    "attributes": {
      "attributes": {
        "evt": {
          "id": "8962628795775224283",
          "uid": "AaK9l8upAABpihZc7pvp2wAA"
        }
      }
    }
  }
}
```

#### Downtime → create (shortened)

```json
{
  "success": true,
  "resource": "downtime",
  "operation": "create",
  "data": {
    "type": "downtime",
    "id": "f5439ba7-2e5d-41d9-8ff2-39fa8a8275e6",
    "attributes": {
      "scope": "env:prod",
      "status": "active",
      "message": "Deploy in progress",
      "monitor_identifier": {
        "monitor_id": 133683696
      },
      "schedule": {
        "start": "2026-12-28T17:00:00+00:00",
        "end": "2026-12-28T18:00:00+00:00"
      }
    }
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
title: Check your Datadog keys
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Datadog Node:** Checks that the API key is valid for the chosen site.
3. **Log Node:** Displays the result.

### Example Configurations

#### Send a log

```json
{
  "apiKey": "{{ secrets.DD_API_KEY }}",
  "applicationKey": "{{ secrets.DD_APP_KEY }}",
  "site": "datadoghq.eu",
  "resource": "log",
  "logOperation": "send",
  "message": "Order {{ input.orderId }} paid",
  "status": "info",
  "service": "billing",
  "source": "fusion",
  "tags": "env:prod",
  "attributesJson": "{\"orderId\": \"{{ input.orderId }}\"}"
}
```

#### Submit a metric

```json
{
  "apiKey": "{{ secrets.DD_API_KEY }}",
  "applicationKey": "{{ secrets.DD_APP_KEY }}",
  "site": "datadoghq.eu",
  "resource": "metric",
  "metricOperation": "submit",
  "metricName": "fusion.orders.paid",
  "value": 1,
  "metricType": "count",
  "interval": 60,
  "tags": "env:prod"
}
```

#### Post an alert event

```json
{
  "apiKey": "{{ secrets.DD_API_KEY }}",
  "applicationKey": "{{ secrets.DD_APP_KEY }}",
  "site": "datadoghq.eu",
  "resource": "event",
  "eventOperation": "create",
  "title": "Payment provider errors",
  "textBody": "{{ input.errorCount }} failed payments in 10 minutes",
  "category": "alert",
  "eventStatus": "error",
  "eventPriority": 2,
  "tags": "service:payments"
}
```

#### Search error logs of the last hour

```json
{
  "apiKey": "{{ secrets.DD_API_KEY }}",
  "applicationKey": "{{ secrets.DD_APP_KEY }}",
  "site": "datadoghq.eu",
  "resource": "log",
  "logOperation": "search",
  "searchQuery": "service:billing status:error",
  "from": "now-1h",
  "limit": 20
}
```

#### Mute a monitor for a deploy

```json
{
  "apiKey": "{{ secrets.DD_API_KEY }}",
  "applicationKey": "{{ secrets.DD_APP_KEY }}",
  "site": "datadoghq.eu",
  "resource": "downtime",
  "downtimeOperation": "create",
  "scope": "env:prod",
  "monitorId": "133683696",
  "end": "now+1h",
  "message": "Deploy in progress"
}
```

#### Create a CPU monitor

```json
{
  "apiKey": "{{ secrets.DD_API_KEY }}",
  "applicationKey": "{{ secrets.DD_APP_KEY }}",
  "site": "datadoghq.eu",
  "resource": "monitor",
  "monitorOperation": "create",
  "monitorName": "High CPU on prod",
  "monitorType": "metric alert",
  "monitorQuery": "avg(last_5m):avg:system.cpu.user{env:prod} by {host} > 90",
  "message": "CPU above 90% @ops-team",
  "tags": "team:ops",
  "optionsJson": "{\"thresholds\": {\"critical\": 90, \"warning\": 80}}"
}
```

#### Check the keys

```json
{
  "apiKey": "{{ secrets.DD_API_KEY }}",
  "site": "datadoghq.eu",
  "resource": "credentials",
  "credentialsOperation": "validate"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store both keys in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- The API key can send data to your organization; the Application key can read data and change monitors and downtimes with the rights of the user who created it. Prefer a **scoped** Application key with only the scopes the workflow needs, and leave it empty for send-only workflows.
- Revoke a key in Organization Settings as soon as it leaks (pasted in a chat, a log or a screenshot).
- Logs, metrics, events and service checks cannot be deleted once sent: do not put secrets or personal data in messages, tags or attributes.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Datadog API error (403): Forbidden` or `API key is missing or invalid`
- **Cause:** Wrong API key, a key from another organization, or the wrong `site`. An Application key or a Personal Access Token in the API key field gives the same error.
- **Solution:** Copy the key from **Organization Settings → API Keys** and check the site (the domain you log in to).

#### `Datadog API error (401): Unauthorized`
- **Cause:** The Application key is wrong or missing.
- **Solution:** Use a key from **Organization Settings → Application Keys** (it starts with `ddapp_`).

#### `applicationKey is required for ...`
- **Cause:** Searches, queries, monitors, downtimes and hosts need the Application key.
- **Solution:** Fill `applicationKey`.

#### `403 ... Forbidden` with a scoped Application key
- **Cause:** The key does not have the scope for this operation (e.g. `monitors_write`).
- **Solution:** Add the scope to the key, or create a key with the right scopes.

#### `No valid indexes specified`
- **Cause:** The organization has no log or event index yet (new trial, nothing sent).
- **Solution:** Send a first log or event, open **Logs** / **Events** in Datadog once, and try again a few minutes later.

#### Event → get returns `404 No event matches that event_id`
- **Cause:** The `id` is not the event UID, or the event was just created.
- **Solution:** Use the `uid` field from Event → create or getAll, and wait a few seconds after creating it.

#### `Invalid from: ...`
- **Cause:** The time is not in a supported format.
- **Solution:** Use `now-15m`, an ISO date-time or a Unix time.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
