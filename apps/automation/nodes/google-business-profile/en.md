---
node_id: "google-business-profile"
title: "Google Business Profile"
description: "Manage the locations of your business on Google, and answer the reviews."
category: "Storage & Files"
subcategory: "Files & Documents"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - google-business-profile
  - locations
  - reviews
  - google-maps
related_nodes:
  - schedule-trigger
  - loop
  - slack-action
  - function
---

<!-- SECTION: header -->
# Google Business Profile

> **Category:** Storage & Files | **Subcategory:** Files & Documents | **Type:** Action Node

Work with your [Google Business Profile](https://www.google.com/business), the page of your business on Google Search and Google Maps.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A business has an **account**, and an account has one or more **locations**: a shop, an office, a restaurant. Each node does one operation on them.

### How the Node Works

1. The node signs in to Google with your keys. With a refresh token, it gets a new access token at each run.
2. It reads **Operation**, then the fields of this operation.
3. It calls the Google Business Profile API that does this operation: accounts, business information, notifications, or reviews.
4. The node gives the answer of Google on the `success` output.
5. When a needed field is empty, or Google refuses, the reason goes to the `error` output.

### Key Features

- **Locations:** List, read, create, change and delete them
- **Reviews:** Read the reviews of many locations, and answer them
- **Google updates:** See what Google changed on your page
- **Search:** Find categories, attributes, chains and existing pages

### Use Cases

- Send each new bad review to the team
- Change the opening hours of all the shops
- Save the reviews in a spreadsheet each week

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Google Business Profile** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Google Business Profile** node. Fill in **ClientId**, **ClientSecret** and **RefreshToken**. In **Operation**, keep `listAccounts`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your accounts.

### Ask Google for Access

Google opens this API only after a request. You need a verified profile, active for 60 days or more, with a website.

1. In the [Google Cloud Console](https://console.cloud.google.com), copy the **project number** of your project.
2. Fill in the [request form](https://support.google.com/business/contact/api_default), and choose **Application for Basic API Access**.
3. When Google accepts, the quota of the API changes from `0` to `300` requests per minute.

### Get Your Google Keys

1. In the [Google Cloud Console](https://console.cloud.google.com), choose or create a project. In **APIs & Services → Library**, turn on **My Business Account Management API, My Business Business Information API, My Business Notifications API and Google My Business API**.
2. Set up the **OAuth consent screen**. While its status is `Testing`, add your own Google address to the test users.
3. In **APIs & Services → Credentials**, create an **OAuth client ID** of type **Web application**. In **Authorized redirect URIs**, add `https://developers.google.com/oauthplayground`. Copy the client ID and the client secret.
4. Open the [OAuth 2.0 Playground](https://developers.google.com/oauthplayground). Click the gear icon, turn on **Use your own OAuth credentials**, and paste the client ID and the client secret.
5. In **Step 1**, type the scope `https://www.googleapis.com/auth/business.manage`, click **Authorize APIs** and sign in with your Google account. In **Step 2**, click **Exchange authorization code for tokens**, then copy the **Refresh token**.

While the consent screen is in `Testing`, a refresh token stops working after 7 days. Publish the app to keep it longer.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| ClientId | `clientId` | `string` | ✅ Yes | — | The OAuth client ID |
| ClientSecret | `clientSecret` | `string` | ✅ Yes | — | The OAuth client secret |
| RedirectUri | `redirectUri` | `string` | ❌ No | `http://localhost` | Keep the default |
| RefreshToken | `refreshToken` | `string` | ✅ Yes, or **AccessToken** | — | The refresh token of your Google account |
| AccessToken | `accessToken` | `string` | ❌ No | — | A token that works for about one hour. Not needed with a refresh token |
| Operation | `operation` | `string` | ✅ Yes | `listAccounts` | What to do: see the tables below |
| AccountName | `accountName` | `string` | See the operations | — | The account: `accounts/123456789` |
| LocationName | `locationName` | `string` | See the operations | — | The location: `locations/987654321` |

`listAccounts` gives the name of the account, and `listLocations` the names of its locations.

### Account Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listAccounts` | List your accounts | — |
| `createAccount` | Create a group of locations | **AccountData**, **PrimaryOwner** |
| `updateNotifications` | Choose which events Google sends to Google Pub/Sub | **AccountName**, **NotificationsData** |

### Location Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listLocations` | List the locations of an account | **AccountName**, **LocationListParams** |
| `getLocation` | Read a location | **LocationName** |
| `batchGetLocations` | Read several locations | **AccountName**, **BatchLocationNames** |
| `createLocation` | Add a location | **AccountName**, **LocationData** |
| `updateLocation` | Change a location | **LocationName**, **LocationUpdateData**, **UpdateMask** |
| `deleteLocation` | Delete a location | **LocationName** |
| `getGoogleUpdatedLocation` | Read what Google changed on the page | **LocationName** |
| `searchGoogleLocations` | Find pages that already exist on Google | **GoogleLocationSearchRequest** |

### Review Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `batchGetReviews` | Read the reviews of 1 to 50 locations | **AccountName**, **ReviewBatchGetParams** |
| `updateReviewReply` | Answer a review, or change the answer | **ReviewName**, **ReviewReplyData** |
| `deleteReviewReply` | Delete the answer | **ReviewName** |

### Search Operations

| Operation | What it does | Fields to fill in |
|-----------|--------------|-------------------|
| `listCategories` | Search the categories of Google | **CategoryListParams** |
| `batchGetCategories` | Read several categories | **CategoryBatchGetParams** |
| `listAttributes` | List the attributes of a location or a category, such as "Free Wi-Fi" | **AttributeListParams** |
| `searchChains` | Search a chain of shops | **ChainSearchParams** |
| `getChain` | Read a chain | **ChainName** |

### Accounts

| Field in the form | Value |
|-------------------|-------|
| AccountData → AccountName | The name of the group |
| AccountData → Type | `LOCATION_GROUP` or `USER_GROUP` |
| PrimaryOwner | The account that owns the group: `accounts/123456789` |
| NotificationsData → TopicName | The Google Pub/Sub topic: `projects/my-project/topics/reviews` |
| NotificationsData → NotificationTypes | The events to receive: `NEW_REVIEW`, `UPDATED_REVIEW`, `GOOGLE_UPDATE`, `NEW_CUSTOMER_MEDIA`, `DUPLICATE_LOCATION` or `VOICE_OF_MERCHANT_UPDATED` |

For the notifications, give the role **Pub/Sub Publisher** on this topic to `mybusiness-api-pubsub@system.gserviceaccount.com`.

### List Locations

These fields are in **LocationListParams**.

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| ReadMask | `readMask` | `string` | ✅ Yes | — | The fields to return, separated by commas: `name,title,storefrontAddress` |
| PageSize | `pageSize` | `number` | ❌ No | — | The number of locations. Google returns 10 when it is empty, and 100 at most |
| PageToken | `pageToken` | `string` | ❌ No | — | The `nextPageToken` of the last result, to get the next page |
| Filter | `filter` | `string` | ❌ No | — | Which locations to return: `title="Cafe Atlas"` |

**ReadMask** accepts `name`, `title`, `storeCode`, `phoneNumbers`, `categories`, `storefrontAddress`, `websiteUri`, `regularHours`, `specialHours`, `openInfo`, `profile`, `latlng`, `labels` and `metadata`. `getLocation` and `batchGetLocations` also use it.

### Create and Update a Location

**LocationData** and **LocationUpdateData** are objects with these names:

| Name | Description |
|------|-------------|
| `title` | The name of the business |
| `languageCode` | The language: `fr` |
| `storeCode` | Your own code for this shop |
| `categories` | `{ "primaryCategory": { "name": "categories/gcid:cafe" } }` |
| `phoneNumbers` | `{ "primaryPhone": "+212 5 22 00 00 00" }` |
| `storefrontAddress` | `{ "regionCode": "MA", "locality": "Casablanca", "addressLines": ["12 Rue Atlas"] }` |
| `websiteUri` | The website |
| `regularHours` | The opening hours: see the examples |

**UpdateMask** has the names of the fields to change, separated by commas: `websiteUri,phoneNumbers`. Only these fields change.

### Reviews

| Field in the form | Value |
|-------------------|-------|
| ReviewBatchGetParams → LocationNames | The locations, with their account: `accounts/123456789/locations/987654321` |
| ReviewBatchGetParams → PageSize | The number of reviews, 50 at most |
| ReviewBatchGetParams → PageToken | The `nextPageToken` of the last result |
| ReviewBatchGetParams → OrderBy | `updateTime desc` (the newest first), `rating` or `rating desc` |
| ReviewName | The `review.name` of `batchGetReviews` |
| ReviewReplyData → Reply | Your answer, 4096 bytes at most |

### Search

| Field in the form | Value |
|-------------------|-------|
| CategoryListParams → RegionCode, LanguageCode | The country and the language: `MA` and `fr` |
| CategoryListParams → SearchTerm | A word of the category: `café` |
| CategoryListParams → View | `BASIC` for the names, `FULL` for all the details |
| CategoryBatchGetParams → CategoryIds | The categories: `categories/gcid:cafe` |
| AttributeListParams → Name | The location: `locations/987654321` |
| AttributeListParams → CategoryId, Country, LanguageCode | Instead of **Name**: the category, the country and the language |
| ChainSearchParams → ChainDisplayName | The name of the chain |
| ChainSearchParams → ResultCount | The number of chains, 500 at most |
| ChainName | A chain: `chains/123456` |
| GoogleLocationSearchRequest → Query | The name and the city: `Cafe Atlas Casablanca` |
| GoogleLocationSearchRequest → Location | Instead of **Query**: an object with the `title` and the address |
| GoogleLocationSearchRequest → ResultCount | The number of pages to return |

### Find the Names

| Name | Where to find it |
|------|------------------|
| **AccountName** | The `name` of each account in the result of `listAccounts`: `accounts/123456789` |
| **LocationName** | The `name` of each location in the result of `listLocations`: `locations/987654321` |
| A location for the reviews | The account and the location together: `accounts/123456789/locations/987654321` |
| **ReviewName** | The `review.name` in the result of `batchGetReviews` |

### Use a Value from a Previous Step

Each field can take a fixed value, or a value from a previous node. Click **Expression** next to the field, and point to the value in the form `outputs.<node label>.success.<field>`. For example, after a `listAccounts` node: `outputs.Google Business Profile.success.accounts.0.name` in **AccountName**.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The node uses the values of the fields. To use a value of a previous step in a field, see [Use a Value from a Previous Step](#use-a-value-from-a-previous-step) |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of Google |
| `error` | `Error` | A field is missing, or Google refused the request |

### Output Structure

**`listAccounts`:**

```json
{
  "accounts": [
    { "name": "accounts/123456789", "accountName": "Cafe Atlas", "type": "LOCATION_GROUP", "role": "PRIMARY_OWNER" }
  ]
}
```

**`listLocations`:** the fields that you asked for in **ReadMask**.

```json
{
  "locations": [
    {
      "name": "locations/987654321",
      "title": "Cafe Atlas",
      "storefrontAddress": { "regionCode": "MA", "locality": "Casablanca", "addressLines": ["12 Rue Atlas"] }
    }
  ],
  "nextPageToken": "AbCd..."
}
```

**`getLocation`, `createLocation` and `updateLocation`:** one location, with the same fields.

**`batchGetReviews`:**

```json
{
  "locationReviews": [
    {
      "name": "accounts/123456789/locations/987654321",
      "review": {
        "name": "accounts/123456789/locations/987654321/reviews/AbC123",
        "reviewer": { "displayName": "Sara Alami" },
        "starRating": "TWO",
        "comment": "The service was slow.",
        "createTime": "2026-12-20T09:12:00Z",
        "updateTime": "2026-12-20T09:12:00Z"
      }
    }
  ],
  "nextPageToken": "AbCd..."
}
```

`starRating` is a word: `ONE`, `TWO`, `THREE`, `FOUR` or `FIVE`. A review that has an answer also has `reviewReply`.

**`getGoogleUpdatedLocation`:** the page in `location`, and the names of the changed fields in `diffMask`.

**`deleteLocation` and `deleteReviewReply`:** `{ "success": true }`

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: List the Locations

| Field | Value |
|-------|-------|
| Operation | `listLocations` |
| AccountName | `accounts/123456789` |
| LocationListParams → ReadMask | `name,title,phoneNumbers` |
| LocationListParams → PageSize | `100` |

---

### Example: Read the Newest Reviews

| Field | Value |
|-------|-------|
| Operation | `batchGetReviews` |
| AccountName | `accounts/123456789` |
| ReviewBatchGetParams → LocationNames | `accounts/123456789/locations/987654321` |
| ReviewBatchGetParams → OrderBy | `updateTime desc` |
| ReviewBatchGetParams → PageSize | `50` |

Then keep the bad reviews without an answer, with a **Function** node:

```javascript
return (input.locationReviews ?? [])
  .map((item) => item.review)
  .filter((review) => ["ONE", "TWO"].includes(review.starRating) && !review.reviewReply)
  .map((review) => ({ name: review.name, stars: review.starRating, comment: review.comment ?? "" }));
```

---

### Example: Answer a Review

| Field | Value |
|-------|-------|
| Operation | `updateReviewReply` |
| ReviewName | `accounts/123456789/locations/987654321/reviews/AbC123` |
| ReviewReplyData → Reply | `Thank you for your message. We are sorry for the wait.` |

---

### Example: Change the Opening Hours

| Field | Value |
|-------|-------|
| Operation | `updateLocation` |
| LocationName | `locations/987654321` |
| UpdateMask | `regularHours` |

In **LocationUpdateData**:

```json
{
  "regularHours": {
    "periods": [
      { "openDay": "MONDAY", "openTime": { "hours": 9 }, "closeDay": "MONDAY", "closeTime": { "hours": 18, "minutes": 30 } },
      { "openDay": "TUESDAY", "openTime": { "hours": 9 }, "closeDay": "TUESDAY", "closeTime": { "hours": 18, "minutes": 30 } }
    ]
  }
}
```

A day that is not in the list is closed.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find the bad reviews without an answer
```

Fill in your own keys, account and location, then start the workflow and click the **Manual Trigger**. **Google Business Profile** reads the 50 newest reviews, the **Function** node keeps those with one or two stars and no answer, and the **Log** node shows them.

### Common Patterns

- **Review alert:** Schedule Trigger → Google Business Profile (`batchGetReviews`) → Function → Slack
- **Hours of all the shops:** Google Business Profile (`listLocations`) → Loop → Google Business Profile (`updateLocation`)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### All the requests are refused with a new project

**Cause:** Google has not accepted the access request yet. The quota of the API is `0`.

**Solution:** Send the request form, and wait for the answer of Google.

#### A change is not visible on Google Maps

**Cause:** Google can review a change before it shows it.

**Solution:** Wait, then use `getGoogleUpdatedLocation` to compare.

#### `updateLocation` changes nothing

**Cause:** The field is not in **UpdateMask**.

**Solution:** Type in **UpdateMask** the names that you changed.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `Google Business Profile operation failed` | The request was refused | Read the end of the message, and find it in this table |
| `Account name is required` | **AccountName** is empty | Fill it in |
| `Location name is required` | **LocationName** is empty | Fill it in |
| `Account data is required` | **AccountData** is empty | Fill it in |
| `Location data is required`, `Location update data is required` | The object of the location is empty | Fill it in |
| `Batch location names array is required` | **BatchLocationNames** is empty | Add at least one location |
| `Category batch get parameters are required` | **CategoryBatchGetParams** is empty | Fill it in |
| `Chain name is required` | **ChainName** is empty | Fill it in |
| `Review batch get parameters with locationNames are required` | **LocationNames** is empty | Add at least one location |
| `Review name is required`, `Review reply data is required` | A field of the answer is empty | Fill it in |
| `invalid_client` | **ClientId** or **ClientSecret** is wrong | Copy them again from the Google Cloud Console |
| `invalid_grant` | The refresh token is expired or was made with another client | Create a new refresh token |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Schedule Trigger](/docs/schedule-trigger) - Start a workflow at a fixed time
- [Loop](/docs/loop) - Repeat steps for each item
- [Slack](/docs/slack-action) - Send a message to the team
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
