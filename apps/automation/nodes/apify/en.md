---
node_id: "apify"
title: "Apify"
description: "Run Apify Actors and saved tasks, read their results, and fetch web pages as markdown, text, HTML or links for AI."
category: "web-search"
subcategory: "web-scraping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - apify
  - scraping
  - crawler
  - actor
  - web
related_nodes:
  - apify-trigger
  - manual-trigger
  - log
  - http-request
---

<!-- SECTION: header -->
# Apify

> **Category:** Web Search & Information | **Subcategory:** Web Scraping | **Type:** Action Node

Scrape websites and collect data with [Apify](https://apify.com): run any Actor of the Apify Store or one of your saved tasks, wait for it to finish, and get its results. **Web Fetch** turns one page into clean markdown for AI in one step. The node needs the API token of your Apify account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

An **Actor** is a program that runs on Apify, such as a Google Maps scraper or a website crawler. Each run saves its results as items in a **dataset**. The node starts the run, waits for it, and can return the items in the same step.

### Key Features

- **Run an Actor or a task:** Any Actor of the [Apify Store](https://apify.com/store) or your own, with its input as JSON, or a task you saved in Apify Console
- **Wait for the result:** The node waits until the run ends (up to one hour) and can add the results to its output
- **Read results:** The items of a dataset as JSON, or as a CSV, Excel, HTML, XML or RSS file
- **Read saved files:** A record of a key-value store, such as `OUTPUT` or a screenshot, and the list of its keys
- **Fetch a page for AI:** One page, PDF or file as markdown, text, HTML or links
- **Follow runs:** Read, stop and list runs; find Actors in the Store and your tasks
- **Control the cost:** Set a memory size, a run timeout, and the most you pay for a run
- **Any other endpoint:** **Make an API Call** reaches every Apify endpoint, with your token already added

### Use Cases

- Collect places from Google Maps for a city and add them to a CRM
- Give an AI agent the text of a web page as markdown
- Run a saved product-price task every morning and save the results in a sheet
- Stop a run that takes too long

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API token: see [Get the API Token](#get-the-api-token).
2. Drag a **Manual Trigger**, an **Apify** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **Apify**, paste the token in **API Token**.
4. Choose **Operation** `webFetch`, type `https://example.com` in **URL**, and choose `markdown` in **Output Formats**.
5. Save, start the workflow, then click the **Manual Trigger**. After a few seconds, the **Log** node shows the page, with its `markdown` and `metadata.title`.

### Get the API Token

1. Create an account on [apify.com](https://apify.com). The free plan gives $5 of usage each month, without a card.
2. In [Apify Console](https://console.apify.com), open **Settings** > **API & Integrations**.
3. Copy the **Personal API token**, or create a new one.
4. Save it as a Fusion secret, and choose the secret in **API Token** with **Expression**.

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `runActor` | Run an Actor | Starts an Actor, waits for it, and can return its results | Actor, Input (JSON), Wait for Finish, Wait Timeout, Return Dataset Items, Limit, Build, Run Timeout, Memory, Max Items, Max Cost |
| `runTask` | Run a Task | Starts a saved task, with the same options | Task, Input (JSON), and the options of `runActor` |
| `getRun` | — | Returns a run: status, times, cost and dataset | Run ID |
| `abortRun` | — | Stops a run | Run ID, Gracefully |
| `listRuns` | — | Returns the runs of an Actor, of a task, or of the account | Actor or Task, Status, Limit, Offset, Newest First |
| `getDatasetItems` | Get Dataset Items | Returns the results of a run | Dataset ID, Data Transformation, Format, Fields, Omit Fields, Limit, Offset, Newest First |
| `getRecord` | — | Returns one record of a key-value store, such as `OUTPUT` | Key-Value Store ID, Record Key |
| `listRecordKeys` | — | Returns the keys of a key-value store | Key-Value Store ID, Limit, Start After Key |
| `webFetch` | Web Fetch | Returns one page as markdown, text, HTML or links | URL, Output Formats, Headers, Wait After Load |
| `listActors` | — | Returns your Actors, or searches the Store | Actors From, Search, Limit, Offset |
| `listTasks` | — | Returns your saved tasks | Limit, Offset |
| `makeApiCall` | Make an API Call | Calls any Apify endpoint | URL, Method, Headers, Query String, Body |

To start a workflow when a run ends, use the [Apify Trigger](/docs/apify-trigger) (**Watch Actor Runs** and **Watch Task Runs** in Make).

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Token | `apiKey` | `string` | ✅ Yes | — | Your Apify API token |
| Operation | `operation` | `string` | ✅ Yes | `runActor` | One of the [operations](#operations) |
| Actor | `actorId` | `string` | With `runActor` | — | The Actor ID, or its name as in the Store, such as `apify/web-scraper`. In `listRuns`: only the runs of this Actor |
| Task | `taskId` | `string` | With `runTask` | — | The task ID, or `username/task-name`. In `listRuns`: only the runs of this task |
| Input (JSON) | `input` | `json` | — | — | The input of the Actor as a JSON object, typed in the editor or mapped from an earlier step. For a task: only the fields that replace the saved input |
| Wait for Finish | `waitForFinish` | `boolean` | — | `true` | Wait until the run ends. Off: return as soon as the run starts |
| Wait Timeout (seconds) | `waitTimeout` | `number` | — | `300` | Longest wait, from 1 to 3600. A run still going after that is returned with its current `status` |
| Return Dataset Items | `returnItems` | `boolean` | — | `false` | Add the results of a successful run to the output, as `items` |
| Build | `build` | `string` | — | `latest` | A build tag or number of the Actor |
| Run Timeout (seconds) | `timeout` | `number` | — | Actor default | Apify stops the run after this time |
| Memory (MB) | `memory` | `string` | — | `default` | `default`: the memory set by the Actor. Or `128` to `32768` |
| Max Items | `maxItems` | `number` | — | — | For Actors paid per result: the most results you pay for |
| Max Cost (USD) | `maxTotalChargeUsd` | `number` | — | — | For Actors paid per event: the most the run may cost, such as `0.5` |
| Run ID | `runId` | `string` | With `getRun`, `abortRun` | — | The `id` of a run |
| Gracefully | `gracefully` | `boolean` | — | `false` | Give the Actor 30 seconds to save its state before it stops |
| Status | `status` | `string` | — | `any` | In `listRuns`: `READY`, `RUNNING`, `SUCCEEDED`, `FAILED`, `TIMING-OUT`, `TIMED-OUT`, `ABORTING` or `ABORTED` |
| Dataset ID | `datasetId` | `string` | With `getDatasetItems` | — | The `defaultDatasetId` of a run, or a dataset ID or name |
| Data Transformation | `transformation` | `string` | — | `clean` | `clean`: skip empty items and hidden fields (names starting with `#`). `simplified`: the format of the legacy Apify Crawler. `none`: items as they are |
| Format | `format` | `string` | — | `json` | `json`, `jsonl`, `csv`, `html`, `xlsx`, `xml` or `rss` |
| Fields | `fields` | `string` | — | — | Only these fields, separated by commas, such as `title, url` |
| Omit Fields | `omit` | `string` | — | — | Fields to leave out, separated by commas |
| Key-Value Store ID | `storeId` | `string` | With `getRecord`, `listRecordKeys` | — | The `defaultKeyValueStoreId` of a run, a store ID, or `username/store-name` for a named store |
| Record Key | `recordKey` | `string` | — | `OUTPUT` | The key of the record. Many Actors save their result in `OUTPUT` |
| Start After Key | `startAfterKey` | `string` | — | — | In `listRecordKeys`: `nextStartAfterKey` of the previous result, for the next page |
| URL | `url` | `string` | With `webFetch`, `makeApiCall` | — | `webFetch`: the http(s) address of a page, PDF or file. `makeApiCall`: a path such as `/v2/acts` |
| Output Formats | `formats` | `array` | — | — | `markdown`, `text`, `html`, `links`, `raw`. Empty: Web Fetch picks one from the content type |
| Wait After Load (ms) | `waitMs` | `number` | — | — | 1 to 60000. Opens the page in a real browser and waits, for content loaded by JavaScript. Slower |
| Actors From | `actorSource` | `string` | — | `mine` | `mine`: Actors you created or used. `store`: public Actors of the Store |
| Search | `search` | `string` | — | — | With `store`: words to look for, such as `google maps` |
| Limit | `limit` | `number` | — | `100` / `20` | Most items returned. Dataset items: 1 to 100000, empty 100. Record keys: 1 to 1000, empty 100. Other lists: 1 to 1000, empty 20 |
| Offset | `offset` | `number` | — | `0` | Items to skip, for the next page |
| Newest First | `newestFirst` | `boolean` | — | `true` | Newest first. For dataset items, off by default (dataset order) |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | `webFetch`: headers sent to the page, such as `Accept-Language`. `makeApiCall`: extra headers; the token is added for you |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

### Find the Input of an Actor

Open the Actor in Apify Console, fill its **Input** tab, then open the **JSON** view and copy it into **Input (JSON)**. For example, Web Fetch takes:

```json
{ "url": "https://example.com", "formats": ["markdown"] }
```

### Run Status

| `status` | Meaning |
|----------|---------|
| `READY`, `RUNNING` | The run has not ended yet |
| `SUCCEEDED` | The run ended well. Its results are in `defaultDatasetId` |
| `FAILED` | The Actor stopped with an error. `statusMessage` says why |
| `TIMING-OUT`, `TIMED-OUT` | The run reached its **Run Timeout** |
| `ABORTING`, `ABORTED` | The run was stopped |

With **Wait for Finish** on, a run that ends as `FAILED`, `TIMED-OUT` or `ABORTED` goes to the `error` output.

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
| `success` | `object` | The run, the items, the page, the list, or the answer of the API call |
| `error` | `Error` | A missing field, a wrong token, a call refused by Apify, or a run that failed |

### Output Structure

**`runActor`, `runTask`, `getRun` and `abortRun`**

```json
{
  "id": "HG7ML7M8z78YcAPEB",
  "actId": "moJRLRc85AitArpNN",
  "status": "SUCCEEDED",
  "statusMessage": null,
  "startedAt": "2026-12-30T23:07:47.140Z",
  "finishedAt": "2026-12-30T23:07:58.302Z",
  "buildNumber": "0.0.42",
  "defaultDatasetId": "WkzbQMuFYuamGv3YF",
  "defaultKeyValueStoreId": "eJNzqsbPiopwJcgGQ",
  "usageTotalUsd": 0.00095,
  "items": [
    { "url": "https://example.com/", "text": "This domain is for use in documentation examples…" }
  ],
  "itemCount": 1
}
```

| Field | Description |
|-------|-------------|
| `id` | ID of the run, for `getRun` and `abortRun` |
| `status` | See [Run Status](#run-status) |
| `defaultDatasetId` | The results, for `getDatasetItems` |
| `defaultKeyValueStoreId` | Files and values the run saved, for `getRecord` |
| `usageTotalUsd` | What the run cost. For Actors paid per result, Apify adds the result charges a few seconds after the run ends: `getRun` later gives the full cost |
| `items`, `itemCount` | Only with **Return Dataset Items** on and a `SUCCEEDED` run |

**`getDatasetItems`** with `json`

```json
{
  "items": [{ "title": "Example Domain", "url": "https://example.com/" }],
  "count": 1,
  "total": 1,
  "offset": 0,
  "hasMore": false
}
```

`count` is the number returned now, `total` the number in the dataset. With `hasMore` `true`, read again with a bigger **Offset**. Right after a run, Apify can take a few seconds to count the items: `total` is then `null`, and `hasMore` is `true` when the page is full.

With another **Format**, the file is in `content`: text for `csv`, `jsonl`, `html`, `xml` and `rss`, base64 for `xlsx`.

```json
{ "content": "\"title\",\"url\"\r\n\"Example Domain\",\"https://example.com/\"\r\n", "format": "csv", "contentType": "text/csv; charset=utf-8", "total": 1, "offset": 0 }
```

**`webFetch`**

```json
{
  "url": "https://example.com/",
  "fetch": { "loadedUrl": "https://example.com/", "httpStatusCode": 200, "contentType": "text/html; charset=utf-8" },
  "metadata": { "title": "Example Domain", "description": null, "languageCode": "en", "canonicalUrl": "https://example.com/" },
  "markdown": "This domain is for use in documentation examples…",
  "links": []
}
```

Only the formats you chose are in the output.

**`getRecord`**

```json
{ "storeId": "eJNzqsbPiopwJcgGQ", "key": "OUTPUT", "contentType": "application/json; charset=utf-8", "encoding": "json", "value": { "pages": 12 } }
```

`encoding` says what `value` holds: `json` (an object or a list), `text`, `base64` (an image, PDF or other file) or `empty`.

**`listRecordKeys`**

```json
{ "storeId": "eJNzqsbPiopwJcgGQ", "keys": [{ "key": "INPUT", "size": 827 }, { "key": "OUTPUT", "size": 64 }], "count": 2, "hasMore": false, "nextStartAfterKey": null }
```

**`listRuns`, `listActors` and `listTasks`**

```json
{
  "runs": [{ "id": "HG7ML7M8z78YcAPEB", "status": "SUCCEEDED", "startedAt": "2026-12-30T23:07:47.140Z", "defaultDatasetId": "WkzbQMuFYuamGv3YF" }],
  "count": 1,
  "total": 17,
  "offset": 0,
  "hasMore": true
}
```

`listActors` returns `actors` and `listTasks` returns `tasks`. A Store **Search** returns only the best matches: `total` is `null` and **Offset** has no effect.

**`makeApiCall`**

```json
{ "statusCode": 200, "headers": { "content-type": "application/json; charset=utf-8" }, "body": { "data": { "username": "my-name" } } }
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: A Page as Markdown for an AI Agent

| Field | Value |
|-------|-------|
| Operation | `webFetch` |
| URL | the page, with **Expression** |
| Output Formats | `markdown` |

Send `markdown` to an AI node.

### Example: Run an Actor and Get Its Results

| Field | Value |
|-------|-------|
| Operation | `runActor` |
| Actor | `apify/web-scraper`, or any Actor of the Store |
| Input (JSON) | the JSON of the Actor's **Input** tab |
| Return Dataset Items | on |
| Max Cost (USD) | `0.5` |

The output has the run and its `items`.

### Example: Start a Long Run, Read It Later

1. **Apify** `runActor` with **Wait for Finish** off: the output has the run `id`.
2. **Delay**, then **Apify** `getRun` with **Run ID** = that `id`.
3. When `status` is `SUCCEEDED`, **Apify** `getDatasetItems` with **Dataset ID** = `defaultDatasetId`.

Or use the [Apify Trigger](/docs/apify-trigger) to start a second workflow when the run ends.

### Example: Read the OUTPUT Record of a Run

Some Actors save their result in the key-value store of the run, not in the dataset.

1. **Apify** `runActor`: the output has `defaultKeyValueStoreId`.
2. **Apify** `getRecord` with **Key-Value Store ID** = `defaultKeyValueStoreId` and **Record Key** empty (`OUTPUT`).
3. Not sure of the key? **Apify** `listRecordKeys` with the same store first.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Fetch a web page as markdown
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Apify** | **API Token**: your token, **Operation** `webFetch`, **URL** `https://example.com`, **Output Formats** `markdown` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the page as markdown.

### Common Patterns

- **Leads from a scraper:** Schedule → Apify (`runActor`, **Return Dataset Items** on) → Loop → CRM
- **Page for AI:** Form or chat → Apify (`webFetch`) → AI node
- **Results of a long run:** [Apify Trigger](/docs/apify-trigger) (`SUCCEEDED`) → Apify (`getDatasetItems`) → sheet

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `401 user-or-token-not-found …`

**Cause:** The token is wrong or was deleted.

**Solution:** In Apify Console, open **Settings** > **API & Integrations** and copy the token again.

#### `Apify run … ended with status FAILED: …`

**Cause:** The Actor stopped with an error, often a wrong input.

**Solution:** Read the message, then open the run in Apify Console (**Runs**) to see its log. Check **Input (JSON)** against the Actor's **Input** tab.

#### The run is returned with `status` `RUNNING`

**Cause:** The run took longer than **Wait Timeout**.

**Solution:** Raise **Wait Timeout** (up to 3600), or read the run later with `getRun`, or use the [Apify Trigger](/docs/apify-trigger).

#### The workflow is stopped during a long wait

**Cause:** **Wait for Finish** waits up to **Wait Timeout**. When the workflow stops, the node stops waiting. A workflow in **Draft** also stops by itself after one hour.

**Solution:** The run goes on in Apify. Read it later with `getRun`, stop it with `abortRun`, or use the [Apify Trigger](/docs/apify-trigger).

#### `402 …` or the run stops for lack of credit

**Cause:** The monthly usage of your plan is used up, or the run needs more memory than your plan allows.

**Solution:** Check **Billing** in Apify Console, lower **Memory (MB)**, or set **Max Cost (USD)**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Token** is empty | Paste your token. See [Get the API Token](#get-the-api-token) |
| `'actorId' must be an ID such as …` | **Actor** is not an ID or a name | Paste the ID, or the name as in the Store, such as `apify/web-scraper` |
| `'input' is not valid JSON: …` | **Input (JSON)** cannot be read | Copy the JSON view of the Actor's **Input** tab |
| `'url' must be an http:// or https:// address.` | **URL** of `webFetch` is not a web address | Type the full address, with `https://` |
| `Apify API Error: 404 record-not-found: …` | No Actor, task, run or dataset has this ID in your account | Check the ID |
| `Apify API Error: 400 invalid-input: …` | Apify refused the input or a field | Read the message and fix the field |
| `Apify API Error: 400 max-total-charge-usd-below-minimum: …` | **Max Cost (USD)** is lower than the minimum of this Actor, such as $0.50 for the Google Maps Scraper | Raise **Max Cost (USD)** to the minimum in the message. You only pay for what the run uses |
| `Apify API Error: 403 full-permission-actor-not-approved: …` | This Actor asks for full access to your account, and you have not approved it | Open the link in the message, read the permissions and approve them in Apify Console, or use another Actor |
| `Apify API Error: 408 …` | `webFetch` took more than 300 seconds | Try again, or remove **Wait After Load** |
| `Apify Web Fetch could not load … (400 run-failed …)` | The site does not exist, is down, or blocks the request | Open the address in a browser. The run log is in Apify Console > **Runs** |
| `Apify Web Fetch returned nothing for …` | The page could not be fetched | Open the address in a browser and check it |
| `'url' must be a path under https://api.apify.com/v2 …` | **URL** of `makeApiCall` points to another site | Type only the path, such as `/v2/acts` |
| `Apify network error: …` | The server running Fusion cannot reach Apify | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Apify Trigger](/docs/apify-trigger) - Start a workflow when a run ends
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial release |

<!-- /SECTION: changelog -->
