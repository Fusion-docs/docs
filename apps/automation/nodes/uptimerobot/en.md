---
node_id: "uptimerobot"
title: "UptimeRobot"
description: "List, create, pause, restart and delete UptimeRobot monitors, and read your alert contacts and account limits."
category: "DevOps & Cloud Management"
subcategory: "Monitoring"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - uptimerobot
  - monitoring
  - uptime
  - website
  - alerts
related_nodes:
  - schedule-trigger
  - split-out
  - if-else
---

<!-- SECTION: header -->
# UptimeRobot

> **Category:** DevOps & Cloud Management | **Subcategory:** Monitoring | **Type:** Action Node

Check whether your websites are up, and manage your UptimeRobot monitors. You need a free UptimeRobot account and its API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[UptimeRobot](https://uptimerobot.com) checks your websites at regular intervals and records whether they are up or down. Each website you follow is called a **monitor**.

The **UptimeRobot** node reads and manages those monitors from a workflow.

### Use Cases

- Send a message when one of your websites is down
- Add a monitor when a new website goes live
- Pause a monitor during maintenance, then restart it

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Get an API Key

1. Create a free account at [uptimerobot.com](https://uptimerobot.com).
2. Open **Integrations & API → API**.
3. Create a key and paste it into `apiKey`.

| Key | What it can do |
|-----|----------------|
| Main API key | Everything, including creating and deleting monitors |
| Read-only key | Only `listMonitors`, `getMonitor`, `listAlertContacts` and `getAccountDetails` |

The free plan allows 10 requests per minute.

> ⚠️ The main key gives full control of your monitors. Remove it before you export or share the workflow.

### Operations

| `operation` | What it does | Also needs |
|-------------|--------------|------------|
| `listMonitors` (default) | Lists your monitors | — |
| `getMonitor` | Gets one monitor | `monitorId` |
| `createMonitor` | Adds a monitor | `monitorName`, `url`, `monitorType` |
| `pauseMonitor` | Stops the checks of a monitor | `monitorId` |
| `startMonitor` | Restarts the checks of a paused monitor | `monitorId` |
| `deleteMonitor` | Deletes a monitor | `monitorId` |
| `listAlertContacts` | Lists who gets the alerts | — |
| `getAccountDetails` | Gets your account limits and monitor counts | — |

> ⚠️ `deleteMonitor` cannot be undone. To stop the checks for a while, use `pauseMonitor`.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | ✅ Yes | `listMonitors` | What to do. See the table above |
| `apiKey` | `string` | ✅ Yes | — | UptimeRobot API key |
| `monitorId` | `string` | See above | — | ID of the monitor. Run `listMonitors` to find it |
| `monitorName` | `string` | See above | — | Name of the new monitor |
| `url` | `string` | See above | — | Address to check, e.g. `https://example.com` |
| `monitorType` | `select` | ❌ No | `1` | `1` website, `2` keyword on a page, `3` ping, `4` port |
| `keywordType` | `select` | ❌ No | `2` | When to alert, for `monitorType` `2`. See the note below |
| `keywordValue` | `string` | For type `2` | — | Word to look for on the page |
| `port` | `number` | For type `4` | — | Port to check, from 1 to 65535 |
| `limit` | `number` | ❌ No | `25` | Number of monitors to list, from 1 to 50 |
| `offset` | `number` | ❌ No | `0` | Number of monitors to skip in the list |

> ⚠️ **Check `keywordType` after creating a keyword monitor.** The node says `1` alerts when the word is absent and `2` when it is present. The [UptimeRobot documentation](https://uptimerobot.com/api/legacy/) says the opposite. Open the new monitor in UptimeRobot to see which one was applied.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer from UptimeRobot |
| `error` | `Error` | The key is not valid, a field is missing, or the monitor to change does not exist |

### Output Structure

| Operation | Main fields |
|-----------|-------------|
| `listMonitors`, `getMonitor` | `monitors` (a list, even for one monitor), `pagination.total` |
| `createMonitor`, `pauseMonitor`, `startMonitor`, `deleteMonitor` | `monitor.id` |
| `listAlertContacts` | `alert_contacts`, `total` |
| `getAccountDetails` | `account` |

Each monitor in `monitors` contains:

| Field | Description |
|-------|-------------|
| `id` | Monitor ID, to use in `monitorId` |
| `friendly_name` | Name |
| `url` | Address checked |
| `type` | Same values as `monitorType` |
| `status` | See the table below |
| `interval` | Seconds between two checks |
| `create_datetime` | Creation date, as a Unix timestamp in seconds |

| `status` | Meaning |
|----------|---------|
| `0` | Paused |
| `1` | Not checked yet |
| `2` | Up |
| `8` | Seems down |
| `9` | Down |

> ⚠️ `getAccountDetails` returns your email and first name, and `listAlertContacts` returns your contacts' addresses. Do not send these results to a public place.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List Your Monitors

```json
{
  "operation": "listMonitors",
  "limit": 25,
  "offset": 0
}
```

**Output** (some empty fields are left out):

```json
{
  "stat": "ok",
  "pagination": {
    "offset": 0,
    "limit": 25,
    "total": 1
  },
  "monitors": [
    {
      "id": 805149794,
      "friendly_name": "cloud.fusion-ai.com",
      "url": "https://cloud.fusion-ai.com",
      "type": 1,
      "interval": 300,
      "timeout": 30,
      "status": 2,
      "create_datetime": 1798113090,
      "logs": []
    }
  ]
}
```

### Example: Create a Monitor

```json
{
  "operation": "createMonitor",
  "monitorName": "fusion-docs-test",
  "url": "https://example.com",
  "monitorType": "1"
}
```

**Output:**

```json
{
  "stat": "ok",
  "monitor": {
    "id": 805150693
  }
}
```

Keep `monitor.id`: you need it to pause, restart or delete the monitor. These three operations return the same output.

### Example: Monitor Not Found

`getMonitor` ends in `success` with an empty list when the ID does not exist:

```json
{
  "stat": "ok",
  "pagination": {
    "offset": 0,
    "limit": 50,
    "total": 0
  },
  "monitors": []
}
```

`deleteMonitor` ends in `error` instead. See [Troubleshooting](#troubleshooting).

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your UptimeRobot monitors
```

1. Add at least one monitor in UptimeRobot.
2. Open the **UptimeRobot** node, paste your key into `apiKey`, and save.
3. Start the workflow and fire the **Manual Trigger**.
4. The **Log** shows your monitors. A `status` of `2` means the website is up.

### Common Patterns

- **Alert when a website is down:** Schedule Trigger → UptimeRobot (`listMonitors`) → Split Out (`monitors`) → If-Else (is `status` 9?) → send a message
- **Pause during maintenance:** UptimeRobot (`pauseMonitor`) → your maintenance steps → UptimeRobot (`startMonitor`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Api key: This setting is required.`

**Cause:** `apiKey` is empty. The workflow does not start.

**Solution:** Add a key. See [Get an API Key](#get-an-api-key).

#### `UptimeRobot error: api_key is invalid.`

**Cause:** The key is wrong or was deleted.

**Solution:** Copy the key again from **Integrations & API → API**, without spaces.

#### `monitorId is required for getMonitor`

**Cause:** `monitorId` is empty.

**Solution:** Run `listMonitors` and copy the `id` of the monitor.

#### `UptimeRobot API error 404 Not Found`

**Cause:** The monitor to delete does not exist, or was already deleted.

**Solution:** Run `listMonitors` to see the monitors that exist.

#### The monitor list is empty

**Cause:** The account has no monitors, `offset` is higher than the number of monitors, or `monitorId` does not exist.

**Solution:** Set `offset` to `0`, and check the ID.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Schedule Trigger](/docs/schedule-trigger) - Check your monitors at regular times
- [Split Out](/docs/split-out) - Handle the monitors one by one
- [If-Else](/docs/if-else) - Choose what to do when a website is down

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial release |

<!-- /SECTION: changelog -->
