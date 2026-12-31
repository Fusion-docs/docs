---
node_id: "firecrawl"
title: "Firecrawl"
description: "Scrape, crawl, map and search websites with Firecrawl, and extract data from pages with an AI prompt. Pages come back as clean markdown for AI."
category: "web-search"
subcategory: "web-scraping"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - firecrawl
  - scraping
  - crawler
  - markdown
  - web
related_nodes:
  - manual-trigger
  - log
  - apify
  - http-request
---

<!-- SECTION: header -->
# Firecrawl

> **Category:** Web Search & Information | **Subcategory:** Web Scraping | **Type:** Action Node

Turn websites into data for AI with [Firecrawl](https://www.firecrawl.dev): get one page as markdown, crawl a whole site, list its URLs, search the web, or take fields from pages with an AI prompt. The node needs the API key of your Firecrawl account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Firecrawl opens the page for you (JavaScript, ads and pop-ups included) and returns clean content. A **crawl** and an **extract** run as jobs on Firecrawl: the node can wait until the job ends and return its pages in the same step, or return the job ID at once.

### Key Features

- **Scrape a page:** Markdown, HTML, raw HTML, links or a short summary of one page
- **Crawl a site:** Every page under an address, with paths to include or skip and a page limit
- **Map a site:** The list of URLs of a site, filtered by words
- **Search the web:** Web, news and image results, with the content of each page if you want it
- **Extract with AI:** Fields from one or more pages from a prompt, with an optional JSON Schema
- **Wait or not:** Wait until a crawl or extract ends (up to one hour), or start it and read it later; cancel it when you want
- **Any other endpoint:** **Make an API Call** reaches every Firecrawl endpoint, with your key already added

### Use Cases

- Give an AI agent the text of a page as markdown
- Crawl a documentation site and load it into a knowledge base
- Take the name, price and stock of products from shop pages
- Find the news of the week about a company

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API key: see [Get the API Key](#get-the-api-key).
2. Drag a **Manual Trigger**, a **Firecrawl** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **Firecrawl**, choose your key in **API Key**.
4. Keep **Operation** `scrape`, type `https://example.com` in **URL**, and choose `markdown` in **Formats**.
5. Save, start the workflow, then click the **Manual Trigger**. After a few seconds, the **Log** node shows the page, with its `markdown` and `metadata.title`.

### Get the API Key

1. Create an account on [firecrawl.dev](https://www.firecrawl.dev). The free plan gives 1,000 credits each month, without a card.
2. In the Firecrawl dashboard, open **API Keys** and click **Create**.
3. Copy the key. It starts with `fc-`.
4. Save it as a Fusion secret, and choose the secret in **API Key** with **Expression**.

### What It Costs

Each call uses credits of your Firecrawl plan:

| Action | Credits |
|--------|---------|
| One page scraped or crawled | 1 |
| A map | 1 |
| A search | 2 per 10 results |
| One page with an AI format (`extract`, or a `json` format in **Advanced Formats**) | 5 |

The `creditsUsed` field of a crawl or extract says what it used. **Make an API Call** with `/v2/team/credit-usage` gives the credits left.

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `scrape` | Scrape a Website | Returns one page | URL, Formats, Advanced Formats, and the page options |
| `crawl` | Crawl a Website | Reads every page of a site, and can wait for the result | URL, Prompt, Include Paths, Exclude Paths, Max Discovery Depth, Sitemap, Limit, Formats, Wait for Finish, Wait Timeout, and the crawl options |
| `getCrawlStatus` | Get Crawl Status | Returns a crawl: status, counts and pages | Job ID |
| `cancelCrawl` | — | Stops a crawl | Job ID |
| `map` | Map a Website | Returns the URLs of a site | URL, Search, Sitemap, Include Subdomains, Limit, Timeout |
| `search` | Search a Website | Searches the web, news or images | Search Query, Sources, Limit, Time Filter, Location, Country, Formats, Timeout |
| `extract` | Extract a Website | Takes data from pages with an AI prompt, and can wait for the result | URLs, Prompt, Schema, Formats, Wait for Finish, Wait Timeout, and the page options |
| `getExtractStatus` | Get Extract Status | Returns an extract: status and data of each page | Job ID |
| `cancelExtract` | — | Stops an extract | Job ID |
| `makeApiCall` | Make an API Call | Calls any Firecrawl endpoint | URL, Method, Headers, Query String, Body |

Firecrawl closed its old `/extract` endpoint in December 2026. The node runs `extract` as a batch scrape with an AI format, as Firecrawl advises. **Enable Web Search**, **Ignore Sitemap** and **Show Sources** of the Make module are no longer offered by Firecrawl.

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Firecrawl API key (`fc-...`) |
| Operation | `operation` | `string` | ✅ Yes | `scrape` | One of the [operations](#operations) |
| URL | `url` | `string` | With `scrape`, `crawl`, `map`, `makeApiCall` | — | `scrape`: the page. `crawl`, `map`: the address the site starts from. `makeApiCall`: a path such as `/v2/team/credit-usage` |
| URLs | `urls` | `array` | With `extract` | — | The pages to read, one per row, or a list from an earlier step |
| Prompt | `prompt` | `string` | With `extract` | — | `extract`: what to take from each page, such as `Get the company name and email`. `crawl`: the pages you want, in plain words |
| Schema (JSON) | `extractSchema` | `json` | — | — | A JSON Schema of the data. Empty: Firecrawl picks the fields from the prompt |
| Search Query | `query` | `string` | With `search` | — | The words to search for |
| Job ID | `jobId` | `string` | With `getCrawlStatus`, `cancelCrawl`, `getExtractStatus`, `cancelExtract` | — | The `id` returned by `crawl` or `extract` |
| Wait for Finish | `waitForFinish` | `boolean` | — | `true` | Wait until the job ends and return its pages. Off: return the job `id` at once |
| Wait Timeout (seconds) | `waitTimeout` | `number` | — | `300` | Longest wait, from 1 to 3600. A job still going after that is returned with its `status` and the pages done so far |
| Formats | `formats` | `array` | — | `markdown` | `markdown`, `summary`, `html`, `rawHtml`, `links`. In `search`: empty gives only title, URL and description. In `extract`: added next to the data |
| Advanced Formats (JSON) | `customFormat` | `json` | — | — | In `scrape`: a JSON list of formats that replaces **Formats**, such as `[{"type":"screenshot","fullPage":true}]` |
| Limit | `limit` | `number` | — | `10` / `100` / `5` | `crawl`: most pages read, empty 10. `map`: most URLs, 1 to 100000, empty 100. `search`: most results per source, 1 to 100, empty 5 |
| Timeout (ms) | `timeoutMs` | `number` | — | `60000` | Firecrawl stops after this time. `scrape` and `extract`: 1000 to 300000 |

**Page options** (`scrape` and `extract`)

| Field in the form | Name | Type | Default | Description |
|-------------------|------|------|---------|-------------|
| Only Main Content | `onlyMainContent` | `boolean` | `true` | Leave out headers, menus and footers. Also in `crawl` |
| Include Tags | `includeTags` | `array` | — | Only these HTML tags, classes or ids, such as `article`, `.content` |
| Exclude Tags | `excludeTags` | `array` | — | Tags, classes or ids to leave out, such as `nav`, `.ads` |
| Max Age (ms) | `maxAge` | `number` | 2 days | A cached copy younger than this is used, which is faster. `0`: always a fresh page |
| Wait Time (ms) | `waitFor` | `number` | — | 0 to 60000. Wait after the page loads, for content added by JavaScript |
| Mobile | `mobile` | `boolean` | `false` | Open the page as a phone would |
| Skip TLS Verification | `skipTlsVerification` | `boolean` | `false` | Open pages with a bad or self-signed certificate |
| Country | `country` | `string` | `US` | Two-letter code, such as `MA` or `FR`. Also in `search` |
| Languages | `languages` | `array` | — | Preferred languages, such as `fr-FR` |
| Remove Base64 Images | `removeBase64Images` | `boolean` | `true` | Leave images written inside the page out of the markdown |
| Block Ads | `blockAds` | `boolean` | `true` | Block ads and cookie pop-ups |
| Proxy | `proxy` | `string` | `default` | `basic`: fast. `enhanced`: for sites that block bots. `auto`: basic, then enhanced. `default`: Firecrawl picks |
| Store in Cache | `storeInCache` | `boolean` | `true` | In `scrape`. Off: Firecrawl keeps no copy of the page |
| Headers | `headers` | `array` | — | Headers sent to the page, such as `Cookie`. In `makeApiCall`: extra headers of the call |

**Crawl options**

| Field in the form | Name | Type | Default | Description |
|-------------------|------|------|---------|-------------|
| Include Paths (regex) | `includePaths` | `array` | — | Only pages whose path matches, such as `^/blog/.*` |
| Exclude Paths (regex) | `excludePaths` | `array` | — | Pages whose path matches are skipped |
| Max Discovery Depth | `maxDiscoveryDepth` | `number` | — | How many links deep from the start page |
| Sitemap | `sitemap` | `string` | `default` | `include`: sitemap and links. `skip`: ignore the sitemap. `only`: only URLs in the sitemap. Also in `map` |
| Ignore Query Parameters | `ignoreQueryParameters` | `boolean` | `false` | Read the same path with other `?parameters` once |
| Crawl Entire Domain | `crawlEntireDomain` | `boolean` | `false` | Also follow links to sibling and parent paths |
| Allow External Links | `allowExternalLinks` | `boolean` | `false` | Follow links to other websites |
| Allow Subdomains | `allowSubdomains` | `boolean` | `false` | Follow links to subdomains |
| Delay (seconds) | `delay` | `number` | — | Pause between pages. Pages are then read one at a time |
| Max Concurrency | `maxConcurrency` | `number` | — | Most pages read at the same time |

**Map, search and API call**

| Field in the form | Name | Type | Default | Description |
|-------------------|------|------|---------|-------------|
| Search | `search` | `string` | — | In `map`: only URLs about these words, best matches first |
| Include Subdomains | `includeSubdomains` | `boolean` | `false` | In `map`: also list URLs of subdomains |
| Sources | `sources` | `array` | `web` | In `search`: `web`, `news`, `images` |
| Time Filter | `tbs` | `string` | — | In `search`: `qdr:h`, `qdr:d`, `qdr:w`, `qdr:m`, `qdr:y`, or `cdr:1,cd_min:MM/DD/YYYY,cd_max:MM/DD/YYYY` |
| Location | `location` | `string` | — | In `search`: where the search is done from, such as `Paris,France` |
| Method | `method` | `string` | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Query String | `queryString` | `array` | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

### Job Status

| `status` | Meaning |
|----------|---------|
| `started` | Returned at once with **Wait for Finish** off |
| `scraping` | The job is still reading pages |
| `completed` | All pages are done. They are in `data` |
| `failed` | The job stopped with an error |
| `cancelled` | The job was stopped with `cancelCrawl` or `cancelExtract` |

With **Wait for Finish** on, a job that ends as `failed` or `cancelled` goes to the `error` output.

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
| `success` | `object` | The page, the job, the URLs, the results, or the answer of the API call |
| `error` | `Error` | A missing field, a wrong key, a page that cannot load, a call refused by Firecrawl, or a job that failed |

### Output Structure

**`scrape`**

```json
{
  "markdown": "This domain is for use in documentation examples…",
  "links": ["https://iana.org/help/example-domains"],
  "metadata": { "title": "Example Domain", "language": "en", "sourceURL": "https://example.com", "url": "https://example.com/", "statusCode": 200 }
}
```

Only the formats you chose are in the output: `markdown`, `summary`, `html`, `rawHtml`, `links`, or the fields of an advanced format such as `json` or `screenshot`.

**`crawl`, `getCrawlStatus`, `extract` and `getExtractStatus`**

```json
{
  "id": "01a2cb87-16fa-76ea-b2ce-12801c4a88bd",
  "status": "completed",
  "completed": 2,
  "total": 2,
  "creditsUsed": 2,
  "expiresAt": "2027-01-01T09:50:23.000Z",
  "data": [
    { "markdown": "# Introduction…", "metadata": { "title": "Introduction | Firecrawl", "sourceURL": "https://docs.firecrawl.dev" } }
  ],
  "count": 2,
  "hasMore": false
}
```

| Field | Description |
|-------|-------------|
| `id` | ID of the job, for the status and cancel operations |
| `status` | See [Job Status](#job-status) |
| `data` | One item per page. In `extract`, each item has `json` (the data) and `metadata.sourceURL` |
| `count` | Number of pages in `data` |
| `creditsUsed` | Credits the job used |
| `expiresAt` | Firecrawl keeps the result until this time (24 hours) |
| `hasMore` | `true` when the job is still running and more pages are ready than the node read. Read again with the status operation |

With **Wait for Finish** off, `crawl` and `extract` return only `{ "id": "…", "status": "started" }`.

**`extract`** item

```json
{ "json": { "title": "Example Domain", "summary": "This domain is for use in documentation examples." }, "metadata": { "sourceURL": "https://example.com" } }
```

**`cancelCrawl`, `cancelExtract`**

```json
{ "id": "01a2cb8b-80da-7243-87ab-d22fa4512e5f", "status": "cancelled" }
```

**`map`**

```json
{ "links": [{ "url": "https://www.firecrawl.dev/pricing", "title": "Pricing | Firecrawl", "description": "…" }], "count": 1 }
```

**`search`**

```json
{
  "results": [
    { "source": "web", "url": "https://github.com/firecrawl/firecrawl", "title": "GitHub - firecrawl/firecrawl", "description": "…" },
    { "source": "news", "url": "https://…", "title": "…" }
  ],
  "count": 2,
  "web": [],
  "news": [],
  "images": []
}
```

`results` holds every result with its `source`; `web`, `news` and `images` hold them by source. With **Formats**, each result also has the content of its page, such as `markdown`.

**`makeApiCall`**

```json
{ "statusCode": 200, "headers": { "content-type": "application/json; charset=utf-8" }, "body": { "success": true, "data": { "remainingCredits": 2348 } } }
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: A Page as Markdown for an AI Agent

| Field | Value |
|-------|-------|
| Operation | `scrape` |
| URL | the page, with **Expression** |
| Formats | `markdown` |

Send `markdown` to an AI node.

### Example: Take Product Data from Pages

| Field | Value |
|-------|-------|
| Operation | `extract` |
| URLs | the product pages |
| Prompt | `Get the product name, price and whether it is in stock.` |
| Schema (JSON) | `{"type":"object","properties":{"name":{"type":"string"},"price":{"type":"number"},"inStock":{"type":"boolean"}}}` |

Each item of `data` has the product in `json`.

### Example: Crawl the Blog of a Site

| Field | Value |
|-------|-------|
| Operation | `crawl` |
| URL | `https://example.com` |
| Include Paths (regex) | `^/blog/.*` |
| Limit | `50` |
| Formats | `markdown` |

The output has one item per blog page in `data`.

### Example: Start a Big Crawl, Read It Later

1. **Firecrawl** `crawl` with **Wait for Finish** off: the output has the job `id`.
2. **Delay**, then **Firecrawl** `getCrawlStatus` with **Job ID** = that `id`.
3. When `status` is `completed`, use `data`. To stop it before, use `cancelCrawl`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Scrape a web page as markdown
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Firecrawl** | **API Key**: your key, **Operation** `scrape`, **URL** `https://example.com`, **Formats** `markdown` |
| **Log** | — |

Choose your key in **API Key**, save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the page as markdown.

### Common Patterns

- **Page for AI:** Form or chat → Firecrawl (`scrape`) → AI node
- **Site to knowledge base:** Manual Trigger → Firecrawl (`crawl`) → Loop over `data` → vector store
- **Map then scrape:** Firecrawl (`map`, **Search** `pricing`) → Firecrawl (`scrape`, **URL** = `links.0.url`)
- **News watch:** Schedule → Firecrawl (`search`, **Sources** `news`, **Time Filter** `qdr:d`) → email

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Firecrawl API Error: 401 Unauthorized: Invalid token …`

**Cause:** The key is wrong or was deleted.

**Solution:** In the Firecrawl dashboard, open **API Keys** and copy the key again.

#### `Firecrawl API Error: 402 …`

**Cause:** The credits of your plan are used up.

**Solution:** Wait for the next month, or add credits in the Firecrawl dashboard. Lower **Limit** in `crawl` to use fewer credits.

#### The job is returned with `status` `scraping`

**Cause:** The crawl or extract took longer than **Wait Timeout**.

**Solution:** Raise **Wait Timeout** (up to 3600), or read the job later with `getCrawlStatus` or `getExtractStatus`.

#### The workflow is stopped during a long wait

**Cause:** **Wait for Finish** waits up to **Wait Timeout**. When the workflow stops, the node stops waiting. A workflow in **Draft** also stops by itself after one hour.

**Solution:** The job goes on in Firecrawl. Read it later with the status operation, or stop it with `cancelCrawl` or `cancelExtract`.

#### Other nodes of the workflow wait while a crawl runs

**Cause:** With **Wait for Finish** on, the node keeps its step until the job ends.

**Solution:** For a big crawl, turn **Wait for Finish** off and read the job later.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Key** is empty | Choose your key. See [Get the API Key](#get-the-api-key) |
| `'url' must be an http:// or https:// address.` | **URL** is not a web address | Type the full address, with `https://` |
| `'urls' is required: give at least one page.` | **URLs** of `extract` is empty | Add at least one page |
| `'prompt' is required.` | **Prompt** of `extract` is empty | Say what to take from the pages |
| `'jobId' must be a job ID such as …` | **Job ID** is not the `id` of a job | Map the `id` of `crawl` or `extract` |
| `'country' must be a two-letter code …` | **Country** is a name | Type a code such as `MA` |
| `Firecrawl API Error: 404 Job not found` | No job has this ID, or it expired after 24 hours | Check the ID, or run the job again |
| `Firecrawl API Error: 409 Crawl is already completed` | `cancelCrawl` on a crawl that has ended | Nothing to stop. Read it with `getCrawlStatus` |
| `Firecrawl API Error: 400 BAD_REQUEST: …` | Firecrawl refused a field | Read the message and fix the field |
| `Firecrawl API Error: SCRAPE_DNS_RESOLUTION_ERROR: …` | The site does not exist | Open the address in a browser and check it |
| `Firecrawl API Error: 408 …` | The page took longer than **Timeout** | Raise **Timeout (ms)**, or try **Proxy** `enhanced` |
| `Firecrawl job … ended with status failed.` | The crawl or extract stopped with an error | Run it again; check the address in a browser |
| `'url' must be a path under https://api.firecrawl.dev …` | **URL** of `makeApiCall` points to another site | Type only the path, such as `/v2/team/credit-usage` |
| `Firecrawl network error: …` | The server running Fusion cannot reach Firecrawl | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Apify](/docs/apify) - Run ready-made scrapers, such as Google Maps
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial release |

<!-- /SECTION: changelog -->
