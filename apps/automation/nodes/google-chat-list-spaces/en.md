---
node_id: "google-chat-list-spaces"
title: "Google Chat - List Spaces"
description: "List the Google Chat spaces, group chats and direct messages of your account or of your Chat app."
category: "Communication & Messaging"
subcategory: "Chat & Collaboration"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-chat
  - spaces
  - list
related_nodes:
  - google-chat-get-space
  - google-chat-create-message
  - google-chat-get-members
  - loop
---

<!-- SECTION: header -->
# Google Chat - List Spaces

> **Category:** Communication & Messaging | **Subcategory:** Chat & Collaboration | **Type:** Action Node

List the spaces and the conversations of [Google Chat](https://chat.google.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node lists the conversations of Google Chat where you, or your Chat app, are a member: the spaces, the group chats and the direct messages. Long lists come in pages.

### How the Node Works

1. The node signs in to Google with your account or with your Chat app.
2. It asks Google for the spaces where this account is a member, **Page Size** at a time.
3. The node gives the list on the `success` output, with the name of the first space in `firstSpaceName`.
4. When there are more spaces, the result has a `nextPageToken`. Give it to **Page Token** in a next run to get the next page.

### Key Features

- **All conversations:** Spaces, group chats and direct messages
- **Pages:** Up to 1,000 spaces in one result
- **First space:** `firstSpaceName`, ready for the next node
- **Two ways to sign in:** As you, or as a Chat app

### Use Cases

- Find the name of a space to use it in other Google Chat nodes
- Make a list of the spaces of your team in a sheet
- Send the same message to every space of the Chat app

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **List Spaces** node of Google Chat and a **Log** node to the canvas, and connect them in this order.
2. Open **List Spaces**. Fill in the sign-in fields (see below). The other fields can stay empty.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your spaces.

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
| Spaces in the list | The spaces where you are a member | The spaces where the Chat app is added |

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
| Page Size | `pageSize` | `number` | ❌ No | `100` | The number of spaces in one result, 1000 at most |
| Page Token | `pageToken` | `string` | ❌ No | — | The `nextPageToken` of the previous result, to get the next spaces |

A new group chat or direct message is listed only after its first message.

### Use a Value from a Previous Step

Each field can take a fixed value, or a value from a previous node. Click **Expression** next to the field, and point to the value in the form `outputs.<node label>.success.<field>`. For example, to use a page token kept by a previous run: `outputs.List Spaces.success.nextPageToken`.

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
| `success` | `object` | The spaces |
| `error` | `Error` | Google refused the request |

### Output Structure

```json
{
  "spaces": [
    {
      "name": "spaces/AAAAxyz",
      "displayName": "Sales team",
      "spaceType": "SPACE"
    },
    {
      "name": "spaces/BBBBxyz",
      "spaceType": "DIRECT_MESSAGE"
    }
  ],
  "nextPageToken": "EAUaBhC...",
  "firstSpaceName": "spaces/AAAAxyz"
}
```

`nextPageToken` is there only when there are more spaces. **Get Space** gives the full details of one space.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List the First 20 Spaces

| Field | Value |
|-------|-------|
| Page Size | `20` |

---

### Example: Keep the Spaces That Have a Name

Add a **Function** node after **List Spaces**:

```javascript
return (input.spaces ?? [])
  .filter((space) => space.spaceType === "SPACE")
  .map((space) => ({ name: space.name, title: space.displayName }));
```

Result: `[{ "name": "spaces/AAAAxyz", "title": "Sales team" }]`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Google Chat spaces
```

Fill in your own keys, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the spaces that have a name, and the **Log** node shows them.

### Common Patterns

- **Message to all:** List Spaces → Loop → Create Message
- **Inventory:** Schedule Trigger → List Spaces → Function → Google Sheets Values

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A conversation is missing

**Cause:** It is a new group chat or direct message without any message yet, or the list has more spaces than **Page Size**.

**Solution:** Send a first message, raise **Page Size**, or read the next page with **Page Token**.

#### The sign-in stops working after a week

**Cause:** The OAuth consent screen is in `Testing`, so Google stops the refresh token after 7 days.

**Solution:** Create a new refresh token, or publish the OAuth consent screen.

#### It works with your account, but not with the Chat app

**Cause:** The Chat app is not a member of the space.

**Solution:** Add the Chat app to the space: see [Use a Chat App](#use-a-chat-app).

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Google Chat spaces.list failed` | Google refused the request | Read the end of the message, and find it in this table |
| `No access, refresh token, API key or refresh handler callback is set` | No sign-in field is filled in | Fill in **Client ID**, **Client Secret** and **Refresh Token**, or **Service Account Key** |
| `invalid_client` | **Client ID** or **Client Secret** is wrong | Copy them again from **APIs & Services → Credentials** |
| `invalid_grant` | The refresh token expired, or it was made with another client | Create a new refresh token with the same client |
| `Request had invalid authentication credentials` | The access token is wrong or expired | Fill in **Refresh Token**, and leave **Access Token** empty |
| `DECODER routines::unsupported` | The private key in **Service Account Key** is damaged | Paste the content of the JSON file again, without changes |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Get Space](/docs/google-chat-get-space) - Read a space
- [Create Message](/docs/google-chat-create-message) - Send a message
- [List Members](/docs/google-chat-get-members) - List the members of a space
- [Loop](/docs/loop) - Repeat steps for each item

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
