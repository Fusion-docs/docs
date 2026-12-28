---
node_id: "google-fcm"
title: "Google FCM (Firebase Cloud Messaging)"
description: "Read the delivery data of the messages sent with Firebase Cloud Messaging."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - firebase
  - fcm
  - push-notifications
  - delivery
  - mobile
related_nodes:
  - google-firebase-rtdb
  - google-big-query-query
---

<!-- SECTION: header -->
# Google FCM (Firebase Cloud Messaging)

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Read how the push notifications of a mobile app were delivered, from Firebase Cloud Messaging.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node reads the delivery statistics of an app. It **does not send notifications**: its only operation lists delivery data.

### Use Cases

- Follow the delivery rate of the notifications of an app.
- Add the figures to a weekly report.
- Raise an alert when deliveries drop.

### How It Works

1. The node signs in to Google with the token.
2. It asks Firebase for the delivery data of the app named in `parent`.
3. The answer leaves on `success`; a refusal leaves on `error`.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Connection

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `clientId` | `string` | Yes | — | OAuth client id from Google Cloud Console |
| `clientSecret` | `string` | Yes | — | OAuth client secret of the same client |
| `redirectUri` | `string` | No | `http://localhost` | Redirect URI registered on the OAuth client |
| `refreshToken` | `string` | Yes\* | — | Refresh token; the node uses it to get a new access token |
| `accessToken` | `string` | No\* | — | Access token, to use instead of the refresh token |

> **A token is required, even though the form says otherwise.** The form shows `RefreshToken` and `AccessToken` as **(Optional)** because either one is enough, but the node does not work with both empty. The client id and the client secret identify the application; only the token gives access to a Google account. Fill `refreshToken`: an access token expires quickly.

### Getting the token

1. In Google Cloud Console, enable the API of this service and create an OAuth client.
2. In Fusion Automation, open **Google token helper** in the left menu. Register the redirect URI it shows on your OAuth client.
3. Enter the client id and the client secret, and select the scope **cloud-platform**.
4. Sign in with Google and copy the refresh token into the node.

Keep these values in the node. Never put them in an example workflow or in a repository.

### Operation

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `operation` | `select` | Yes | `listDeliveryData` | The only operation of the node |
| `parent` | `string` | No | — | The app to read |
| `deliveryDataFilters` | `object` | No | — | `pageSize` and `pageToken` |

### The `parent` field

The form shows it as optional, but it names the app to read, so fill it:

```text
projects/PROJECT_ID/androidApps/APP_ID
```

The app id is in **Firebase Console -> Project settings -> Your apps**. It looks like `1:1234567890:android:321abc456def7890`. The node also mentions `iosApps`, but the [FCM Data API](https://firebase.google.com/docs/reference/fcmdata/rest) of Google documents Android apps only.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Handle | Type | Description |
|--------|------|-------------|
| `input` | `any` | Anything that starts the node; its fields can be read with `{{input.field}}` |

### Outputs

| Handle | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Google for the chosen operation |
| `error` | `Error` | Google refused the call, or a field is missing |

### Output Structure

The answer holds the delivery data by day and by analytics label. When there are more pages, pass the page token of the answer in `pageToken`.

Connect a **Log** node the first time to see the exact fields before using them in the next nodes.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The connection fields are left out of these examples.

### Read the delivery data of an app

```json
{
  "operation": "listDeliveryData",
  "parent": "projects/my-project/androidApps/1:1234567890:android:321abc456def7890"
}
```

### Read a page of ten entries

```json
{
  "operation": "listDeliveryData",
  "parent": "{{input.app}}",
  "deliveryDataFilters": {
    "pageSize": 10
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Example

```fusion-workflow
src: example.workflow.json
title: Read the delivery data of an Android app
```

The workflow is **Manual Trigger -> Google FCM (Firebase Cloud Messaging) -> Log**. Open it, fill the connection fields of the node, run it and read the result in the Log node.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

#### `invalid_grant`

The refresh token has expired, was revoked, or was made with another OAuth client. Create a new one with **Google token helper**, using the same client id and client secret as the node.

#### `403` or `insufficient authentication scopes`

The token does not carry the scope this node needs. Create a new token and select the scope given in the configuration.

#### The API is not enabled

Enable the **Firebase Cloud Messaging Data API** in the Google Cloud project that holds the OAuth client, then wait a few minutes.

#### The answer is empty

The app has sent no message lately, or too few for Google to publish figures.

#### `404` or an invalid parent

Check the whole path: `projects/`, the project id, `androidApps/`, then the app id. The app id is not the package name.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [google-firebase-rtdb](/docs/google-firebase-rtdb)
- [google-big-query-query](/docs/google-big-query-query)

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial documentation |

<!-- /SECTION: changelog -->
