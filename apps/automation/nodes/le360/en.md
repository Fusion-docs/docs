---
node_id: "le360"
title: "Le360"
description: "Fetch the latest articles from the Moroccan news site Le360 in French, Arabic or English."
category: "Web Search & Information"
subcategory: "News"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - le360
  - news
  - morocco
  - rss
  - feed
  - media
related_nodes:
  - rss-feed
  - http-request
  - function
  - log
---

<!-- SECTION: header -->
# Le360

> **Category:** Web Search & Information | **Subcategory:** News | **Type:** Action Node

Fetch recent articles from [Le360](https://le360.ma/), a Moroccan news site, in French, Arabic or English. No account or API key is needed.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node downloads one feed per language and parses it into a JSON object:

```text
GET https://<language>.le360.ma/arc/outboundfeeds/sitemap/
```

`<language>` is `fr`, `ar` or `en`. The request carries a browser-like `User-Agent` and no credentials.

The parser reads RSS markup: the `<channel>` block and every `<item>` inside it. It returns the channel's title, link and dates, and one entry per article, cut down to `maxItems`.

### Key Features

- **Three editions:** French (`fr`), Arabic (`ar`) and English (`en`)
- **No authentication:** The feed is public
- **Item limit:** Keep only the first N articles
- **Clean text:** CDATA wrappers and XML entities (`&amp;`, `&#233;`…) are decoded

### Use Cases

- Build a Moroccan news digest for Slack or email
- Feed headlines into an LLM for summarisation or classification
- Monitor coverage of a topic by filtering titles downstream
- Store articles in a database for later analysis

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `language` | `enum` | ❌ No | `fr` | Edition to read: `fr`, `ar` or `en` |
| `maxItems` | `number` | ❌ No | `10` | Maximum number of articles to return |

### Item Limit

- The feed is downloaded in full, then trimmed to the first `maxItems` entries.
- `0` or an empty value falls back to **10**. There is no "unlimited" setting.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The incoming data is **not** read — the language and limit come from the parameters |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The parsed feed |
| `error` | `Error` | A download or parsing failure |

### Output Structure

| Field | Type | Description |
|-------|------|-------------|
| `title` | `string` | Channel title (only when present) |
| `link` | `string` | Channel link |
| `description` | `string` | Channel description |
| `language` | `string` | Channel language |
| `lastBuildDate` | `string` | When the feed was last built |
| `pubDate` | `string` | Feed publication date |
| `items` | `array` | The articles, at most `maxItems` |

Each entry in `items` may contain:

| Field | Type | Description |
|-------|------|-------------|
| `title` | `string` | Headline |
| `link` | `string` | Article URL |
| `description` | `string` | Summary |
| `pubDate` | `string` | Publication date, as written in the feed |
| `author` | `string` | Author |
| `guid` | `string` | Unique identifier |
| `category` | `string[]` | Categories, only when at least one exists |

Fields missing from the feed are left out rather than set to `null`.

```json
{
  "title": "Le360",
  "link": "https://fr.le360.ma",
  "language": "fr",
  "items": [
    {
      "title": "Headline of the article",
      "link": "https://fr.le360.ma/politique/...",
      "pubDate": "Tue, 22 Dec 2026 21:10:00 +0000",
      "category": ["Politique"]
    }
  ]
}
```

When the feed contains no `<item>` entries, `items` is an empty array.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Latest French Headlines

```json
{
  "language": "fr",
  "maxItems": 10
}
```

---

### Example: Five Arabic Articles

```json
{
  "language": "ar",
  "maxItems": 5
}
```

---

### Example: Keep Only Titles and Links

Add a **Function** node after this one:

```javascript
input.items.map(item => ({ title: item.title, link: item.link }))
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Sample Workflow

```fusion-workflow
src: example.workflow.json
title: Fetch Le360 news
```

### Common Patterns

- **Morning digest:** Schedule → Le360 → Function (format) → Email
- **Summaries:** Le360 → LLM (summarise headlines) → Slack
- **Archive:** Schedule → Le360 → Database (insert new links)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `items` is empty

**Cause:** The document returned by Le360 contains no `<channel>` / `<item>` entries for the selected edition.

**Solution:** Open `https://<language>.le360.ma/arc/outboundfeeds/sitemap/` in a browser to see what the feed currently returns, and try another edition.

#### `Le360 feed parsing failed: Failed to fetch RSS feed: <status> <text>`

**Cause:** Le360 returned an error status — the site may be down or blocking the request.

**Solution:** Open the URL in a browser to check it, then retry later.

#### `Le360 feed parsing failed: fetch failed`

**Cause:** A network error: DNS failure, no outbound internet, or a timeout.

**Solution:** Check the runner can reach `le360.ma`.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Failed to fetch RSS feed: <status>` | Le360 returned an error | Retry later |
| `fetch failed` | Network problem | Check connectivity |
| Empty `items` | The feed returned no `<item>` entries | Check the feed URL in a browser |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [RSS Feed](/docs/rss-feed) - Read any standard RSS feed
- [HTTP Request](/docs/http-request) - Call other news sources or APIs
- [Function](/docs/function) - Reshape or filter the articles
- [Log](/docs/log) - Inspect the parsed feed

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
