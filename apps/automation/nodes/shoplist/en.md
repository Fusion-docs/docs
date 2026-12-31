---
node_id: "shoplist"
title: "Shoplist"
description: "Find Shopify stores by country, category, traffic and the apps they run, enrich domains, look up Shopify apps, read your saved lists, reach store contacts and export CSV files with Shoplist."
category: "Business & Commerce"
subcategory: "CRM & Marketing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - shoplist
  - shopify
  - leads
  - prospecting
  - enrichment
  - ecommerce
related_nodes:
  - manual-trigger
  - log
  - schedule-trigger
  - google-sheets
---

<!-- SECTION: header -->
# Shoplist

> **Category:** Business & Commerce | **Subcategory:** CRM & Marketing | **Type:** Action Node

Find Shopify stores to sell to with [Shoplist](https://shoplist.co): filter millions of stores by country, category, traffic, revenue, team size and the apps they run or don't run. Enrich a list of domains with store data, look up any Shopify app, read the stores on your saved lists in Shoplist, reach the people at a store, and export whole markets to CSV.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each operation is one call to Shoplist. Stores come back on the `success` output, with location, company, traffic and apps data, or only the 10 most useful fields when **Simplify** is on.

Every plan has a number of **unique stores** a month: each distinct store the API returns counts once in the month, however many times you read it. The free plan gives 100. Counting stores, reading apps and a store that is not found are free. See [Plans and limits](#plans-and-limits).

### Key Features

- **Store search:** Country, category, traffic tier, yearly revenue, employees, monthly visits, Shopify Plus, public email or phone, and any other Shoplist filter as JSON
- **By app:** Stores that run an app, or that don't run your app; give apps by their App Store handle or URL
- **Count:** Size a market before you spend anything
- **Enrichment:** Up to 100 domains in one call; each one comes back `found` or `not_found`
- **Apps:** Rating, reviews, developer, category and plans of any Shopify app, and a search of the App Store
- **Saved lists:** Read the stores of your lists in Shoplist, only the new ones since your last run, with why each one joined
- **Contacts:** Search and reveal the people at a store (paid plans)
- **Exports:** One CSV file of every store that matches, with a download link
- **Pages:** One page with a cursor, or **Return All** up to a maximum

### Use Cases

- Each morning, send the stores that joined your Shoplist list to your CRM
- Find stores in France that run Klaviyo but not your app, and add them to a sales sequence
- Add store data (country, revenue, apps, public email) to a column of domains in Google Sheets
- Count how many US fashion stores in the top 100k run a reviews app
- Watch the rating and reviews of competing apps every week

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Sign up at [app.shoplist.co](https://app.shoplist.co). Open **Settings**, then **API**, and create a key. Give it the scopes you need (all of them for every operation), and copy it: it starts with `sl_live_`.
2. Save the key as a Fusion secret.
3. Drag a **Manual Trigger**, a **Shoplist** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
4. In **Shoplist**, choose the secret in **API Key** with **Expression**. Keep **Operation** on `searchStores`.
5. Set **Countries** to `MA`, **Limit** to `1`, and turn **Simplify** on.
6. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows one Moroccan store in `data`, with `has_more` and `next_cursor` for the next page.

### Operations

| Operation | What it does | Fields used |
|-----------|--------------|-------------|
| `searchStores` | Finds stores that match the filters | Apps, Without Apps, the [filters](#filters), Sort, Include, Limit, Cursor, Return All, Max Results, Simplify |
| `searchStoresByApp` | Finds stores that run one app | App, Without Apps, the [filters](#filters), Sort, Include, Limit, Cursor, Return All, Max Results, Simplify |
| `countStores` | Counts the stores that match, for free | Apps, Without Apps, the [filters](#filters) |
| `getStore` | Gets one store | Store, Include, Simplify |
| `enrichDomains` | Gets the stores of up to 100 domains | Domains, Include, Simplify |
| `getApp` | Gets one Shopify app | App, Simplify |
| `searchApps` | Searches Shopify apps | Query, App Category, Limit, Cursor, Return All, Max Results, Simplify |
| `getLists` | Lists your saved lists in Shoplist | Limit, Cursor, Return All, Max Results |
| `getListStores` | Gets the stores on a list | List, Joined After, Include, Limit, Cursor, Return All, Max Results, Simplify |
| `searchContacts` | Finds people at stores (paid plans) | Query, Seniority, Store Domain, Limit, Cursor, Return All, Max Results |
| `revealContacts` | Gets the email and phone of people from `searchContacts` (paid plans) | Contact IDs, Credit Limit |
| `createExport` | Writes every matching store to a CSV file | Apps, Without Apps, the [filters](#filters), Include, Max Rows, Credit Limit, Wait for Finish, Max Wait in Minutes |
| `getExport` | Gets an export and its download link | Export ID |
| `getFilterOptions` | Lists the values of every filter (countries, categories, traffic tiers, themes…) | — |
| `getUsage` | Shows the unique stores used and left this month | — |
| `makeApiCall` | Calls any endpoint of the Shoplist API | Path, Method, Headers, Query String, Body |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Shoplist API key. Use a Fusion secret |
| Operation | `operation` | `string` | ✅ Yes | `searchStores` | One of the [operations](#operations) |
| Store | `store` | `string` | With `getStore` | — | A domain such as `allbirds.com`, a storefront link, or a Shoplist store ID |
| Domains | `domains` | `string` | With `enrichDomains` | — | Up to 100 domains or storefront links, separated by commas or new lines |
| App | `app` | `string` | With `getApp` and `searchStoresByApp` | — | The handle at the end of the app's App Store link (`klaviyo-email-marketing`), the link itself (`https://apps.shopify.com/klaviyo-email-marketing`), or a Shoplist app ID |
| Sort | `sort` | `string` | — | `top` | `top` (best stores first), `newest` (most recently found first) or `id` (stable order, to walk every result) |
| Include | `include` | `string` | — | `location, company, traffic, apps` | Groups of store data, separated by commas: `location`, `company`, `traffic`, `apps`, `contact_channels` (public email and phone), `social`, `storefront` |
| Query | `query` | `string` | — | — | `searchApps`: words in the app name or listing. `searchContacts`: a name or job title |
| App Category | `appCategory` | `string` | — | — | Only apps of this App Store category, such as `Product reviews` |
| List | `list` | `string` | With `getListStores` | — | The list ID from `getLists`, or the link of the list in Shoplist |
| Joined After | `joinedAfter` | `string` | — | — | Only stores that joined the list after this date and time, such as `2026-12-24T12:00:00Z`. Use the newest `joined_at` you already have |
| Seniority | `seniority` | `string` | — | — | Such as `Owner`, `Founder`, `C-Level`, `Director` |
| Store Domain | `storeDomain` | `string` | — | — | Only people at this store |
| Contact IDs | `contactIds` | `string` | With `revealContacts` | — | Up to 10 contact IDs from `searchContacts` |
| Credit Limit | `maxCredits` | `number` | With `createExport` | `0` for `revealContacts` | The most credits the call may spend. With `0`, `revealContacts` only reveals people at stores your team already unlocked, which is free. `createExport` costs 1 credit a row, at least 10 |
| Max Rows | `maxRows` | `number` | — | your plan's limit | The most rows in the export |
| Wait for Finish | `waitForFinish` | `boolean` | — | `true` | On: waits until the file is ready and returns its link. Off: returns the export at once; read it later with `getExport` |
| Max Wait in Minutes | `maxWaitMinutes` | `number` | — | `5` | Longest wait for the export, 1 to 30 |
| Export ID | `exportId` | `string` | With `getExport` | — | The `id` from `createExport` |
| Return All | `returnAll` | `boolean` | — | `false` | Goes through the pages for you, up to **Max Results** |
| Max Results | `maxResults` | `number` | — | `100` | With **Return All**: the most results, 1 to 10,000 |
| Limit | `limit` | `number` | — | `25` | Results in one page, 1 to 100 (`searchContacts`: 1 to 50, default 20) |
| Cursor | `cursor` | `string` | — | — | For the next page: the `next_cursor` of the previous result, with the same filters |
| Simplify | `simplify` | `boolean` | — | `false` | Only the 10 most useful fields of each store or app. Stores on a list also keep `email`, `phone` and the list fields |
| Path | `path` | `string` | With `makeApiCall` | — | Path under `https://api.shoplist.co/v1`, such as `/usage`. The key is added for you |
| Method | `method` | `string` | — | `GET` | HTTP method |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row, such as `Idempotency-Key` |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, JSON, such as `{"filters": {"countries": ["US"]}}` |

The form only shows the fields of the selected operation. Lists such as **Countries** and **Domains** also take a JSON array, such as `["US", "CA"]`.

### Filters

`searchStores`, `searchStoresByApp`, `countStores` and `createExport` share these fields. All of them are optional, and a store must match every field you fill in.

| Field in the form | Name | Description |
|-------------------|------|-------------|
| Apps | `apps` | Stores that run any of these apps, up to 20: App Store handles, App Store links or Shoplist app IDs. Not in `searchStoresByApp`, which uses **App** |
| Without Apps | `excludeApps` | Leave out stores that run any of these apps, up to 20, such as your own app to find new customers |
| Countries | `countries` | Two-letter country codes, such as `US, FR, MA` |
| Categories | `categories` | Store categories by name, such as `Apparel & Accessories; Health & Beauty`. Separate them with `;` or new lines. `getFilterOptions` lists them |
| Traffic Tiers | `trafficTiers` | Such as `Top 10k`, `Top 100k`, `Top 1M` |
| Yearly Revenue | `revenueRanges` | `Under $100K`, `$100K-$1M`, `$1M-$5M`, `$5M-$20M`, `$20M-$100M`, `$100M+` |
| Employees | `employeeRanges` | `1-10`, `11-50`, `51-200`, `201-500`, `501-1,000`, `1,001-5,000`, `5,001-10,000`, `10,001+` |
| Monthly Visits | `visitRanges` | `Under 50K`, `50K-200K`, `200K-1M`, `1M-5M`, `5M-20M`, `20M+` |
| Shopify Plus Only | `shopifyPlusOnly` | Only Shopify Plus stores |
| With Public Email | `requireEmail` | Only stores with a public business email |
| With Public Phone | `requirePhone` | Only stores with a public business phone |
| Include Closed Stores | `includeClosed` | Also closed and password-protected stores |
| Advanced Filters (JSON) | `advancedFilters` | Any other Shoplist filter, such as `{"currencies": ["EUR"], "products_sold": ["dresses"], "core_web_vitals": ["passes"]}`. `getFilterOptions` lists the values. The fields above win over the same keys here |

### Plans and Limits

| | Free | Paid plans |
|---|---|---|
| Unique stores a month | 100 | more, see [shoplist.co/pricing](https://shoplist.co/pricing) |
| Saved lists | 1, the API returns its first 25 stores | more lists and stores |
| Contacts | — | `searchContacts` and `revealContacts` |
| Credits | 100 | more; credit packs too |

- A store counts once a month, whatever operation returns it. `countStores`, `getApp`, `searchApps`, `getLists`, `getFilterOptions`, `getUsage` and a store that is not found don't count.
- `createExport` spends 1 credit a row, at least 10. Unused credits are given back when the file is written.
- A key can make 60 calls a minute. When Shoplist asks to wait a few seconds, the node waits and tries again for you.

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
| `success` | `object` | The stores, apps, lists, contacts, export or usage |
| `error` | `Error` | A missing or wrong field, an unknown app or store, a refused key, or a plan limit |

### Output Structure

**`searchStores`** with **Simplify** on (also `searchStoresByApp`)

```json
{
  "data": [
    {
      "id": "09023feb-268d-4c86-ae96-d5a63d8df03b",
      "domain": "shop-beauty.dior.ma",
      "name": "Dior Beauty Maroc",
      "url": "https://shop-beauty.dior.ma",
      "status": "open",
      "category": "Health & Beauty",
      "country": "MA",
      "traffic_rank_tier": "Top 5M",
      "estimated_annual_revenue": "$1M–$5M",
      "app_count": 0
    }
  ],
  "has_more": true,
  "next_cursor": "eyJ2IjoxLCJzb3J0IjoidG9wIi…",
  "count": 1
}
```

With **Simplify** off, each store has all its fields: `myshopify_domain`, `description`, `logo_url`, `subcategory`, `first_recorded_at`, and the groups of **Include**, such as `location`, `company`, `traffic`, `apps` and `contact_channels`. **`getStore`** returns one store, in the same shape.

**`countStores`**

```json
{ "count": 27, "counted_at": "2026-12-31T22:49:35.741Z" }
```

**`enrichDomains`** with **Simplify** on

```json
{
  "data": [
    { "input": "shop-beauty.dior.ma", "outcome": "found", "id": "09023feb-…", "domain": "shop-beauty.dior.ma", "name": "Dior Beauty Maroc", "country": "MA" },
    { "input": "no-such-store.com", "outcome": "not_found" }
  ],
  "count": 2,
  "found": 1
}
```

**`getApp`** with **Simplify** on (each app of `searchApps` too)

```json
{
  "id": "8eb46e8b-9fce-4b13-acda-3884b137535c",
  "handle": "klaviyo-email-marketing",
  "name": "Klaviyo: Email Marketing & SMS",
  "app_store_url": "https://apps.shopify.com/klaviyo-email-marketing",
  "developer": "Klaviyo",
  "category": "Email marketing",
  "rating": 4.7,
  "review_count": 3550,
  "built_for_shopify": false,
  "has_free_plan": false
}
```

**`getLists`**

```json
{
  "data": [
    { "object": "list", "id": "80dfc767-f9e4-4b4f-92f4-372ab1ede633", "name": "Uses Klaviyo, Morocco", "url": "https://app.shoplist.co/store-lists/80dfc767-…", "store_count": 183, "created_at": "2026-12-31T22:51:34Z", "refreshed_at": "2026-12-31T22:55:01Z" }
  ],
  "has_more": false,
  "next_cursor": null,
  "count": 1
}
```

**`getListStores`** with **Simplify** on and **Include** with `contact_channels`

```json
{
  "data": [
    {
      "id": "f96e9e8a-afd6-4f05-8281-ec4b40aa2445",
      "domain": "urperfume.ma",
      "name": "UrPerfume",
      "country": "MA",
      "app_count": 7,
      "email": "contact@urperfume.ma",
      "phone": "+212…",
      "reason": null,
      "reason_at": null,
      "joined_at": null,
      "list_status": "not_contacted",
      "note": null
    }
  ],
  "has_more": true,
  "next_cursor": "eyJ2IjoxLCJvZiI6…",
  "count": 1
}
```

`reason` says why the store is on the list, such as the app it dropped, and `joined_at` when it joined (null for stores that were there from the start). `list_status` is `not_contacted`, `contacted`, `replied` or `won`, as your team marked it.

**`createExport`** with **Wait for Finish** on (also **`getExport`**)

```json
{
  "object": "export",
  "id": "6e7fd756-f7af-5f1a-ba49-7fb31ba60d7c",
  "status": "completed",
  "format": "csv_zip",
  "estimated_rows": 27,
  "row_limit": 10,
  "rows_written": 10,
  "credits": { "reserved": 10, "charged": 10, "refunded": 0 },
  "download": { "url": "https://…/export-6e7fd756-….zip", "expires_at": "…" }
}
```

The file is a ZIP with one CSV. The download link works for 15 minutes; `getExport` gives a new one. With **Wait for Finish** off, `status` is `queued` or `running`.

**`getUsage`**

```json
{
  "object": "usage",
  "period": { "start_at": "2026-12-31T00:00:00.000Z", "end_at": "2027-01-31T00:00:00.000Z" },
  "unique_stores": { "limit": 100, "used": 6, "remaining": 94 }
}
```

**`getFilterOptions`**: `{ "countries": [ … ], "categories": [ { "value": "…", "label": "Apparel & Accessories" } ], "traffic_tiers": [ … ], "themes": [ … ], "currencies": [ … ], … }`. **`makeApiCall`**: `{ "statusCode": 200, "headers": { … }, "body": { … } }`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: New Stores on Your List to a CRM

| Field | Value |
|-------|-------|
| Operation | `getListStores` |
| List | the link of your list in Shoplist |
| Joined After | the newest `joined_at` of the last run, kept in a variable |
| Include | `location, company, contact_channels` |
| Simplify | on |

Shoplist refreshes lists once a day: run it every few hours with a **Schedule Trigger**.

### Example: Stores That Run Klaviyo but Not Your App

| Field | Value |
|-------|-------|
| Operation | `searchStores` |
| Apps | `klaviyo-email-marketing` |
| Without Apps | `https://apps.shopify.com/your-app` |
| Countries | `FR, BE` |
| With Public Email | on |
| Return All | on |
| Max Results | `50` |
| Simplify | on |

### Example: Enrich a Column of Domains

| Field | Value |
|-------|-------|
| Operation | `enrichDomains` |
| Domains | the domains of the sheet, with **Expression** |
| Include | `location, company, traffic, apps, contact_channels` |

### Example: Size a Market First

| Field | Value |
|-------|-------|
| Operation | `countStores` |
| Countries | `US` |
| Categories | `Apparel & Accessories` |
| Traffic Tiers | `Top 100k` |
| Yearly Revenue | `$1M-$5M, $5M-$20M` |

### Example: Export a Market to CSV

| Field | Value |
|-------|-------|
| Operation | `createExport` |
| Apps | `judgeme` |
| Countries | `MA` |
| Max Rows | `500` |
| Credit Limit | `500` |

`download.url` holds the link of the file, for an HTTP Request node.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find Shopify stores
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Shoplist** | **API Key**: your secret, **Operation** `searchStores`, **Countries** `MA`, **Limit** `1`, **Simplify** on |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows one store in `data`.

### Common Patterns

- **List to CRM:** Schedule Trigger → Shoplist (`getListStores`, **Joined After**) → HubSpot or Google Sheets
- **Enrich leads:** Google Sheets (domains) → Shoplist (`enrichDomains`) → Google Sheets
- **Prospecting:** Shoplist (`searchStores` with **Without Apps**) → an email tool
- **App watch:** Schedule Trigger → Shoplist (`getApp`) → Slack when `rating` or `review_count` changes
- **Chain:** Shoplist (`getApp`) → Shoplist (`searchStoresByApp` with the `id` of the app)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The unique stores of the month are used

**Cause:** Every distinct store the API returns counts once a month.

**Solution:** `getUsage` shows what is left and when it comes back. Count first with `countStores`, which is free, keep **Limit** small while you build, and read the same stores again: they don't count twice.

#### A new list does not show in `getLists`, or `getListStores` takes long

**Cause:** Shoplist builds a new list in the minutes after you save it. Until then, the list may be missing, and Shoplist can answer `503 Lists are unavailable. Retry shortly.`

**Solution:** The node waits and tries again for up to 2 minutes. If it still fails, run it again a few minutes later.

#### Only 25 stores of the list come back

**Cause:** Your plan sets how many stores of a list the API returns, the same number the list shows in Shoplist. The free plan shows 25. `store_count` in `getLists` counts them all.

**Solution:** Upgrade at [shoplist.co/pricing](https://shoplist.co/pricing), or make smaller lists.

#### Contacts give `402 … plan_required`

**Cause:** `searchContacts` and `revealContacts` need a paid plan with API access to store people.

**Solution:** Upgrade at [shoplist.co/pricing](https://shoplist.co/pricing). The public email and phone of a store come with **Include** `contact_channels` on every plan.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required. …` | **API Key** is empty | Choose the secret that holds your key |
| `Shoplist API Error: 401 Authentication is required. [unauthenticated] …` | The key is wrong or deleted | Copy the key again from [app.shoplist.co/settings/api](https://app.shoplist.co/settings/api) |
| `Shoplist API Error: 403 … [insufficient_scope] …` | The key lacks the scope of this operation | Give the key the scope in Shoplist |
| `'store' is required: …` | **Store** is empty | Give a domain such as `allbirds.com` |
| `'countries' has 'Morocco'. Use two-letter country codes, …` | A country is not a code | Write `MA`, `US`, `FR`… |
| `'apps' has 'my-app', which Shoplist does not know. …` | The app handle is wrong | Copy the handle from the end of the app's App Store link |
| `'categories' has 'Fashion'. Use a category name such as …` | The category name is wrong | Use a name from `getFilterOptions` |
| `'revenueRanges' has '$2M'. Use: …` | A range is wrong | Use the ranges in the message |
| `'include' has 'photos'. Use: …` | A group name is wrong | Use the groups in the message |
| `'limit' must be a whole number from 1 to 100.` | **Limit** is out of range | Use a number in the range |
| `'list' does not hold a Shoplist list ID. …` | **List** has no list ID | Give the ID from `getLists` or the link of the list |
| `'maxCredits' is required for createExport: …` | **Credit Limit** is empty | Set it to at least the number of rows |
| `Shoplist API Error: 404 The store was not found. [not_found]` | Shoplist has no Shopify store at this domain | Check the domain; this costs nothing |
| `Shoplist API Error: 400 One or more request fields are invalid. (filters.countries.0: …) [invalid_request]` | A value in **Advanced Filters** or **Body** is wrong | Fix the field named in brackets |
| `Shoplist API Error: 402 … [plan_required] …` | The operation needs a paid plan | See [Contacts give 402](#contacts-give-402--plan_required) |
| `Shoplist API Error: 402 … [allowance_exceeded] …` | No unique stores left this month | See [The unique stores of the month are used](#the-unique-stores-of-the-month-are-used) |
| `Shoplist API Error: 402 This export needs an estimated 10 credits, more than max_credits allows. [spending_cap_exceeded] …` | **Credit Limit** is lower than the cost | Raise **Credit Limit**, or lower **Max Rows** |
| `Shoplist API Error: 402 … [insufficient_credits] …` | No credits left | Buy credits or upgrade in Shoplist |
| `Shoplist API Error: 410 … [cursor_expired]` | The cursor is too old | Start again without **Cursor** |
| `Shoplist API Error: 503 Lists are unavailable. Retry shortly. [service_unavailable]` | Shoplist is building the list | See [A new list does not show](#a-new-list-does-not-show-in-getlists-or-getliststores-takes-long) |
| `Shoplist export … did not end in 5 minutes. …` | The export is big | Raise **Max Wait in Minutes**, or read it later with `getExport` |
| `'path' must be a path under https://api.shoplist.co/v1, …` | **Path** points to another site | Give a path such as `/usage` |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Sheets](/docs/google-sheets) - Keep the stores in a sheet
- [Schedule Trigger](/docs/schedule-trigger) - Read your lists every few hours
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | First version: store search, count, enrichment, apps, saved lists, contacts, exports, usage and API calls |

<!-- /SECTION: changelog -->
