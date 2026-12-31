---
node_id: "apify-trigger"
title: "Apify Trigger"
description: "Start a workflow when a run of an Apify Actor or saved task ends, by checking the Apify API at a regular interval."
category: "triggers"
subcategory: "Apify"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - apify
  - scraping
  - actor
  - trigger
  - polling
related_nodes:
  - apify
  - log
---

<!-- SECTION: overview -->
# Apify Trigger

> **Category:** Triggers &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Trigger Node

Start a workflow **each time a run of an [Apify](https://apify.com) Actor or saved task ends**, with the full run. This covers **Watch Actor Runs** and **Watch Task Runs** in Make. You only give an API token: no webhook and no public address are needed.

### Use Cases

- **Use the results:** Read the items of each successful scraper run and save them in a sheet or a database.
- **Alerts:** Tell the team when a scheduled run fails or times out.
- **Chain scrapers:** Start a second Actor with the results of the first one.

### How it works

1. **Workflow starts:** The node reads the newest runs of the Actor or task. Runs that have already ended never start the workflow. A wrong token, Actor or task fails the start.
2. **Every interval:** The node reads the newest runs again.
3. **The workflow runs** once per run that has ended since, oldest first, with the run read again in full. A run that was still going when the workflow started counts too.
4. **Workflow stops:** The checks stop.

A run ends with one of these statuses: `SUCCEEDED`, `FAILED`, `TIMED-OUT` or `ABORTED`. At each check the node reads the newest runs, 100 at a time, and reads more while it finds runs it has not sent yet, up to 1000 runs.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes | Your Apify API token. |

To get the token: in [Apify Console](https://console.apify.com), open **Settings** > **API & Integrations** and copy the **Personal API token**. Save it as a Fusion secret.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Event | `event` | `string` | No | `actorRunFinished` | `actorRunFinished`: a run of an Actor ends. `taskRunFinished`: a run of a saved task ends |
| Actor | `actorId` | `string` | With `actorRunFinished` | — | The Actor ID, or its name as in the Store, such as `apify/web-scraper` |
| Task | `taskId` | `string` | With `taskRunFinished` | — | The task ID, or `username/task-name` |
| Status | `status` | `string` | No | `any` | Only runs that end with this status: `SUCCEEDED`, `FAILED`, `TIMED-OUT` or `ABORTED`. `any`: all of them |
| Limit | `limit` | `number` | No | `10` | Most runs sent to the workflow per check, from 1 to 100. The others are sent at the next check |
| Check Every (minutes) | `intervalMinutes` | `number` | No | `5` | How often to look for ended runs, from 1 to 1440 minutes |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

This node has no input: it starts the workflow.

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | One ended run, with `eventType` (see below). |
| `error` | `object` | Checks started failing, as `{ name, message, status }`. It is sent once per outage, not at every check; the next successful check ends the outage. |

### Output Example

```json
{
  "eventType": "ACTOR.RUN.SUCCEEDED",
  "id": "e5P5qjkcqLRKirCD9",
  "actId": "a6Sqhlnt4touIHTub",
  "status": "SUCCEEDED",
  "statusMessage": null,
  "startedAt": "2026-12-30T23:19:57.200Z",
  "finishedAt": "2026-12-30T23:20:06.918Z",
  "buildNumber": "0.0.40",
  "defaultDatasetId": "fa9qsOfx4jVMj0E1u",
  "defaultKeyValueStoreId": "iRBc5q2M4FDVY9i2m",
  "usageTotalUsd": 0.0005
}
```

| Field | Description |
|-------|-------------|
| `eventType` | `ACTOR.RUN.SUCCEEDED`, `ACTOR.RUN.FAILED`, `ACTOR.RUN.TIMED_OUT` or `ACTOR.RUN.ABORTED`, as Apify names its webhook events |
| `id` | ID of the run, for the **Apify** node (`getRun`) |
| `status` | How the run ended |
| `defaultDatasetId` | The results, for the **Apify** node (`getDatasetItems`) |
| `usageTotalUsd` | What the run cost |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Run a workflow when an Apify Actor run ends
```

| Node | Settings |
|------|----------|
| **Apify Trigger** | **API Token**: your token, **Event** `actorRunFinished`, **Actor**: your Actor, **Check Every (minutes)**: `1` |
| **Log** | — |

Start the workflow, then run the Actor in Apify Console. Within two minutes of the end of the run, the **Log** node shows it.

To get the results, add an **Apify** node with **Operation** `getDatasetItems` and **Dataset ID** = `defaultDatasetId` of the trigger.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API token in Fusion's **Secrets** vault. Do not put it in exported workflows.

- The node only calls the Apify API, with the token in a header.
- No public address is opened: the node only sends requests to Apify.
- The token is replaced by `[REDACTED]` if Apify sends it back in an error.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Apify API Error: 401 user-or-token-not-found …` when the workflow starts
- **Cause:** The token is wrong or was deleted.
- **Solution:** In Apify Console, open **Settings** > **API & Integrations** and copy the token again.

#### `Apify API Error: 404 record-not-found …` when the workflow starts
- **Cause:** No Actor or task has this ID or name in your account.
- **Solution:** Copy the ID from Apify Console, or the name as in the Store, such as `apify/web-scraper`.

#### The workflow does not start for a run
- **Cause:** The run ended before the workflow started or while it was stopped, it ended with another status than **Status**, or it belongs to another Actor or task. A workflow in **Draft** stops by itself after one hour: for runs that last longer, publish it to **Production**.
- **Solution:** Run it again while the workflow runs, and check **Status** and **Actor** or **Task**.

#### `Apify Trigger: could not check for ended runs: …`
- **Cause:** Apify could not be reached, or refused the request.
- **Solution:** Read the message. The node tries again at the next check, and runs that end meanwhile are not lost.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Apify](/docs/apify) - Run Actors and tasks, and read their results
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial release |

<!-- /SECTION: changelog -->
