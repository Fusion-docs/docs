---
node_id: "reddit-api"
title: "Reddit API"
description: "Get posts from a Reddit subreddit using the Reddit API."
category: "Web Search & Information"
subcategory: "Social Media"
version: "1.0.0"
language: "en"
last_updated: "2026-12-24"
author: "Fusion Team"
tags:
  - reddit
  - social-media
  - posts
  - community
  - monitoring
  - api
related_nodes:
  - x-twitter
  - rss-feed
---

<!-- SECTION: header -->
# Reddit API

> **Category:** Web Search & Information | **Subcategory:** Social Media | **Type:** Action Node

Read the posts of a subreddit with the official Reddit API, using the credentials of a Reddit script application.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node reads the posts of one public subreddit through the official Reddit API. It signs in on its own with the client credentials of a Reddit application, so no browser login and no personal token are needed.

### Use Cases

- Watch what is said about a product or a brand in a community.
- Collect the posts of a technical subreddit and send a daily summary.
- Feed a classification or a sentiment step with fresh posts.

### How It Works

1. The node asks Reddit for an application token with the client id and the client secret.
2. It reads the listing of the subreddit with that token and the user agent.
3. The posts leave on the `success` handle; any refusal leaves on `error`.

Only public subreddits can be read this way. A private or quarantined community answers `403` even with valid credentials.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `subreddit` | `string` | Yes | — | Name of the subreddit, without the `r/`, for example `news` |
| `clientId` | `string` | Yes | — | Client id of your Reddit application |
| `clientSecret` | `string` | Yes | — | Client secret of the same application |
| `userAgent` | `string` | Yes | — | Identifier Reddit asks every client to send, for example `fusion-bot/1.0 by your_username` |

### Getting the credentials

Reddit closed self-service access in November 2025. A new application needs Reddit's approval under its [Responsible Builder Policy](https://support.reddithelp.com/hc/en-us/articles/42728983564564-Responsible-Builder-Policy), and a request can be refused. Without approval, the application page may send you back to the policy instead of showing a client id.

1. Read the policy and send an access request to Reddit.
2. Once approved, sign in on reddit.com and open **Preferences -> Apps** (`https://www.reddit.com/prefs/apps`).
3. Choose **create another app**, pick the **script** type and give it any redirect URI, for example `http://localhost`.
4. The id written under the application name is the `clientId`, and the field named **secret** is the `clientSecret`.

Keep the secret in the node, never in the example workflow of the repository.

### User agent

Reddit refuses the default user agent of most HTTP libraries. Write your own, in the form `app-name/version by reddit-username`. A request sent with a generic user agent is answered with `429` even when the credentials are valid.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node. The fields of the incoming item can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | The posts of the subreddit |
| `error` | `Error` | The request was refused, or a field is missing |

### Output Structure

The node signs in with the client credentials and reads the listing of the subreddit. Each post carries the usual Reddit fields: `title`, `author`, `permalink`, `url`, `score`, `num_comments` and `created_utc`.

Connect a **Log** node the first time to see the exact shape before using the fields in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Read a subreddit

```json
{
  "subreddit": "news",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "userAgent": "fusion-bot/1.0 by your_username"
}
```

### Subreddit chosen by the previous node

```json
{
  "subreddit": "{{input.topic}}",
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret",
  "userAgent": "fusion-bot/1.0 by your_username"
}
```

### Watch a subreddit every hour

Put a **Schedule** node in front of the node instead of the Manual Trigger, and a **Filter** node behind it to keep only the posts above a score.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read the posts of a subreddit and log them
```

The workflow is **Manual Trigger -> reddit-api -> Log**. Open it, fill the credentials on the node, then run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `401 Unauthorized`

The client id or the client secret is wrong, or the application was created with the wrong type. The node needs a **script** application; a *web app* returns a token that cannot read listings this way.

#### `403 Forbidden`

The subreddit is private, quarantined or banned, or the user agent is missing. Check the name without the `r/` first.

#### `404 Not Found`

The subreddit does not exist. Mind the spelling: Reddit names are case insensitive but exact.

#### `429 Too Many Requests`

Reddit limits the number of requests per minute for each client id. Space the runs out, and make sure the user agent is your own and not a default one.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [x-twitter](/docs/x-twitter)
- [rss-feed](/docs/rss-feed)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-24 | Initial documentation |

<!-- /SECTION: changelog -->
