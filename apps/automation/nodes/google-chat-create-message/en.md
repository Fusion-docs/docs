---
node_id: "google-chat-create-message"
title: "Google Chat - Create Message"
description: "Send a message to a Google Chat space: a text, a card with buttons, or a reply in a thread."
category: "Communication & Messaging"
subcategory: "Chat & Collaboration"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-chat
  - message
  - card
  - notification
related_nodes:
  - google-chat-list-spaces
  - google-chat-get-message
  - google-chat-delete-message
  - google-chat-message-trigger
---

<!-- SECTION: header -->
# Google Chat - Create Message

> **Category:** Communication & Messaging | **Subcategory:** Chat & Collaboration | **Type:** Action Node

Send a message to a space of [Google Chat](https://chat.google.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node posts one message in a space of Google Chat. The message can be a text with formatting, one or more cards with buttons, or both. With a **Thread Key**, all the messages of the same subject go in one thread.

### How the Node Works

1. The node signs in to Google with your account or with your Chat app.
2. It builds the message from **Text**, **Cards JSON** and **Thread Key**.
3. It sends the message to the space of **Space**. You can write `spaces/AAAAxyz` or only `AAAAxyz`.
4. Google saves the message and sends it back. The node gives it on the `success` output, with its `name`.
5. When Google refuses the message, the node sends the reason to the `error` output.

### Key Features

- **Formatted text:** `*bold*`, `_italic_`, `~strike~`, `` `code` `` and links
- **Cards:** Blocks with a title, text, pictures and buttons
- **Threads:** One key per subject, such as an order number
- **Two ways to sign in:** As you, or as a Chat app

### Use Cases

- Tell the sales team about each new order
- Send a daily report every morning
- Post an alert with an **Open** button when a server is down
- Keep all the messages of one ticket in the same thread

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Create Message** node of Google Chat and a **Log** node to the canvas, and connect them in this order.
2. Open **Create Message**. Fill in the sign-in fields (see below), then type your space in **Space** and `Hello from Fusion` in **Text**.
3. Save, start the workflow, then click the **Manual Trigger**. The message appears in the space, and the **Log** node shows it.

### Before You Start

- **A Google Workspace account.** The Google Chat API works with a Business or Enterprise Google Workspace account that has Google Chat. A personal Gmail account is not enough.
- **A Google Cloud project** with the **Google Chat API** turned on: in the [Google Cloud Console](https://console.cloud.google.com), open **APIs & Services → Library**, search **Google Chat API**, and click **Enable**.
- **A Chat app** (needed for this node): open the Google Chat API, then its **Configuration** tab. Fill in **App name** (up to 25 characters), **Avatar URL** (an `https` link to a PNG or JPEG picture, 256 × 256 is best) and **Description** (up to 40 characters), then save.

### Choose How to Sign In

The node signs in to Google in one of two ways. Fill in the fields of **one** of them.

| | Your Google account | A Chat app |
|--|---------------------|------------|
| Fields to fill in | **Client ID**, **Client Secret**, **Refresh Token** | **Service Account Key** |
| The node acts as | You | The Chat app |
| Where it can post | In the spaces where you are a member | In the spaces where the Chat app is added |
| Shown as the sender | Your name | The name and picture of the Chat app |
| Cards with buttons | ❌ Not allowed by Google | ✅ Yes |

When **Service Account Key** is filled in, the node uses it, and does not look at the other fields.

### Connect Your Google Account

1. In the Google Cloud Console, open **APIs & Services → OAuth consent screen** and set it up. While its status is `Testing`, add your own Google address to the **test users**.
2. Open **APIs & Services → Credentials**, click **Create credentials → OAuth client ID**, and choose **Web application**. In **Authorized redirect URIs**, add `https://developers.google.com/oauthplayground`. Copy the **client ID** and the **client secret**.
3. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground). Click the gear icon at the top right, turn on **Use your own OAuth credentials**, and paste the client ID and the client secret.
4. In **Step 1**, type the scope `https://www.googleapis.com/auth/chat.messages.create` in the box, click **Authorize APIs**, and sign in with your Google Workspace account.
5. In **Step 2**, click **Exchange authorization code for tokens**, then copy the **Refresh token**.
6. Save the three values in the Fusion **Secrets**, and use them in **Client ID**, **Client Secret** and **Refresh Token**.

While the consent screen is in `Testing`, Google stops the refresh token after 7 days: create a new one, or publish the app. The node uses the refresh token to get a new access token at each run, so you do not need **Access Token**.

### Use a Chat App

1. In the Google Cloud Console, open **IAM & Admin → Service Accounts**, and click **Create service account**. Give it a name, and click **Done**.
2. Open the service account, then the **Keys** tab. Click **Add key → Create new key**, choose **JSON**, and click **Create**. A JSON file downloads.
3. In the **Configuration** tab of the Google Chat API, in **Visibility**, make the app available to you, or to the people who will add it to the spaces.
4. In Google Chat, open the space, click its name, then **Apps & integrations → Add apps**, and add your Chat app. The app can post only in the spaces where it is added.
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
| Space | `parent` | `string` | ✅ Yes | — | The space: `spaces/AAAAxyz`, or only `AAAAxyz` |
| Text | `text` | `string` | With no card | — | The text of the message |
| Cards JSON | `cardsJson` | `string` | With no text | — | A list of cards, written in JSON: see the examples |
| Thread Key | `threadKey` | `string` | ❌ No | — | A name that you choose for a thread, up to 4,000 characters: `order-1042` |

Fill in **Text**, **Cards JSON**, or both. A message has 32,000 bytes at most, with its cards.

**Thread Key:** the first message with a key starts a new thread. The next messages with the same key, sent by the same Chat app or the same account, go in that thread. Without a key, each message starts a new thread.

**Text formatting:**

| You write | Google Chat shows |
|-----------|-------------------|
| `*New order*` | **New order** |
| `_paid_` | *paid* |
| `~old price~` | ~~old price~~ |
| `` `ORD-1042` `` | `ORD-1042` |
| `<https://example.com|Open the order>` | A link named "Open the order" |
| `<users/all>` | @all, to notify everyone in the space |

### Use a Value from a Previous Step

Each field can take a fixed value, or a value from a previous node. Click **Expression** next to the field, and point to the value in the form `outputs.<node label>.success.<field>`. For example, to send a text prepared by a **Function** node: `outputs.Function.success.text`.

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
| `success` | `object` | The message, as Google Chat saved it |
| `error` | `Error` | A field is wrong, or Google refused the request |

### Output Structure

```json
{
  "name": "spaces/AAAAxyz/messages/abc123.def456",
  "sender": { "name": "users/123456789", "type": "HUMAN" },
  "createTime": "2026-12-25T10:15:00.123456Z",
  "text": "New order #1042",
  "thread": { "name": "spaces/AAAAxyz/threads/abc123" },
  "space": { "name": "spaces/AAAAxyz" }
}
```

Keep `name` to read or delete the message later.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Send a Text

| Field | Value |
|-------|-------|
| Space | `spaces/AAAAxyz` |
| Text | `*New order* #1042: 250 MAD` |

---

### Example: Keep an Order in One Thread

| Field | Value |
|-------|-------|
| Space | `spaces/AAAAxyz` |
| Thread Key | `order-1042` |
| Text | `Order 1042 is paid` |

The first message with this key starts the thread. The next messages with the same key are replies.

---

### Example: Send a Card with a Button

Type this in **Cards JSON**, and leave **Text** empty:

```json
[
  {
    "cardId": "order",
    "card": {
      "header": { "title": "Order 1042", "subtitle": "250 MAD" },
      "sections": [
        {
          "widgets": [
            { "textParagraph": { "text": "Customer: <b>Sara Alami</b>" } },
            {
              "buttonList": {
                "buttons": [
                  { "text": "Open", "onClick": { "openLink": { "url": "https://example.com/orders/1042" } } }
                ]
              }
            }
          ]
        }
      ]
    }
  }
]
```

You can draw a card with the [Card Builder](https://addons.gsuite.google.com/uikit/builder) of Google, then copy its JSON in `card`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Send an order to a Google Chat space
```

Fill in your own keys and your space, then start the workflow and click the **Manual Trigger**. The **Function** node prepares the text of an order, **Create Message** sends it in the thread of this order, and the **Log** node shows the saved message.

### Common Patterns

- **Order alert:** Webhook → Function → Create Message
- **Daily summary:** Schedule Trigger → Google Sheets Values → Function → Create Message

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The message with a card is refused

**Cause:** The message is sent with your account. Google accepts cards only in the messages of a Chat app.

**Solution:** Use **Service Account Key**, or send the content as **Text**.

#### The messages do not go in the same thread

**Cause:** The key is not exactly the same, or the messages are not sent by the same account or Chat app.

**Solution:** Use the same **Thread Key** and the same sign-in values for all the messages of the thread.

#### The sign-in stops working after a week

**Cause:** The OAuth consent screen is in `Testing`, so Google stops the refresh token after 7 days.

**Solution:** Create a new refresh token, or publish the OAuth consent screen.

#### It works with your account, but not with the Chat app

**Cause:** The Chat app is not a member of the space.

**Solution:** Add the Chat app to the space: see [Use a Chat App](#use-a-chat-app).

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Google Chat messages.create failed` | Google refused the message | Read the end of the message, and find it in this table |
| `Unexpected token`, `JSON` | **Cards JSON** is not valid JSON | Check the brackets and the quotes, or build the card again with the Card Builder |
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
- [Get Message](/docs/google-chat-get-message) - Read a message
- [Delete Message](/docs/google-chat-delete-message) - Delete a message
- [Google Chat Message Trigger](/docs/google-chat-message-trigger) - Start a workflow when a message arrives

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
