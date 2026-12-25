---
node_id: "ebay-search"
title: "eBay Search"
description: "Search eBay listings on several eBay sites through SerpApi and get titles, prices, shipping, condition and links."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - ebay
  - shopping
  - prices
  - serpapi
  - search
related_nodes:
  - duck-duck-go-search
  - jina-search
  - http-request
---

<!-- SECTION: overview -->
# eBay Search

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search **eBay listings** on several eBay sites (US, UK, Germany, France…) through **SerpApi**, a paid search-scraping service. For each listing the node returns the title, price, shipping, condition, location, image and link.

### Use Cases

- **Price watch:** Track the price of a product and alert when it drops.
- **Market research:** Compare second-hand prices of a product.
- **Sourcing:** Find listings for a part or a model.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiKey` | `string` | Yes* | SerpApi API key (**serpapi.com → Dashboard → API key**). *If empty, the `SERPAPI_API_KEY` variable of the Fusion server is used. |

SerpApi has a free plan with a small number of searches per month; each run uses one search.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | `string` | Yes | — | Product to search for, e.g. `mechanical keyboard`. |
| `domain` | `enum` | No | `ebay.com` | `ebay.com`, `ebay.co.uk`, `ebay.de`, `ebay.fr`, `ebay.it`, `ebay.es`, `ebay.ca`, `ebay.com.au`. |
| `maxResults` | `number` | No | `20` | Listings to return, 1 to 100 (from the first results page). |

If `query` is empty and the input is plain text, that text is used.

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
| `success` | `object` | `success`, `query`, `domain`, `totalResults`, `items` (listings), `scrapedAt`, `searchMetadata`. |
| `error` | `Error` | `eBay search via SerpAPI failed: <reason>`, e.g. a missing key, `Invalid API key`, or no searches left. |

Fields of each item: `position`, `title`, `price` (as shown, e.g. `$69.99`), `shipping`, `condition`, `url`, `thumbnail`, `bids` (auctions), `location`.

### Output Example

```json
{
  "success": true,
  "query": "mechanical keyboard",
  "domain": "ebay.com",
  "totalResults": 48000,
  "items": [
    {
      "position": 1,
      "title": "Keychron K2 Wireless Mechanical Keyboard RGB Brown Switch",
      "price": "$69.99",
      "shipping": "Free shipping",
      "condition": "Pre-Owned",
      "url": "https://www.ebay.com/itm/1234567890",
      "thumbnail": "https://i.ebayimg.com/images/g/abc/s-l500.jpg",
      "location": "from United States"
    }
  ],
  "scrapedAt": "2026-12-25T10:15:00.000Z",
  "searchMetadata": {
    "serpapi_id": "676bdc1e8a1b2c3d4e5f6a7b",
    "status": "Success",
    "created_at": "2026-12-25 10:14:58 UTC"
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
title: Search eBay listings
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **eBay Search Node:** Searches the listings.
3. **Log Node:** Displays the result.

### Example Configurations

#### US listings

```json
{
  "apiKey": "{{ secrets.SERPAPI_API_KEY }}",
  "query": "mechanical keyboard",
  "domain": "ebay.com",
  "maxResults": 10
}
```

#### French eBay, query from the previous node

```json
{
  "apiKey": "{{ secrets.SERPAPI_API_KEY }}",
  "query": "{{ input.product }}",
  "domain": "ebay.fr",
  "maxResults": 20
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the SerpApi key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- The key is sent in the request URL: do not log the URLs.
- Each run uses one SerpApi search from your plan.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `SerpAPI API key is required`
- **Cause:** `apiKey` is empty and the server has no `SERPAPI_API_KEY`.
- **Solution:** Set the key.

#### `SerpAPI error: Invalid API key` / no searches left
- **Cause:** Wrong key, or the monthly quota is used up.
- **Solution:** Check the key and the usage in the SerpApi dashboard.

#### `items` is empty
- **Cause:** No listing matches, or the search was too specific.
- **Solution:** Use fewer words, or another `domain`.

#### Fewer items than `maxResults`
- **Cause:** The node reads only the first results page.
- **Solution:** Use more precise keywords.

#### `price` is missing for some items
- **Cause:** Price ranges (several variants) have another format.
- **Solution:** Open `url` for the details.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
