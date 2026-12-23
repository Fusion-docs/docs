---
node_id: "akhbarona"
title: "Akhbarona RSS Feed"
description: "Fetch the latest news articles from the Akhbarona Moroccan news portal RSS feed, optionally filtered by category."
category: "RSS"
subcategory: "Moroccan News"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - akhbarona
  - rss
  - news
  - morocco
  - media
  - arabic
related_nodes:
  - al-sabah
  - le-matin
  - hespress
  - le360
---

<!-- SECTION: overview -->
# Akhbarona RSS Feed

> **Category:** RSS &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Fetch the latest news articles published by **Akhbarona** (`https://www.akhbarona.com`), a Moroccan Arabic-language news portal, through its public RSS feed. The node can read the main feed or the feed of a single category, and returns each article as a clean JSON object (title, link, date, author, description, categories).

No API key is required.

### Use Cases

- **News monitoring:** Track Moroccan news on a topic and forward new articles to Slack, Teams or email.
- **Press review:** Build a daily digest of Akhbarona headlines alongside other Moroccan sources.
- **Content analysis:** Send article titles and descriptions to an LLM for summarization, translation or classification.
- **Archiving:** Store articles in a database or spreadsheet for later analysis.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `limit` | `number` | No | `10` | Maximum number of articles to fetch. |
| `category` | `string` | No | — | Feed category (e.g. `news`, `sports`, `politics`). Leave empty to read the main feed. |

### Feed URLs

| `category` | Feed URL |
|------------|----------|
| *(empty)* | `https://www.akhbarona.com/feed/index.1.rss` |
| `<category>` | `https://www.akhbarona.com/feed/<category>/index.1.rss` |

> The category value is the name used in the feed path (`https://www.akhbarona.com/feed/<category>/index.1.rss`).

### Authentication

No authentication is needed. The feed is public.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | Feed information and the list of articles. Contains `success: true`, or `success: false` with an `error` message. |
| `error` | `Error` | Emitted on uncaught runtime errors. |

> Fetch and parsing errors do **not** go to the `error` output: they are returned on `success` with `success: false`. Use an **If** node on `success` to branch on failures.

### Output Fields

| Field | Type | Description |
|-------|------|-------------|
| `success` | `boolean` | `true` when the feed was read. |
| `source` | `string` | Always `akhbarona`. |
| `feedTitle` | `string` | Title of the feed. |
| `feedDescription` | `string` | Description of the feed. |
| `feedLink` | `string` | Website link of the feed. |
| `articles` | `array` | Articles: `title`, `link`, `pubDate`, `author`, `description`, `categories`, `guid`. |
| `count` | `number` | Number of articles returned. |

### Output Examples

#### Successful Fetch

```json
{
  "success": true,
  "source": "akhbarona",
  "feedTitle": "أخبارنا المغربية",
  "feedDescription": "أخبار المغرب والعالم",
  "feedLink": "https://www.akhbarona.com",
  "articles": [
    {
      "title": "عنوان المقال",
      "link": "https://www.akhbarona.com/politic/123456.html",
      "pubDate": "Wed, 23 Dec 2026 08:30:00 +0000",
      "author": "أخبارنا",
      "description": "ملخص قصير للمقال...",
      "categories": [
        "سياسة"
      ],
      "guid": "https://www.akhbarona.com/politic/123456.html"
    }
  ],
  "count": 1
}
```

#### Fetch Error

```json
{
  "success": false,
  "error": "Failed to fetch RSS feed: 404 Not Found",
  "source": "akhbarona"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read the latest Akhbarona articles
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Akhbarona RSS Feed Node:** Downloads and parses the RSS feed.
3. **Log Node:** Displays the list of articles.

### Example Configuration

```json
{
  "limit": 5,
  "category": ""
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Failed to fetch RSS feed: 404 Not Found`
- **Cause:** The `category` does not exist on www.akhbarona.com.
- **Solution:** Check the category name, or leave `category` empty to use the main feed.

#### `Failed to fetch RSS feed: 403 Forbidden` / `5xx`
- **Cause:** The website is blocking the request or is temporarily unavailable.
- **Solution:** Retry later and avoid very frequent schedules.

#### `success: false` with a parsing error
- **Cause:** The URL returned something other than a valid RSS feed (e.g. an HTML error page).
- **Solution:** Open the feed URL in a browser to check that it returns RSS XML.

#### Fewer articles than `limit`
- **Cause:** The feed only exposes its most recent items.
- **Solution:** This is expected; run the workflow on a schedule to collect articles over time.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Al Sabah RSS Feed](/docs/al-sabah) - Al Sabah Moroccan news feed
- [Le Matin](/docs/le-matin) - Le Matin Moroccan news feed
- [Hespress](/docs/hespress) - Hespress Moroccan news feed
- [Le360](/docs/le360) - Le360 Moroccan news feed

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
