---
node_id: "bluesky"
title: "Bluesky"
description: "Post on Bluesky (with images, link cards, quotes and replies), like, repost and follow, and read profiles, feeds, searches and notifications."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-31"
author: "Fusion Team"
tags:
  - bluesky
  - social-media
  - atproto
  - posts
related_nodes:
  - bluesky-trigger
  - x-twitter
  - reddit-api
---

<!-- SECTION: overview -->
# Bluesky

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Work with **Bluesky**, the open social network, from a workflow: publish posts with images, a link card or a quoted post, reply, like, repost and follow, and read profiles, feeds, searches and notifications. Links, #hashtags and @mentions in your text become clickable automatically. Pick an **Operation**; only the fields of that operation are shown.

### Use Cases

- **Auto-posting:** Publish a post when a blog article, a product or a video goes live, with its link card or picture.
- **Community replies:** Reply to or like the posts that mention your account.
- **Monitoring:** Search recent posts about your brand or a hashtag and send them to a spreadsheet or a chat.
- **Audience:** Read your followers or a profile's numbers for a report.

### Operations

| Operation | Bluesky method | What it does |
|-----------|----------------|--------------|
| `createPost` | `com.atproto.repo.createRecord` | Publishes a post, with images, a link card or a quote. |
| `replyToPost` | `com.atproto.repo.createRecord` | Replies to a post, in the right thread. |
| `deletePost` | `com.atproto.repo.deleteRecord` | Deletes one of your posts. |
| `getPost` | `app.bsky.feed.getPostThread` | A post with its replies. |
| `likePost`, `unlikePost` | `createRecord`, `deleteRecord` | Likes a post, or removes your like. |
| `repostPost`, `unrepostPost` | `createRecord`, `deleteRecord` | Reposts a post, or removes your repost. |
| `followUser`, `unfollowUser` | `createRecord`, `deleteRecord` | Follows an account, or stops following it. |
| `getProfile` | `app.bsky.actor.getProfile` | A profile, with its numbers of followers, follows and posts. |
| `getAuthorFeed` | `app.bsky.feed.getAuthorFeed` | The posts of an account. |
| `getTimeline` | `app.bsky.feed.getTimeline` | Your home timeline. |
| `searchPosts` | `app.bsky.feed.searchPosts` | Posts matching a search. |
| `searchUsers` | `app.bsky.actor.searchActors` | Accounts matching a search. |
| `getFollowers`, `getFollows` | `app.bsky.graph.getFollowers`, `getFollows` | The followers or follows of an account. |
| `listNotifications` | `app.bsky.notification.listNotifications` | Your notifications. |
| `apiRequest` | any | Any other Bluesky (XRPC) method, e.g. `app.bsky.feed.getLikes`. |

Liking, reposting or following twice keeps the existing like, repost or follow (`created: false`) instead of making a second one.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `identifier` | `string` | Yes | The account's handle (`alice.bsky.social`) or its email address. |
| `appPassword` | `string` | Yes | An app password, not the account password. |
| `serviceUrl` | `string` | No | The account's server. Leave empty for `https://bsky.social`; set it only for a self-hosted server (PDS). |

To get an app password: in Bluesky, open **Settings → Privacy and security → App passwords → Add App Password**. Leave **Allow access to your direct messages** unticked unless an `apiRequest` needs it.

The node opens a session once and refreshes it, instead of logging in at every run: Bluesky limits how often you can log in.

### Parameters

