---
node_id: "google-chat-get-space"
title: "Google Chat - Get Space"
description: "Read the details of one Google Chat space: name, type, history and link."
category: "Communication & Messaging"
subcategory: "Chat & Collaboration"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-chat
  - space
  - read
related_nodes:
  - google-chat-list-spaces
  - google-chat-get-members
  - google-chat-create-message
  - function
---

<!-- SECTION: header -->
# Google Chat - Get Space

> **Category:** Communication & Messaging | **Subcategory:** Chat & Collaboration | **Type:** Action Node

Read the details of a space of [Google Chat](https://chat.google.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node reads one space of Google Chat: its display name, its type, its settings and its link.

### How the Node Works

1. The node signs in to Google with your account or with your Chat app.
2. It asks Google for the space of **Name**. You can write `spaces/AAAAxyz` or only `AAAAxyz`.
3. The node gives the space on the `success` output.
4. When the space does not exist, or you are not in it, the node sends the reason to the `error` output.

### Key Features

- **Details of a space:** Display name, type, history, creation date and link
- **Short names:** `AAAAxyz` works as well as `spaces/AAAAxyz`
- **Two ways to sign in:** As you, or as a Chat app

### Use Cases

- Show the display name of a space in a report
- Check the type of a conversation before you post
- Get the link of a space to send it by email

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Get Space** node of Google Chat and a **Log** node to the canvas, and connect them in this order.
2. Open **Get Space**. Fill in the sign-in fields (see below), then type your space in **Name**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the space.

### Before You Start

- **A Google Workspace account.** The Google Chat API works with a Business or Enterprise Google Workspace account that has Google Chat. A personal Gmail account is not enough.
- **A Google Cloud project** with the **Google Chat API** turned on: in the [Google Cloud Console](https://console.cloud.google.com), open **APIs & Services → Library**, search **Google Chat API**, and click **Enable**.
- **A Chat app** (needed only with a Chat app: with your own account, this node only reads, so the Chat app is not needed): open the Google Chat API, then its **Configuration** tab. Fill in **App name** (up to 25 characters), **Avatar URL** (an `https` link to a PNG or JPEG picture, 256 × 256 is best) and **Description** (up to 40 characters), then save.

### Choose How to Sign In

The node signs in to Google in one of two ways. Fill in the fields of **one** of them.

| | Your Google account | A Chat app |
|--|---------------------|------------|
| Fields to fill in | **Client ID**, **Client Secret**, **Refresh Token** | **Service Account Key** |
| The node acts as | You | The Chat app |
| Spaces it can read | The spaces where you are a member | The spaces where the Chat app is added |

When **Service Account Key** is filled in, the node uses it, and does not look at the other fields.

### Connect Your Google Account

1. In the Google Cloud Console, open **APIs & Services → OAuth consent screen** and set it up. While its status is `Testing`, add your own Google address to the **test users**.
2. Open **APIs & Services → Credentials**, click **Create credentials → OAuth client ID**, and choose **Web application**. In **Authorized redirect URIs**, add `https://developers.google.com/oauthplayground`. Copy the **client ID** and the **client secret**.
3. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground). Click the gear icon at the top right, turn on **Use your own OAuth credentials**, and paste the client ID and the client secret.
4. In **Step 1**, type the scope `https://www.googleapis.com/auth/chat.spaces.readonly` in the box, click **Authorize APIs**, and sign in with your Google Workspace account.
5. In **Step 2**, click **Exchange authorization code for tokens**, then copy the **Refresh token**.
6. Save the three values in the Fusion **Secrets**, and use them in **Client ID**, **Client Secret** and **Refresh Token**.

While the consent screen is in `Testing`, Google stops the refresh token after 7 days: create a new one, or publish the app. The node uses the refresh token to get a new access token at each run, so you do not need **Access Token**.

### Use a Chat App

1. In the Google Cloud Console, open **IAM & Admin → Service Accounts**, and click **Create service account**. Give it a name, and click **Done**.
2. Open the service account, then the **Keys** tab. Click **Add key → Create new key**, choose **JSON**, and click **Create**. A JSON file downloads.
3. In the **Configuration** tab of the Google Chat API, in **Visibility**, make the app available to you, or to the people who will add it to the spaces.
4. In Google Chat, open the space, click its name, then **Apps & integrations → Add apps**, and add your Chat app.
5. Paste the whole content of the JSON file in **Service Account Key**, without changes.

Keep the JSON file secret: anyone who has it can act as your Chat app.

### Find the Name of a Space

A space name looks like `spaces/AAAAxyz`. To find it:

- Open the space in Google Chat in your browser. The address ends with the space ID: in `https://mail.google.com/mail/u/0/#chat/space/AAAAxyz`, the ID is `AAAAxyz`, and the name is `spaces/AAAAxyz`.
- Or run [List Spaces](/docs/google-chat-list-spaces): the `name` of each space is in its result.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Client ID | `clientId` | `string` | With your account | — | The OAuth client ID |
| Client Secret | `clientSecret` | `string` | With your account | — | The OAuth client secret |
| Refresh Token | `refreshToken` | `string` | With your account | — | The refresh token of your Google account |
| Access Token | `accessToken` | `string` | ❌ No | — | A token that works for about one hour. Not needed with a refresh token |
| Service Account Key | `serviceAccountKey` | `object` | With a Chat app | — | The content of the JSON key of the service account |
| Name | `name` | `string` | ✅ Yes | — | The space: `spaces/AAAAxyz`, or only `AAAAxyz` |

### Use a Value from a Previous Step

Each field can take a fixed value, or a value from a previous node. Click **Expression** next to the field, and point to the value in the form `outputs.<node label>.success.<field>`. For example, after a **List Spaces** node: `outputs.List Spaces.success.firstSpaceName`.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The node does not read the data it receives: it uses the fields. To use a value of a previous step in a field, see [Use a Value from a Previous Step](#use-a-value-from-a-previous-step) |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The space |
| `error` | `Error` | The space was not found, or Google refused the request |

### Output Structure

```json
{
  "name": "spaces/AAAAxyz",
  "displayName": "Sales team",
  "spaceType": "SPACE",
  "spaceThreadingState": "THREADED_MESSAGES",
  "spaceHistoryState": "HISTORY_ON",
  "createTime": "2026-03-10T08:00:00.123456Z",
  "spaceUri": "https://chat.google.com/room/AAAAxyz"
}
```

| `spaceType` | Meaning |
|-------------|---------|
| `SPACE` | A space with a name |
| `GROUP_CHAT` | A conversation of three people or more, without a name |
| `DIRECT_MESSAGE` | A conversation of two people, or of a person and an app |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Read a Space

| Field | Value |
|-------|-------|
| Name | `spaces/AAAAxyz` |

---

### Example: Keep a Name to Show

Add a **Function** node after **Get Space**:

```javascript
return {
  space: input.name,
  title: input.displayName || "Private conversation",
};
```

Result: `{ "space": "spaces/AAAAxyz", "title": "Sales team" }`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read a Google Chat space
```

Fill in your own keys and your space, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the name to show, and the **Log** node shows it.

### Common Patterns

- **Check before sending:** Get Space → Create Message
- **Name of each space:** List Spaces → Loop → Get Space

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `displayName` is empty

**Cause:** The conversation is a direct message or a group chat: they have no name.

**Solution:** Check `spaceType`, and show another text when it is not `SPACE`.

#### The sign-in stops working after a week

**Cause:** The OAuth consent screen is in `Testing`, so Google stops the refresh token after 7 days.

**Solution:** Create a new refresh token, or publish the OAuth consent screen.

#### It works with your account, but not with the Chat app

**Cause:** The Chat app is not a member of the space.

**Solution:** Add the Chat app to the space: see [Use a Chat App](#use-a-chat-app).

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Google Chat spaces.get failed` | Google refused the request | Read the end of the message, and find it in this table |
| `No access, refresh token, API key or refresh handler callback is set` | No sign-in field is filled in | Fill in **Client ID**, **Client Secret** and **Refresh Token**, or **Service Account Key** |
| `invalid_client` | **Client ID** or **Client Secret** is wrong | Copy them again from **APIs & Services → Credentials** |
| `invalid_grant` | The refresh token expired, or it was made with another client | Create a new refresh token with the same client |
| `Request had invalid authentication credentials` | The access token is wrong or expired | Fill in **Refresh Token**, and leave **Access Token** empty |
| `DECODER routines::unsupported` | The private key in **Service Account Key** is damaged | Paste the content of the JSON file again, without changes |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [List Spaces](/docs/google-chat-list-spaces) - Find the name of a space
- [List Members](/docs/google-chat-get-members) - List the members of a space
- [Create Message](/docs/google-chat-create-message) - Send a message
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
