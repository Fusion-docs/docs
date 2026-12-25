---
node_id: "nasa-apod"
title: "NASA APOD"
description: "Get NASA's Astronomy Picture of the Day (APOD) for today or a given date: title, explanation, image or video link and credit."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - nasa
  - astronomy
  - images
  - apod
related_nodes:
  - nasa-media-search
  - image-search
  - http-request
---

<!-- SECTION: overview -->
# NASA APOD

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Get NASA's **Astronomy Picture of the Day** (APOD): each day since 1995, an image or video of space with an explanation written by an astronomer. The node returns the title, explanation, image links and credit for **today** or a **given date**.

### Use Cases

- **Daily posts:** Share the picture of the day on Slack, Teams or social media every morning.
- **Education:** Send a space picture with its explanation to students.
- **Content:** Add an astronomy section to a newsletter.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `api_key` | `string` | Yes | NASA API key. Get one for free at **api.nasa.gov** (sign up with an email). For quick tests you can use `DEMO_KEY`, which has very low limits. |

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `date` | `string` | No | today | Date of the picture, `YYYY-MM-DD`, from `1995-06-16` to today. |
| `hd` | `boolean` | No | `false` | Ask for the HD link. The API returns `hdurl` for images anyway. |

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
| `success` | `object` | `success`, `date`, `title`, `explanation`, `url`, `hdurl`, `media_type`, `service_version`, `copyright`, `note`. |
| `error` | `Error` | `NASA APOD lookup failed: NASA API error: <status>`, e.g. `400` (bad date), `403` (bad key), `429` (too many requests). |

- `media_type` is `image` or `video`. For videos, `url` is often a YouTube or Vimeo link and `hdurl` is `null`.
- `copyright` is `null` for NASA public domain images; otherwise, credit the author when you publish the picture.

### Output Example

```json
{
  "success": true,
  "date": "2026-12-20",
  "title": "The Winter Solstice Sky",
  "explanation": "On the longest night of the year in the northern hemisphere, ...",
  "url": "https://apod.nasa.gov/apod/image/2612/solstice_1024.jpg",
  "hdurl": "https://apod.nasa.gov/apod/image/2612/solstice_4096.jpg",
  "media_type": "image",
  "service_version": "v1",
  "copyright": "Jane Doe",
  "note": "Returns the Astronomy Picture of the Day with image/video URL"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the Astronomy Picture of the Day
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **NASA APOD Node:** Gets the picture of the day.
3. **Log Node:** Displays the result.

### Example Configurations

#### Today's picture

```json
{
  "api_key": "{{ secrets.NASA_API_KEY }}"
}
```

#### A given date

```json
{
  "api_key": "{{ secrets.NASA_API_KEY }}",
  "date": "2026-01-15",
  "hd": true
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault.

- The key is sent in the request URL: do not log the URLs.
- Respect the `copyright` field: some APOD images belong to their authors and are not public domain.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `NASA API error: 403`
- **Cause:** Wrong or missing API key.
- **Solution:** Use the key received by email from api.nasa.gov.

#### `NASA API error: 429`
- **Cause:** Rate limit reached (`DEMO_KEY` is very limited; a personal key allows about 1,000 requests per hour).
- **Solution:** Use your own key, and avoid calling the node in loops.

#### `NASA API error: 400`
- **Cause:** `date` is in the future, before `1995-06-16`, or not in `YYYY-MM-DD` format.
- **Solution:** Fix the date.

#### No image to display
- **Cause:** The picture of the day is a video (`media_type: video`).
- **Solution:** Check `media_type`, and show `url` as a link for videos.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
