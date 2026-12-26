---
node_id: "google-chat-get-members"
title: "Google Chat - List Members"
description: "List the members of a Google Chat space, with their role and state, page by page."
category: "Communication & Messaging"
subcategory: "Chat & Collaboration"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-chat
  - members
  - space
  - list
related_nodes:
  - google-chat-get-member
  - google-chat-list-spaces
  - google-chat-create-message
  - loop
---

<!-- SECTION: header -->
# Google Chat - List Members

> **Category:** Communication & Messaging | **Subcategory:** Chat & Collaboration | **Type:** Action Node

List the people of a space of [Google Chat](https://chat.google.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node lists the members of a space of Google Chat: the people, with their role and their state. Big spaces come in pages.

### How the Node Works

1. The node signs in to Google with your account or with your Chat app.
2. It asks Google for the members of **Space**, **Page Size** at a time.
3. The node gives the list on the `success` output, with the name of the first member in `firstMembershipName`.
4. When there are more members, the result has a `nextPageToken`. Give it to **Page Token** in a next run to get the next page.

### Key Features

- **Role and state:** For each member
- **Pages:** Up to 1,000 members in one result
- **First member:** `firstMembershipName`, ready for [Get Member](/docs/google-chat-get-member)
- **Two ways to sign in:** As you, or as a Chat app

### Use Cases

- Count the members and the managers of a space
- Copy the list of members to a sheet
- Find who has not joined yet (state `INVITED`)

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **List Members** node of Google Chat and a **Log** node to the canvas, and connect them in this order.
2. Open **List Members**. Fill in the sign-in fields (see below), then type your space in **Space**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the members.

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
| Chat apps in the list | ✅ Listed | ❌ Not listed |

When **Service Account Key** is filled in, the node uses it, and does not look at the other fields.

### Connect Your Google Account

1. In the Google Cloud Console, open **APIs & Services → OAuth consent screen** and set it up. While its status is `Testing`, add your own Google address to the **test users**.
2. Open **APIs & Services → Credentials**, click **Create credentials → OAuth client ID**, and choose **Web application**. In **Authorized redirect URIs**, add `https://developers.google.com/oauthplayground`. Copy the **client ID** and the **client secret**.
3. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground). Click the gear icon at the top right, turn on **Use your own OAuth credentials**, and paste the client ID and the client secret.
4. In **Step 1**, type the scope `https://www.googleapis.com/auth/chat.memberships.readonly` in the box, click **Authorize APIs**, and sign in with your Google Workspace account.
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
| Space | `space` | `string` | ✅ Yes | — | The space: `spaces/AAAAxyz`, or only `AAAAxyz` |
| Page Size | `pageSize` | `number` | ❌ No | `100` | The number of members in one result, 1000 at most |
| Page Token | `pageToken` | `string` | ❌ No | — | The `nextPageToken` of the previous result, to get the next members |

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
| `success` | `object` | The members |
| `error` | `Error` | The space was not found, or Google refused the request |

### Output Structure

```json
{
  "memberships": [
    {
      "name": "spaces/AAAAxyz/members/123456789",
      "state": "JOINED",
      "role": "ROLE_MANAGER",
      "member": { "name": "users/123456789", "type": "HUMAN" },
      "createTime": "2026-11-02T09:30:00.123456Z"
    }
  ],
  "nextPageToken": "EAUaBhC...",
  "firstMembershipName": "spaces/AAAAxyz/members/123456789"
}
```

`nextPageToken` is there only when there are more members.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List the First 50 Members

| Field | Value |
|-------|-------|
| Space | `spaces/AAAAxyz` |
| Page Size | `50` |

---

### Example: Get the Next Page

| Field | Value |
|-------|-------|
| Space | `spaces/AAAAxyz` |
| Page Size | `50` |
| Page Token | The `nextPageToken` of the last result |

---

### Example: Count the Managers

Add a **Function** node after **List Members**:

```javascript
const members = input.memberships ?? [];
return {
  members: members.length,
  managers: members.filter((m) => m.role !== "ROLE_MEMBER").length,
};
```

Result: `{ "members": 12, "managers": 2 }`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Count the members of a Google Chat space
```

Fill in your own keys and your space, then start the workflow and click the **Manual Trigger**. The **Function** node counts the members and the managers, and the **Log** node shows the two numbers.

### Common Patterns

- **Save the list:** Schedule Trigger → List Members → Function → Google Sheets Values
- **Read each person:** List Members → Loop → Get Member

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### Some members are missing

**Cause:** The space has more members than **Page Size**.

**Solution:** Raise **Page Size**, up to 1,000, or read the next page with **Page Token**.

#### The sign-in stops working after a week

**Cause:** The OAuth consent screen is in `Testing`, so Google stops the refresh token after 7 days.

**Solution:** Create a new refresh token, or publish the OAuth consent screen.

#### It works with your account, but not with the Chat app

**Cause:** The Chat app is not a member of the space.

**Solution:** Add the Chat app to the space: see [Use a Chat App](#use-a-chat-app).

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Google Chat members.list failed` | Google refused the request | Read the end of the message, and find it in this table |
| `No access, refresh token, API key or refresh handler callback is set` | No sign-in field is filled in | Fill in **Client ID**, **Client Secret** and **Refresh Token**, or **Service Account Key** |
| `invalid_client` | **Client ID** or **Client Secret** is wrong | Copy them again from **APIs & Services → Credentials** |
| `invalid_grant` | The refresh token expired, or it was made with another client | Create a new refresh token with the same client |
| `Request had invalid authentication credentials` | The access token is wrong or expired | Fill in **Refresh Token**, and leave **Access Token** empty |
| `DECODER routines::unsupported` | The private key in **Service Account Key** is damaged | Paste the content of the JSON file again, without changes |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Get Member](/docs/google-chat-get-member) - Read one member
- [List Spaces](/docs/google-chat-list-spaces) - Find the name of a space
- [Create Message](/docs/google-chat-create-message) - Send a message
- [Loop](/docs/loop) - Repeat steps for each item

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
