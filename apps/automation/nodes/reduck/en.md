---
node_id: "reduck"
title: "Reduck"
description: "Run Reduck browser scripts on sites with no API, in a cloud browser or in your own signed-in browser, and get their result as JSON."
category: "web-search"
subcategory: "web-scraping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - reduck
  - browser
  - scraping
  - automation
  - web
related_nodes:
  - manual-trigger
  - log
  - firecrawl
  - apify
---

<!-- SECTION: header -->
# Reduck

> **Category:** Web Search & Information | **Subcategory:** General | **Type:** Action Node

Get data from websites that have no API, and act on them, with [Reduck](https://reduck.ai) scripts. A script does one job on one site, such as reading the Google AI Overview of a search, and returns its result as JSON. It runs in a Reduck cloud browser, or in your own browser where you are signed in. The node needs the API key of your Reduck account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Reduck keeps a catalogue of ready scripts for many sites, and you can write your own. Each script has an address made of three parts, `handle/host/slug`: the owner, the site and the name of the script. For example, `reduck/google.com/get_ai_overview` is the official script that reads the AI Overview of a Google search.

The node runs a script with your arguments, waits for the end of the run and returns what the script found on the `success` output.

### Key Features

- **Ready scripts:** Search the catalogue, and read the inputs and outputs of each script
- **Cloud browser:** Runs on Reduck's servers, with a choice of datacenter and of country
- **Your own browser:** Runs in your browser through the Reduck extension, for sites where you must be signed in
- **Waits for the result:** The node waits for the run to end, up to 60 minutes, or returns at once
- **Retries:** A failed script that only reads is run again, up to 5 times
- **Run history:** Read a run, or list your runs by status, site or batch

### Use Cases

- Read the Google AI Overview of a search, with its sources, to track how a brand shows in AI answers
- Search a marketplace that has no API, and get the ads as JSON
- Read data from a site where you are signed in, such as your own account pages, from your browser
- Check every day that a script still works, from the status of its runs

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Create a Reduck account at [reduck.ai](https://reduck.ai), then create an API key at [reduck.ai/api-keys](https://reduck.ai/api-keys). The key starts with `reduck_` and is shown only once: copy it at once.
2. Save the key as a Fusion secret.
3. Drag a **Manual Trigger**, a **Reduck** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
4. In **Reduck**, choose the secret in **API Key** with **Expression**. Keep **Operation** on `runScript`.
5. In **Script**, type `reduck/google.com/get_ai_overview`. In **Arguments**, type `{"query": "what is a webhook"}`.
6. Save, start the workflow, then click the **Manual Trigger**. After about a minute, the **Log** node shows `result.text`, the AI Overview, and `result.sources`.

### Cloud Browser or Your Own Browser

| Browser | Where the script runs | Use it for |
|---------|-----------------------|------------|
| `cloud` | A Reduck cloud browser | Public pages. Nothing to install |
| `device` | Your own Chrome (or Brave), through the Reduck extension | Sites where you must be signed in. Your browser must be open |

A script that needs a signed-in browser cannot run on `cloud`: the node says so before it runs. Such scripts have `current_version.logged_in` set to `true` in `getScript`.

To use your own browser, install the [Reduck extension](https://chromewebstore.google.com/detail/reduck/koccidjchcojlmgkdhibpgjbnhcoopio) from the Chrome Web Store, sign in to it with your Reduck account, and keep the browser open. `listDevices` shows your paired browsers and whether Reduck can reach them now (`reachable`). With one paired browser, leave **Device ID** empty. With more than one, copy the `id` of one into **Device ID**.

### Find a Script and Its Arguments

1. Run `listScripts` with a few words in **Search**, such as `ai overview`. Each result has `author.handle`, `host` and `slug`: put them together as `handle/host/slug`.
2. Run `getScript` with this address. `current_version.input_schema` lists the arguments: their names, their types, and in `required` the ones you must give.
3. Put the arguments in **Arguments** as a JSON object, such as `{"query": "best crm", "limit": 5}`.

You can also copy the address from the page of the script on [reduck.ai](https://reduck.ai): **Script** accepts the page URL too. For one of your own scripts, `host/slug` is enough: the node adds your handle.

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `runScript` | Runs a script and returns its result | Script, Arguments, Files, Browser, Device ID, Region, Country, Wait for Finish, Max Wait in Minutes, Retries, Simplify |
| `getRun` | Returns one run, with its result | Run ID, Simplify |
| `listRuns` | Lists your runs, newest first | Status, Batch ID, Site, Page, Page Size |
| `listScripts` | Searches the scripts you can run | Search, Owner, Site, Page, Page Size |
| `getScript` | Returns one script, with its inputs and outputs | Script |
| `listDevices` | Lists your paired browsers | — |
| `getAccount` | Your account, your handle and the use of your plan | — |
| `makeApiCall` | Calls any endpoint of the Reduck API | URL, Method, Headers, Query String, Body |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Reduck API key. Use a Fusion secret |
| Operation | `operation` | `string` | ✅ Yes | `runScript` | One of the [operations](#operations) |
| Script | `script` | `string` | With `runScript`, `getScript` | — | Address `handle/host/slug`, such as `reduck/google.com/get_ai_overview`, or the page URL of the script |
| Arguments | `args` | `object` | — | `{}` | Inputs of the script, as a JSON object |
| Files | `files` | `object` | — | — | Only for scripts with a file input: `{"input name": {"b64": "<Base64>", "mime": "application/pdf"}}` |
| Browser | `browser` | `string` | — | `cloud` | `cloud` or `device` (your own browser) |
| Device ID | `deviceId` | `string` | — | — | With `device`: the `id` of a paired browser, from `listDevices`. Empty: your only paired browser |
| Region | `region` | `string` | — | `auto` | With `cloud`: `auto`, `eu-central-1`, `us-east-1`, `us-west-2` or `ap-southeast-1`. Pick the one nearest to the site |
| Country | `country` | `string` | — | — | With `cloud`: two-letter country code, such as `FR`. The browser then connects from a home address in this country. Needs a Reduck plan with residential proxy |
| Wait for Finish | `waitForFinish` | `boolean` | — | `true` | On: wait for the result. Off: return the run at once, and read it later with `getRun` |
| Max Wait in Minutes | `maxWaitMinutes` | `number` | — | `32` | Longest wait for the result, 1 to 60 |
| Retries | `retries` | `number` | — | `3` | Runs again a failed script that only reads, 0 to 5 times |
| Simplify | `simplify` | `boolean` | — | `false` | On: return only `result`, `status`, `id`, `url`, `script` and the times |
| Run ID | `runId` | `string` | With `getRun` | — | The `id` of a run |
| Status | `status` | `string` | — | `all` | With `listRuns`: `all`, `success`, `error`, `running`, `queued` or `cancelled` |
| Batch ID | `batchId` | `string` | — | — | With `listRuns`: only the runs of this batch, the `batch_id` of a run |
| Search | `query` | `string` | — | — | With `listScripts`: words to search, up to 512 characters |
| Owner | `handle` | `string` | — | — | With `listScripts`: `reduck` for the official scripts, or your own handle, the `handle` of `getAccount` |
| Site | `host` | `string` | — | — | With `listScripts` and `listRuns`: a site such as `google.com`. Its subdomains come too |
| Page | `page` | `number` | — | `0` | Page number, from 0 |
| Page Size | `pageSize` | `number` | — | `20` | Results per page, 1 to 100 |
| URL | `url` | `string` | With `makeApiCall` | — | Path such as `/api/me`. The key is added for you |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, JSON. Not sent with `GET` |

The form only shows the fields of the selected operation. A script that writes on a site, such as one that sends a message, is never run again after a failure, and neither is a run refused for a wrong argument.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use its data in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The run and its result, or the answer of Reduck |
| `error` | `Error` | A missing or wrong field, a failed run, a script that does not exist, or a refused key |

### Output Structure

**`runScript`** and **`getRun`** (shortened)

```json
{
  "id": "3eaf7126-b496-4584-a022-1ad111bb46dc",
  "name": "google.com/get_ai_overview",
  "browser": { "type": "cloud", "region": "us-east-1", "country": "" },
  "cloud_kind": "standard",
  "args": { "query": "what is a webhook" },
  "status": "success",
  "result": {
    "shown": true,
    "text": "A **webhook** is an automated, event-driven way for one app to push real-time data to another app over HTTP …",
    "sources": [
      {
        "position": 1,
        "title": "What is a webhook?",
        "site": "Red Hat",
        "url": "https://www.redhat.com/en/topics/automation/what-is-a-webhook",
        "snippet": "Webhook: Lightweight, event-driven communication …"
      }
    ]
  },
  "source": "rest",
  "started_at": "2026-12-31T17:04:49.676Z",
  "finished_at": "2026-12-31T17:05:36.865Z",
  "error_type": null,
  "external_message": null,
  "batch_id": "6bd6605b-1557-4c88-b51f-40788ea4dc76",
  "batch_index": 1,
  "batch_total": 1,
  "script": {
    "id": "85fa0f48-832c-4f00-90fb-3cfeaf03086c",
    "version_number": "10",
    "name": "Get Google AI Overview",
    "handle": "reduck",
    "slug": "get_ai_overview",
    "host": "google.com"
  },
  "url": "https://reduck.ai/runs/3eaf7126-b496-4584-a022-1ad111bb46dc"
}
```

| Field | Description |
|-------|-------------|
| `result` | What the script found. Its fields depend on the script: see `current_version.output_schema` in `getScript` |
| `status` | `success`. A failed or cancelled run goes to the `error` output |
| `url` | The page of the run on Reduck, with its steps and screenshots |
| `finished_at` | `null` while the run goes on: with **Wait for Finish** off, the first answer has `status` `queued` or `running` |
| `batch_id` | The batch of the run, for `listRuns` |

**With Simplify**

```json
{
  "result": { "shown": true, "text": "A **webhook** is …", "sources": [] },
  "status": "success",
  "id": "3eaf7126-b496-4584-a022-1ad111bb46dc",
  "url": "https://reduck.ai/runs/3eaf7126-b496-4584-a022-1ad111bb46dc",
  "script": "reduck/google.com/get_ai_overview",
  "started_at": "2026-12-31T17:04:49.676Z",
  "finished_at": "2026-12-31T17:05:36.865Z"
}
```

**`listRuns`** returns `{ "data": [ … ], "has_next_page": false }`, each item a run as Reduck stores it: there `result` holds `{ "result": … }` for a run that worked and `{ "error": "…" }` for one that failed.

**`listScripts`** (one script shown, shortened)

```json
{
  "data": [
    {
      "id": "85fa0f48-832c-4f00-90fb-3cfeaf03086c",
      "name": "Get Google AI Overview",
      "slug": "get_ai_overview",
      "host": "google.com",
      "description": "Run a Google search and return the AI Overview Google shows for it …",
      "visibility": "public",
      "author": { "kind": "project", "handle": "reduck", "name": "Reduck AI", "approval": "official" },
      "execution_count": 3526,
      "success_rate": 0.987,
      "avg_time_ms": 13980,
      "current_version": { "version_number": "10", "logged_in": false, "side_effects": "none" }
    }
  ],
  "has_next_page": true,
  "total_count": 157
}
```

**`getScript`** returns one script with the same fields, and in `current_version` also `input_schema` (the arguments) and `output_schema` (the fields of `result`).

**`listDevices`**

```json
{
  "devices": [
    {
      "id": "6eafa4a6-75c7-484e-b6a0-ead0e045ef5e",
      "name": "Brave on Windows",
      "kind": "browser",
      "browser": "Brave",
      "os": "Windows",
      "reachable": false,
      "last_seen_at": "2026-12-31T17:19:25.018Z",
      "extension_version": "0.7.2"
    }
  ]
}
```

**`getAccount`** (shortened)

```json
{
  "name": "Your Name",
  "email": "you@example.com",
  "handle": "@you",
  "projects": [],
  "usage": {
    "runs": { "used": 28, "limit": 1000 },
    "browser_minutes": { "used": 2.86, "limit": 60 },
    "period_end": "2027-01-31T16:59:53.001Z"
  },
  "concurrent_cloud_browsers_limit": 5
}
```

`usage` shows how much of your plan you have used until `period_end`: runs, and minutes of cloud browser.

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "x-ratelimit-limit": "400", "x-ratelimit-remaining": "379" },
  "body": { "handle": "@you" }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Google AI Overview from Europe

| Field | Value |
|-------|-------|
| Operation | `runScript` |
| Script | `reduck/google.com/get_ai_overview` |
| Arguments | `{"query": "best project management tool"}` |
| Region | `eu-central-1` |
| Simplify | On |

### Example: Search Term from the Step Before

| Field | Value |
|-------|-------|
| Operation | `runScript` |
| Script | `reduck/willhaben.at/search-products` |
| Arguments | `{"query": <the term from the step before, with Expression>, "limit": 10}` |

`result.items` holds the ads, with `name`, `price`, `url` and `location`.

### Example: Start Now, Read Later

1. A first **Reduck** node runs the script with **Wait for Finish** off. It returns at once, with the `id` of the run.
2. After a **Delay**, a second **Reduck** node reads it with `getRun` and **Run ID** set to that `id`, with **Expression**.

### Example: Failed Runs of One Site

| Field | Value |
|-------|-------|
| Operation | `listRuns` |
| Status | `error` |
| Site | `google.com` |
| Page Size | `10` |

### Example: Use of Your Plan

| Field | Value |
|-------|-------|
| Operation | `getAccount` |

`usage.runs.used` and `usage.runs.limit` give the runs used and allowed until `usage.period_end`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read the Google AI Overview of a search
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Reduck** | **API Key**: your secret, **Operation** `runScript`, **Script** `reduck/google.com/get_ai_overview`, **Arguments** `{"query": "what is a webhook"}`, **Simplify** on |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. After about a minute, the **Log** node shows `result.text` and `result.sources`.

### Common Patterns

- **Brand watch:** Cron → Reduck (`runScript`, Google AI Overview) → If-Else on `result.text` contains your brand → Gmail
- **Marketplace alert:** Cron → Reduck (`runScript`, a search script) → Split Out on `result.items` → Filter on `price` → Slack
- **Signed-in data:** Manual Trigger → Reduck (`runScript` with **Browser** `device`) → Google Sheets

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The script needs a signed-in browser

**Cause:** The script works only where you are signed in to the site, so a cloud browser cannot run it.

**Solution:** Set **Browser** to `device`, and run it in your own browser with the Reduck extension.

#### No paired browser, or your browser is not reached

**Cause:** With **Browser** `device`, Reduck needs your browser open, with the Reduck extension signed in.

**Solution:** Install the extension, sign in to it, and keep the browser open. Check `reachable` with `listDevices`: it must be `true`. After you open the browser, wait a few minutes before you run again.

#### The run failed

**Cause:** The site changed, blocked the browser, or the arguments do not fit the script. `error_type` says which: `user_error` (your arguments), `site_error` (the site), `script_error` (the script), `device_error` (your browser) or `internal_error` (Reduck).

**Solution:** Open the run link given in the message to see its steps and screenshots. For `site_error` on a cloud browser, try another **Region**, or a **Country** if your plan has residential proxy. For `user_error`, check **Arguments** against `input_schema` of `getScript`.

#### The run did not end in time

**Cause:** The run took longer than **Max Wait in Minutes**. It goes on at Reduck.

**Solution:** Raise **Max Wait in Minutes**, or read the run later with `getRun`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Key** is empty | Choose the secret that holds your key |
| `Reduck API Error: 401 Invalid API key …` | The key is wrong or was deleted | Create a new key at [reduck.ai/api-keys](https://reduck.ai/api-keys) |
| `'script' is required.` | **Script** is empty | Type an address such as `reduck/google.com/get_ai_overview` |
| `'script' must be an address such as …` | **Script** does not have three parts | Use `handle/host/slug`, or `host/slug` for your own script |
| `'args' must be a JSON object …` | **Arguments** is not a JSON object | Use `{"name": value}` |
| `Reduck API Error: 404 Script not found` | No script has this address, or you cannot run it | Find it with `listScripts` |
| `Reduck: … needs a signed-in browser …` | The script needs a login, on a cloud browser | See [The script needs a signed-in browser](#the-script-needs-a-signed-in-browser) |
| `Reduck API Error: 400 No extension device paired: pair one first.` | **Browser** is `device`, and no paired browser can be reached now | See [No paired browser](#no-paired-browser-or-your-browser-is-not-reached) |
| `Reduck API Error: 409 device … cannot be reached right now …` | The browser of **Device ID** is closed, or its extension is not connected | See [No paired browser](#no-paired-browser-or-your-browser-is-not-reached) |
| `Reduck run failed (user_error): … args validation failed …` | An argument is missing or wrong | Check `input_schema` of `getScript` |
| `Reduck run failed (…): … Steps and screenshots: https://reduck.ai/runs/…` | The script failed | See [The run failed](#the-run-failed) |
| `Reduck: the run did not end in … minutes …` | The wait was too short | See [The run did not end in time](#the-run-did-not-end-in-time) |
| `Reduck API Error: 403 Your plan includes no residential proxy …` | **Country** is set, and your Reduck plan has no residential proxy | Empty **Country** and pick a **Region**, or change your Reduck plan |
| `Reduck API Error: 404 Run not found` | No run has this **Run ID** | Map the `id` of a run |
| `'url' must be a path under https://reduck.ai/api …` | **URL** of `makeApiCall` points to another site | Type only the path, such as `/api/me` |
| `Reduck network error: …` | The server running Fusion cannot reach Reduck | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Firecrawl](/docs/firecrawl) - Get pages as markdown, crawl and search sites
- [Apify](/docs/apify) - Run Apify Actors for scraping
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | First version: run scripts on a cloud browser or your own browser, runs, scripts, devices, account and API calls |

<!-- /SECTION: changelog -->
