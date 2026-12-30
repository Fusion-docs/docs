---
node_id: "supadata"
title: "Supadata"
description: "Get the transcript or the details of a YouTube, TikTok, Instagram or X video with the Supadata API."
category: "web-search-information"
subcategory: "video"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - supadata
  - transcript
  - youtube
  - tiktok
  - instagram
  - twitter
  - video
  - metadata
related_nodes:
  - manual-trigger
  - log
  - function
  - gmail
---

<!-- SECTION: header -->
# Supadata

> **Category:** Web Search & Information | **Subcategory:** Video | **Type:** Action Node

Get the text of what is said in a YouTube, TikTok, Instagram or X (Twitter) video, or the details of a post: title, author, views, likes, duration and tags. The node uses the [Supadata](https://supadata.ai) API and needs a Supadata API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Give the node the link of a video or a post. It returns the transcript as one text, or the details of the post, on the `success` output.

### Key Features

- **Four platforms:** YouTube, TikTok, Instagram and X (Twitter)
- **Existing or AI transcripts:** Use the captions of the video, or let Supadata write the transcript with AI when there are none
- **Long videos:** The node waits for the transcript of long videos, up to 5 minutes
- **Any other endpoint:** **Make an API Call** reaches every Supadata endpoint, such as web page scraping, with your key already added

### Use Cases

- Summarize a YouTube video with an AI node
- Save the transcript of each new video of a channel
- Track the views and likes of a list of posts
- Translate or subtitle a TikTok video

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API key: see [Get the API Key](#get-the-api-key).
2. Drag a **Manual Trigger**, a **Supadata** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **Supadata**, paste the key in **API Key** and keep **Operation** on `getTranscript`.
4. In **Video URL**, paste the link of a short YouTube video with captions, such as `https://www.youtube.com/watch?v=jNQXAC9IVRw`.
5. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the transcript in `content`.

### Get the API Key

1. Create a free account on [dash.supadata.ai](https://dash.supadata.ai). No credit card is needed.
2. Your API key is created during sign-up. Copy it from the dashboard.
3. Save it as a Fusion secret, and choose the secret in **API Key** with **Expression**.

The free plan gives 100 credits per month and 1 request per second. A transcript that already exists costs 1 credit, details cost 1 credit, and an AI transcript costs 2 credits per minute of video. See [Supadata pricing](https://supadata.ai/pricing).

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `getTranscript` | Get a Transcript | Returns the text of a video | Video URL, Language, Mode |
| `getMetadata` | Get Metadata | Returns the details of a post | Post URL |
| `makeApiCall` | Make an API Call | Calls any Supadata endpoint | URL, Method, Headers, Query String, Body |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your Supadata API key |
| Operation | `operation` | `string` | ✅ Yes | `getTranscript` | `getTranscript`, `getMetadata` or `makeApiCall` |
| Video URL | `videoUrl` | `string` | With `getTranscript` | — | Link to a YouTube, TikTok, Instagram or X video |
| Language | `lang` | `string` | — | — | Preferred language, as a 2-letter code such as `en`, `fr` or `ar`. When the video has no transcript in this language, the first available language is returned |
| Mode | `mode` | `string` | — | `auto` | `native`: only the captions of the video. `generate`: always write the transcript with AI. `auto`: the captions, else AI |
| Post URL | `postUrl` | `string` | With `getMetadata` | — | Link to a YouTube, TikTok, Instagram or X post |
| URL | `url` | `string` | With `makeApiCall` | — | Path after `https://api.supadata.ai`, such as `/v1/web/scrape` |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row. The API key is added for you |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row |
| Body | `body` | `string` | — | — | Request body, usually JSON. Not sent with `GET` |

The form only shows the fields of the selected operation.

### Supported Links

| Platform | Example |
|----------|---------|
| YouTube | `https://www.youtube.com/watch?v=jNQXAC9IVRw`, `https://youtu.be/jNQXAC9IVRw` |
| TikTok | `https://www.tiktok.com/@user/video/1234567890` |
| Instagram | `https://www.instagram.com/reel/ABC123/`, `https://www.instagram.com/share/ABC123` |
| X (Twitter) | `https://x.com/user/status/1234567890` |

The video must be public. Live streams, private videos and videos that need a login do not work.

An Instagram **Share** link (`instagram.com/share/...`) is opened first to find the post link, then sent to Supadata.

### Notes

- **Long videos:** For a long video, or with `generate`, Supadata needs time. The node waits up to 5 minutes. After that it stops with an error that gives the job ID: get the transcript later with **Make an API Call**, **URL** `/v1/transcript/<job id>`. Supadata keeps it for 1 hour.
- **AI transcripts cost more:** With `auto`, a video without captions is written with AI, at 2 credits per minute. Use `native` to pay 1 credit only.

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
| `success` | `object` | The transcript, the details, or the answer of the API call |
| `error` | `Error` | A missing field, a wrong key, a video without transcript, or no credits left |

### Output Structure

**`getTranscript`**

```json
{
  "lang": "en",
  "availableLangs": ["en", "es", "de", "ko"],
  "content": "Alright, so here we are, one of the elephants. The cool thing about these guys is that they have really, really, really long fronts..."
}
```

| Field | Description |
|-------|-------------|
| `lang` | Language of the transcript |
| `availableLangs` | Every language this video has a transcript in |
| `content` | The whole transcript as one text |

**`getMetadata`**

```json
{
  "platform": "youtube",
  "type": "video",
  "id": "jNQXAC9IVRw",
  "url": "https://www.youtube.com/watch?v=jNQXAC9IVRw",
  "title": "Me at the zoo",
  "description": "...",
  "author": { "displayName": "jawed" },
  "stats": { "views": "453065945", "likes": "20217160", "comments": null, "shares": null },
  "media": { "type": "video", "duration": 19, "thumbnailUrl": "https://i.ytimg.com/vi/jNQXAC9IVRw/hqdefault.jpg" },
  "tags": ["me at the zoo", "jawed karim", "first youtube video"],
  "createdAt": "2005-04-24T03:31:52.000Z",
  "additionalData": { "channelId": "UC4QobU6STFB0P71PMvOGN5A" }
}
```

| Field | Description |
|-------|-------------|
| `platform` | `youtube`, `tiktok`, `instagram` or `twitter` |
| `type` | `video`, `image`, `carousel` or `post` |
| `author` | The author: `displayName`, and when the platform gives them, `username`, `avatarUrl` and `verified` |
| `stats` | Views, likes, comments and shares. A value is `null` when the platform does not give it. Counts can come as text, such as `"453065945"`: convert them to numbers before you compare them |
| `media` | For a video: `duration` in seconds and `thumbnailUrl`. For an image: `url`. For a carousel: `items` |
| `createdAt` | Publication date |
| `additionalData` | Extra data that depends on the platform |

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "content-type": "application/json" },
  "body": { "organizationId": "...", "plan": "Free (100/mo)", "maxCredits": 100, "usedCredits": 6 }
}
```

`body` is the answer of Supadata, and `headers` its response headers.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Transcript in French

| Field | Value |
|-------|-------|
| Operation | `getTranscript` |
| Video URL | `https://www.youtube.com/watch?v=jNQXAC9IVRw` |
| Language | `fr` |
| Mode | `native` |

When the video has French captions, `lang` is `fr`. Otherwise, `lang` is the first available language, and `availableLangs` lists the others.

### Example: Views of a TikTok Video

| Field | Value |
|-------|-------|
| Operation | `getMetadata` |
| Post URL | `https://www.tiktok.com/@user/video/1234567890` |

Read the views in `stats.views` and the duration in `media.duration`.

### Example: Credits Left

| Field | Value |
|-------|-------|
| Operation | `makeApiCall` |
| URL | `/v1/me` |
| Method | `GET` |

`body.maxCredits` minus `body.usedCredits` gives the credits left this month. This call costs no credit.

### Example: Scrape a Web Page

| Field | Value |
|-------|-------|
| Operation | `makeApiCall` |
| URL | `/v1/web/scrape` |
| Method | `GET` |
| Query String | **Key** `url`, **Value** `https://supadata.ai` |

`body.content` holds the page as Markdown.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Get the transcript of a YouTube video
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **Supadata** | **API Key**: your key, **Operation** `getTranscript`, **Video URL**: the link of a YouTube video, **Mode** `auto` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `lang`, `availableLangs` and the transcript in `content`.

### Common Patterns

- **Summary of a video:** Supadata (`getTranscript`) → an AI node with `content` in the prompt → Gmail
- **New videos of a channel:** RSS or YouTube trigger → Supadata (`getTranscript`) → save the text in a sheet
- **Post report:** Cron → Supadata (`getMetadata`) for each link → save `stats` in a sheet

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The transcript is in another language

**Cause:** The video has no transcript in the language of **Language**.

**Solution:** Look at `availableLangs` to see the languages that exist. Choose one of them, or set **Mode** to `generate` to write it with AI.

#### The node takes a long time

**Cause:** The video is long, or the transcript is written with AI.

**Solution:** Wait. The node waits up to 5 minutes. For very long videos, see [Notes](#notes).

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Key** is empty | Paste your key. See [Get the API Key](#get-the-api-key) |
| `Supadata API Error: 401 unauthorized …` | The key is wrong or was deleted | Copy the key again from the Supadata dashboard |
| `'videoUrl' is required.`, `'postUrl' is required.` | The link is empty | Paste the link of the video or the post |
| `'videoUrl' must be a link …` | The text is not a link | Copy the whole link from the address bar or the **Share** button |
| `'videoUrl' is an Instagram share link that could not be opened …` | Instagram did not lead the share link to a post | Open the link in a browser and paste the post link, such as `https://www.instagram.com/reel/ABC123/` |
| `'lang' must be a 2-letter ISO 639-1 code …` | **Language** is not a 2-letter code | Type a code such as `en`, `fr` or `ar` |
| `Supadata API Error: 206 transcript-unavailable …` | The video has no captions, and **Mode** is `native` | Set **Mode** to `auto` or `generate` |
| `Supadata API Error: 404 not-found …` | The video does not exist, or it is private | Check the link, and that the video is public |
| `Supadata API Error: 403 forbidden …` | The video needs a login, or is age-restricted | Use a public video |
| `Supadata API Error: 400 invalid-request …` | A parameter is not accepted, such as a link of another site | Check the link and the fields |
| `Supadata API Error: 402 upgrade-required …` | The endpoint needs a paid plan | Upgrade your Supadata plan, or use another endpoint |
| `Supadata API Error: 429 limit-exceeded …` | Too many calls per second, or no credits left this month | The node already waits and tries again a few times. The free plan allows 1 call per second: run fewer Supadata nodes at the same time. When the credits are used up, wait for next month or upgrade |
| `Supadata transcript job … is still running after 300 s …` | The transcript was not ready after 5 minutes | Get it later with **Make an API Call**, see [Notes](#notes) |
| `'url' must be a path under https://api.supadata.ai …` | **URL** of **Make an API Call** points to another site | Type only the path, such as `/v1/web/scrape` |
| `Supadata network error: …` | The server running Fusion cannot reach Supadata | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Function](/docs/function) - Prepare the links or use the transcript
- [Gmail](/docs/gmail) - Send the transcript by email
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
