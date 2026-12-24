---
node_id: "jikan"
title: "Jikan (MyAnimeList)"
description: "Search anime on MyAnimeList through the free Jikan API: titles, episodes, score, rank, studios, genres, synopsis and images."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - anime
  - myanimelist
  - jikan
  - search
related_nodes:
  - http-request
---

<!-- SECTION: overview -->
# Jikan (MyAnimeList)

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Search **anime** by name on **MyAnimeList** through **Jikan**, a free and unofficial MyAnimeList API. For each result the node returns the titles, type, episodes, airing dates, score, rank, popularity, studios, genres, synopsis, images and trailer. No account or key is needed.

> **Warning:** the public Jikan API (`api.jikan.moe`) was **shut down on 1 October 2026** and no longer accepts connections. Until the node is moved to another Jikan-compatible server, every run fails with `fetch failed`.

### Use Cases

- **Chatbots and Discord bots:** Answer "tell me about this anime" with real data.
- **Content:** Build recommendation lists or newsletters with scores, images and synopses.
- **Catalogues:** Fill a database or a sheet with anime details.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

None.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `query` | `string` | Yes | — | Anime name or keywords, e.g. `frieren`. |
| `limit` | `number` | No | `10` | Number of results, 1 to 25. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use an upstream value in `query` through an expression, e.g. `{{ input.title }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `success`, `query`, `results` (the anime), `pagination` and `total_results` (number of results in this answer). |
| `error` | `Error` | `Jikan search failed: <reason>`, e.g. `Search query cannot be empty` or `Jikan API error (429): ...`. |

Main fields of each item in `results`:

| Field | Description |
|-------|-------------|
| `mal_id` / `url` | MyAnimeList ID and page. |
| `title` / `title_english` / `title_japanese` | Titles. |
| `type` / `source` / `episodes` / `duration` | Format (`TV`, `Movie`…), original source, episode count, episode length. |
| `status` / `airing` / `aired` / `season` / `year` / `broadcast` | Airing information. |
| `score` / `scored_by` / `rank` / `popularity` / `members` / `favorites` | MyAnimeList statistics. |
| `rating` | Age rating, e.g. `PG-13 - Teens 13 or older`. |
| `synopsis` / `background` | Description texts. |
| `images` / `trailer` | Poster images (JPG, WebP) and YouTube trailer. |
| `studios` / `producers` / `licensors` | Companies (`mal_id`, `name`). |
| `genres` / `explicit_genres` / `themes` / `demographics` | Categories. |

Values that MyAnimeList does not know are `null`.

### Output Example

Search for `frieren` with `limit: 1` (values shortened):

```json
{
  "success": true,
  "query": "frieren",
  "results": [
    {
      "mal_id": 52991,
      "url": "https://myanimelist.net/anime/52991/Sousou_no_Frieren",
      "images": {
        "jpg": {
          "image_url": "https://cdn.myanimelist.net/images/anime/1015/138006.jpg"
        },
        "webp": {
          "image_url": "https://cdn.myanimelist.net/images/anime/1015/138006.webp"
        }
      },
      "trailer": {
        "youtube_id": "qgQIUh6qHqA",
        "url": "https://www.youtube.com/watch?v=qgQIUh6qHqA"
      },
      "title": "Sousou no Frieren",
      "title_english": "Frieren: Beyond Journey's End",
      "title_japanese": "葬送のフリーレン",
      "type": "TV",
      "source": "Manga",
      "episodes": 28,
      "status": "Finished Airing",
      "airing": false,
      "aired": {
        "from": "2023-09-29T00:00:00+00:00",
        "to": "2024-03-22T00:00:00+00:00",
        "string": "Sep 29, 2023 to Mar 22, 2024"
      },
      "duration": "24 min per ep",
      "rating": "PG-13 - Teens 13 or older",
      "score": 9.3,
      "scored_by": 650000,
      "rank": 1,
      "popularity": 150,
      "members": 1200000,
      "favorites": 70000,
      "synopsis": "During their decade-long quest to defeat the Demon King, ...",
      "background": null,
      "season": "fall",
      "year": 2023,
      "broadcast": {
        "day": "Fridays",
        "time": "23:00",
        "timezone": "Asia/Tokyo"
      },
      "producers": [
        {
          "mal_id": 17,
          "type": "anime",
          "name": "Aniplex"
        }
      ],
      "licensors": [
        {
          "mal_id": 1468,
          "type": "anime",
          "name": "Crunchyroll"
        }
      ],
      "studios": [
        {
          "mal_id": 11,
          "type": "anime",
          "name": "Madhouse"
        }
      ],
      "genres": [
        {
          "mal_id": 2,
          "type": "anime",
          "name": "Adventure"
        },
        {
          "mal_id": 8,
          "type": "anime",
          "name": "Drama"
        },
        {
          "mal_id": 10,
          "type": "anime",
          "name": "Fantasy"
        }
      ],
      "explicit_genres": [],
      "themes": [],
      "demographics": [
        {
          "mal_id": 27,
          "type": "anime",
          "name": "Shounen"
        }
      ]
    }
  ],
  "pagination": {
    "last_visible_page": 3,
    "has_next_page": true,
    "current_page": 1,
    "items": {
      "count": 1,
      "total": 3,
      "per_page": 1
    }
  },
  "total_results": 1
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Search an anime
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Jikan Node:** Searches the anime.
3. **Log Node:** Displays the results.

### Example Configurations

#### Top 5 matches for a name

```json
{
  "query": "one piece",
  "limit": 5
}
```

#### Name sent by the previous node

```json
{
  "query": "{{ input.title }}",
  "limit": 1
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

- The node sends only the search text and needs no credentials.
- Results are **not filtered for adult content**: searches can return titles rated `Rx - Hentai`. Check `rating` before showing results to a general audience.
- Jikan is unofficial; MyAnimeList data and images belong to their owners.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Jikan search failed: fetch failed`
- **Cause:** The public Jikan API (`api.jikan.moe`) was shut down on 1 October 2026; the server no longer answers.
- **Solution:** The node must be updated to use another Jikan-compatible server (e.g. a self-hosted Jikan instance).

#### `Search query cannot be empty`
- **Cause:** `query` is empty or only spaces.
- **Solution:** Set a search text.

#### `Jikan API error (429)`
- **Cause:** Rate limit reached (3 requests per second, 60 per minute).
- **Solution:** Slow down the workflow, e.g. with a Delay node in loops.

#### `Jikan API error (500/503)`
- **Cause:** Jikan or MyAnimeList is temporarily unavailable.
- **Solution:** Retry later.

#### `results` is empty
- **Cause:** No anime matches the text.
- **Solution:** Try the Japanese title (e.g. `Shingeki no Kyojin`) or fewer words.

#### Only the first results are returned
- **Cause:** The node reads only the first page (25 results at most).
- **Solution:** Use more precise keywords.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation: anime search, result fields, example workflow; public Jikan API shutdown notice |

<!-- /SECTION: changelog -->
