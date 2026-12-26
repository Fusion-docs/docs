---
node_id: "google-chat-get-member"
title: "Google Chat - Get Member"
description: "Read one member of a Google Chat space: role, state and join date."
category: "Communication & Messaging"
subcategory: "Chat & Collaboration"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-chat
  - member
  - space
related_nodes:
  - google-chat-get-members
  - google-chat-get-space
  - google-chat-list-spaces
  - if-else
---

<!-- SECTION: header -->
# Google Chat - Get Member

> **Category:** Communication & Messaging | **Subcategory:** Chat & Collaboration | **Type:** Action Node

Read one member of a space of [Google Chat](https://chat.google.com).

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The node checks one person, or one app, in a space of Google Chat: is it in the space, since when, and with which role.

### How the Node Works

1. The node signs in to Google with your account or with your Chat app.
2. It builds the name of the member from **Space** and **Member ID**. When **Member ID** already starts with `spaces/`, it is used as it is.
3. It asks Google for this member.
4. The node gives the member on the `success` output.
5. When the person is not in the space, Google answers with an error, and the node sends it to the `error` output.

### Key Features

- **Role:** Member, manager or owner
- **State:** In the space, or only invited
- **Email, number or full name:** Find a person in the way you prefer
- **Two ways to sign in:** As you, or as a Chat app

### Use Cases

- Check that a person is in the space before you send them a message
- Check who can manage a space
- Check if an invited person has joined

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Get Member** node of Google Chat and a **Log** node to the canvas, and connect them in this order.
2. Open **Get Member**. Fill in the sign-in fields (see below), then **Space** and the email of a person in **Member ID**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the member.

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
| Member ID | `memberId` | `string` | ✅ Yes | — | The member: see the table below |

**Member ID** accepts one of these values:

| Value | Example |
|-------|---------|
| The email of the person | `sara@example.com` |
| The number of the member | `123456789` |
| The full name, from [List Members](/docs/google-chat-get-members) | `spaces/AAAAxyz/members/123456789` |
| `app`, with your account: the membership of the Chat app | `app` |

### Use a Value from a Previous Step

Each field can take a fixed value, or a value from a previous node. Click **Expression** next to the field, and point to the value in the form `outputs.<node label>.success.<field>`. For example, after a **List Members** node: `outputs.List Members.success.firstMembershipName`.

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
| `success` | `object` | The member |
| `error` | `Error` | The person is not in the space, or Google refused the request |

### Output Structure

```json
{
  "name": "spaces/AAAAxyz/members/123456789",
  "state": "JOINED",
  "role": "ROLE_MEMBER",
  "member": { "name": "users/123456789", "type": "HUMAN" },
  "createTime": "2026-11-02T09:30:00.123456Z"
}
```

| Field | Values |
|-------|--------|
| `state` | `JOINED`: in the space. `INVITED`: invited, not in the space yet. `NOT_A_MEMBER`: not in the space |
| `role` | `ROLE_MEMBER`: a member. `ROLE_ASSISTANT_MANAGER`: a manager. `ROLE_MANAGER`: an owner |
| `createTime` | The date when the person joined or was invited |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Find a Person by Email

| Field | Value |
|-------|-------|
| Space | `spaces/AAAAxyz` |
| Member ID | `sara@example.com` |

---

### Example: Check the Role

Add a **Function** node after **Get Member**:

```javascript
return {
  member: input.name,
  canManage: ["ROLE_MANAGER", "ROLE_ASSISTANT_MANAGER"].includes(input.role),
};
```

Result: `{ "member": "spaces/AAAAxyz/members/123456789", "canManage": false }`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check the role of a member
```

Fill in your own keys, your space and an email, then start the workflow and click the **Manual Trigger**. The **Function** node says if the person can manage the space, and the **Log** node shows it.

### Common Patterns

- **Check before sending:** Get Member → If-Else → Create Message
- **Check a list of people:** Loop → Get Member → Function

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A person who is not in the space goes to the error output

**Cause:** Google answers with an error when it does not find the member.

**Solution:** Connect the `error` output to the step that invites the person, or to a message for the team.

#### The sign-in stops working after a week

**Cause:** The OAuth consent screen is in `Testing`, so Google stops the refresh token after 7 days.

**Solution:** Create a new refresh token, or publish the OAuth consent screen.

#### It works with your account, but not with the Chat app

**Cause:** The Chat app is not a member of the space.

**Solution:** Add the Chat app to the space: see [Use a Chat App](#use-a-chat-app).

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Google Chat members.get failed` | Google refused the request, or did not find the member | Read the end of the message, and find it in this table |
| `No access, refresh token, API key or refresh handler callback is set` | No sign-in field is filled in | Fill in **Client ID**, **Client Secret** and **Refresh Token**, or **Service Account Key** |
| `invalid_client` | **Client ID** or **Client Secret** is wrong | Copy them again from **APIs & Services → Credentials** |
| `invalid_grant` | The refresh token expired, or it was made with another client | Create a new refresh token with the same client |
| `Request had invalid authentication credentials` | The access token is wrong or expired | Fill in **Refresh Token**, and leave **Access Token** empty |
| `DECODER routines::unsupported` | The private key in **Service Account Key** is damaged | Paste the content of the JSON file again, without changes |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [List Members](/docs/google-chat-get-members) - List all the members of a space
- [Get Space](/docs/google-chat-get-space) - Read a space
- [List Spaces](/docs/google-chat-list-spaces) - Find the name of a space
- [If-Else](/docs/if-else) - Continue in one of two ways

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