| Parameter | Type | Operations | Default | Description |
|-----------|------|------------|---------|-------------|
| `operation` | `enum` | all | `createPost` | One of the operations above. |
| `text` | `string` | createPost, replyToPost | | Text of the post, up to 300 characters. |
| `post` | `string` | replyToPost, deletePost, getPost, like/unlike, repost/unrepost | | The post: its `bsky.app` link, or its AT URI (`at://did:plc:.../app.bsky.feed.post/...`). |
| `quotePost` | `string` | createPost, replyToPost | | A post to quote (link or AT URI). Can be combined with images or a link card. |
| `images` | `object[]` | createPost, replyToPost | | Up to 4 images, each `{"url": "https://...", "alt": "..."}` or `{"data": "<base64>", "mimeType": "image/png", "alt": "..."}`. At most 2 MB each. |
| `linkUrl` | `string` | createPost, replyToPost | | Shows a link card under the post. Not with images. |
| `linkTitle`, `linkDescription` | `string` | createPost, replyToPost | | Title and text of the link card. |
| `languages` | `string` | createPost, replyToPost | | Up to 3 language codes, e.g. `en, fr`. |
| `detectRichText` | `boolean` | createPost, replyToPost | `true` | On: links, #hashtags and @handles become clickable. Off: plain text. |
| `actor` | `string` | follow/unfollow, getProfile, getAuthorFeed, getFollowers, getFollows | | An account, by handle or DID. Required to follow or unfollow; otherwise empty means your own account. |
| `feedFilter` | `enum` | getAuthorFeed | `posts_with_replies` | `posts_with_replies`, `posts_no_replies`, `posts_with_media` or `posts_and_author_threads`. |
| `query` | `string` | searchPosts, searchUsers | | What to search for. For posts, Bluesky's syntax works: `"exact phrase"`, `from:alice.bsky.social`, `#tag`. |
| `sort` | `enum` | searchPosts | `latest` | `latest` or `top`. |
| `author` | `string` | searchPosts | | Only posts by this account. |
| `since`, `until` | `string` | searchPosts | | Date range, as `YYYY-MM-DD` or ISO 8601 with a time zone. |
| `language` | `string` | searchPosts | | Only posts in this language, e.g. `en`. |
| `reasons` | `string` | listNotifications | | Only these kinds, separated by commas: `like`, `repost`, `follow`, `mention`, `reply`, `quote`. |
| `threadDepth` | `number` | getPost | `6` | Levels of replies to include, from 0 to 1000. |
| `limit` | `number` | list operations | `25` | Items to return, from 1 to 100. |
| `cursor` | `string` | list operations | | For the next page: the `cursor` of the previous run. |
| `method` | `enum` | apiRequest | `GET` | `GET` for a query (read), `POST` for a procedure (write). |
| `nsid` | `string` | apiRequest | | Name of the method, e.g. `app.bsky.feed.getLikes` (see docs.bsky.app). |
| `params` | `object` | apiRequest | | Query parameters, e.g. `{"uri": "at://...", "limit": 50}`. |
| `body` | `object` | apiRequest | | JSON body of a `POST`. |
| `timeoutMs` | `number` | all | `30000` | Maximum time to wait for Bluesky, from 1000 to 300000 ms. |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Any data. Use it in the fields with expressions, e.g. `{{ input.title }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result described below, or Bluesky's answer. |
| `error` | `object` | The error, as `{ name, message, status }` (`status` is the HTTP status from Bluesky, when there is one). |

### Output Examples

#### createPost, replyToPost

```json
{
  "uri": "at://did:plc:z72i7hdynmk6r22z27h6tvur/app.bsky.feed.post/3lh5example2k",
  "cid": "bafyreib2rxk3rh6kzwq...",
  "url": "https://bsky.app/profile/alice.bsky.social/post/3lh5example2k"
}
```

#### List operations

```json
{
  "posts": [{ "uri": "at://did:plc:.../app.bsky.feed.post/3lh5...", "author": { "handle": "bob.bsky.social" }, "record": { "text": "Hello" } }],
  "count": 1,
  "cursor": "1735632000000::bafyrei..."
}
```

The list key is `feed`, `posts`, `actors`, `followers`, `follows` or `notifications`. Put `cursor` in the next run's `cursor` to read the next page; it is `null` on the last page.

#### Other operations

- `deletePost`: `{ "uri", "deleted": true }`.
- `likePost`, `repostPost`: `{ "uri", "postUri", "created" }`. `uri` is the like or repost; `created` is `false` when it already existed.
- `unlikePost`, `unrepostPost`: `{ "postUri", "removed" }`.
- `followUser`: `{ "uri", "did", "created" }`; `unfollowUser`: `{ "did", "removed" }`.
- `getPost`, `getProfile` and `apiRequest` return Bluesky's answer as it is.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Publish a post on Bluesky
```

### How it flows

1. **Run:** Starts the workflow by hand.
2. **Bluesky:** Publishes the post.
3. **Log Node:** Displays the post's link.

### Example Configurations

#### Post with a link card

```json
{
  "identifier": "acme.bsky.social",
  "appPassword": "{{ secrets.BLUESKY_APP_PASSWORD }}",
  "operation": "createPost",
  "text": "New on the blog: {{ input.title }} #automation",
  "linkUrl": "{{ input.url }}",
  "linkTitle": "{{ input.title }}",
  "languages": "en"
}
```

#### Post with an image

```json
{
  "identifier": "acme.bsky.social",
  "appPassword": "{{ secrets.BLUESKY_APP_PASSWORD }}",
  "operation": "createPost",
  "text": "Our new release is out!",
  "images": [{ "url": "https://acme.com/release.png", "alt": "Screenshot of the new dashboard" }]
}
```

#### Recent posts about a hashtag

```json
{
  "identifier": "acme.bsky.social",
  "appPassword": "{{ secrets.BLUESKY_APP_PASSWORD }}",
  "operation": "searchPosts",
  "query": "#fusionai",
  "sort": "latest",
  "limit": 50
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the app password in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows. Never use the account password: an app password can be revoked on its own, and cannot change the account's settings.

- The node calls the service you chose (default `https://bsky.social`) and the account's own server named by Bluesky, always in HTTPS, and never follows a redirect.
- Post links, handles and method names are checked before the request is built.
- The app password and the session tokens are never logged and are replaced by `[REDACTED]` if they show up in an error.
- Image URLs must be `https://`, and images over 2 MB are refused before upload.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `Bluesky error [401 ...]: Invalid identifier or password ...`
- **Cause:** The handle or app password is wrong, or the app password was revoked.
- **Solution:** Check the handle, create a new app password, and check `serviceUrl` if the account is on a self-hosted server.

#### `Bluesky error [401 AuthFactorTokenRequired]: ...`
- **Cause:** The account password was used, and the account asks for a code by email at login.
- **Solution:** Use an app password instead.

#### `Bluesky error [429 RateLimitExceeded]: ...`
- **Cause:** Bluesky's rate limit was reached; logins are limited the most.
- **Solution:** Wait a few minutes, and space out the runs.

#### `Bluesky error: text is ... characters; Bluesky allows 300.`
- **Cause:** The post is too long.
- **Solution:** Shorten the text, or split it into a post and replies with `replyToPost`.

#### `Bluesky error: a post cannot have both images and a link card; choose one.`
- **Cause:** `images` and `linkUrl` were both given.
- **Solution:** Keep one of them. A quoted post can be combined with either.

#### `Bluesky error: only your own posts can be deleted.`
- **Cause:** The post belongs to another account.
- **Solution:** Use the link of one of your posts.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-31 | Initial documentation |

<!-- /SECTION: changelog -->
