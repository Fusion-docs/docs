---
node_id: "google-ads"
title: "Google Ads"
description: "Read your Google Ads accounts, campaigns and reports with GAQL."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - google
  - google-ads
  - ads
  - campaigns
  - reports
related_nodes:
  - google-ad-mob
  - google-analytics
---

<!-- SECTION: header -->
# Google Ads

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Read your Google Ads accounts, campaigns and reports.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Ads** node reads data from Google Ads. You write a question in **GAQL**, the query language of Google Ads, and the node returns the rows. The node does not change your campaigns.

### Use Cases

- Send the clicks and costs of your campaigns to your team
- List the accounts of your manager account
- Find the name of a field for your query

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Login

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `clientId` | `string` | ✅ Yes | — | Client ID of your Google OAuth client. It ends with `.apps.googleusercontent.com` |
| `clientSecret` | `string` | ✅ Yes | — | Client Secret of the same client |
| `redirectUri` | `string` | ❌ No | `http://localhost` | The redirect address saved in your OAuth client |
| `refreshToken` | `string` | ⚠️ See below | — | Long-lived token. The node uses it to log in by itself |
| `accessToken` | `string` | ⚠️ See below | — | Short-lived token, valid for about one hour |
| `developerToken` | `string` | ✅ Yes | — | Google does not give new tokens anymore. Write `none` if you do not have one |
| `loginCustomerId` | `string` | ❌ No | — | Number of your manager account, if you use one to open another account |
| `apiVersion` | `string` | ❌ No | `v24` | Version of the Google Ads API |

Fill in `refreshToken` or `accessToken`. The refresh token is the better choice, because an access token stops working after about one hour.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

**About the developer token:** Google [stopped these tokens](https://developers.google.com/google-ads/api/docs/get-started/dev-token) on 9 September 2026. The node still asks for a value, so it cannot stay empty. In our tests, the node worked with the word `none`.

**About the version:** Google supports `v24` [until May 2027](https://developers.google.com/google-ads/api/docs/sunset-dates). After that, enter a newer version.

### How to Get the Login Values

1. In the [Google Cloud console](https://console.cloud.google.com/), choose your project and enable the [Google Ads API](https://console.cloud.google.com/apis/library/googleads.googleapis.com).
2. Set up the consent screen as **External**, and add your own address under **Test users**.
3. Under **Clients**, create a client of the type **Web application**. Add this **Authorized redirect URI**:

   ```
   https://developers.google.com/oauthplayground
   ```

4. Copy the **Client ID** and the **Client Secret**.
5. Open the [OAuth Playground](https://developers.google.com/oauthplayground/). In its settings, tick **Use your own OAuth credentials** and paste both values.
6. Enter this scope, authorize it with the Google account that owns the Google Ads account, and exchange the code for tokens:

   ```
   https://www.googleapis.com/auth/adwords
   ```

7. Copy the **Refresh token**. In the node, set `redirectUri` to the address of step 3.

While the consent screen is in **Testing** mode, the refresh token expires after 7 days.

**Test or real accounts:** a new project can read [test accounts](https://developers.google.com/google-ads/api/docs/best-practices/test-accounts) only. To read real accounts, ask Google for [Explorer access](https://developers.google.com/google-ads/api/docs/api-policy/access-levels) in the Google Cloud console.

### Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `listAccessibleCustomers` | What to do. See the list below |
| `customerId` | `string` | For `getCustomerInfo`, `search` and `searchStream` | — | Number of the account, without dashes |
| `searchRequest` | `object` | For `search` and `searchStream` | — | `query`: your question in GAQL. Optional: `pageToken`, `validateOnly`, `returnTotalResultsCount` and `summaryRowSetting` |
| `fieldSearchRequest` | `object` | For `searchFields` | — | `query`: your question about the fields. Optional: `pageToken` |
| `resourceName` | `string` | For `getField` | — | Name of the field, e.g. `googleAdsFields/campaign.name` |

### Operations

| Operation | What it does |
|---|---|
| `listAccessibleCustomers` | Lists the accounts you can open. This is the default operation |
| `getCustomerInfo` | Reads the name, currency, time zone and status of an account |
| `search` | Runs a GAQL query, and returns the rows page by page |
| `searchStream` | Runs a GAQL query, and returns all the rows at once |
| `searchFields` | Searches the fields that you can use in a query |
| `getField` | Reads the details of one field |

> ⚠️ When you change the operation, check the fields again. The node can empty them.

Google has a [query builder](https://developers.google.com/google-ads/api/fields/v24/overview_query_builder) that helps you write a GAQL query.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The answer from Google Ads |
| `error` | `Error` | Google refused the request, or a setting is wrong |

| Operation | Content of `success` |
|---|---|
| `listAccessibleCustomers` | `resourceNames`: a list such as `customers/1234567890` |
| `getCustomerInfo`, `search` | `results`: the rows, and `fieldMask`: the fields of the query |
| `searchStream` | A list of blocks. Each block has its own `results` |
| `searchFields` | `results` and `totalResultsCount` |
| `getField` | `name`, `category`, `dataType`, `selectable`, `filterable` and `sortable` |

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login values are left out of these examples.

### Example: List Your Accounts

```json
{
  "operation": "listAccessibleCustomers"
}
```

**Output:**

```json
{
  "resourceNames": [
    "customers/1234567890"
  ]
}
```

### Example: Accounts under a Manager Account

```json
{
  "operation": "search",
  "customerId": "1234567890",
  "searchRequest": {
    "query": "SELECT customer_client.id, customer_client.descriptive_name, customer_client.manager FROM customer_client"
  }
}
```

**Output:**

```json
{
  "results": [
    {
      "customerClient": {
        "resourceName": "customers/1234567890/customerClients/1234567890",
        "manager": true,
        "descriptiveName": "My manager account",
        "id": "1234567890"
      }
    }
  ],
  "fieldMask": "customerClient.id,customerClient.descriptiveName,customerClient.manager",
  "queryResourceConsumption": "164"
}
```

### Example: Find a Field

```json
{
  "operation": "searchFields",
  "fieldSearchRequest": {
    "query": "SELECT name, category, data_type WHERE name IN ('campaign.name', 'campaign.status')"
  }
}
```

**Output:**

```json
{
  "results": [
    {
      "resourceName": "googleAdsFields/campaign.name",
      "category": "ATTRIBUTE",
      "dataType": "STRING",
      "name": "campaign.name"
    },
    {
      "resourceName": "googleAdsFields/campaign.status",
      "category": "ATTRIBUTE",
      "dataType": "ENUM",
      "name": "campaign.status"
    }
  ],
  "totalResultsCount": "2"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your Google Ads accounts
```

1. Open the **Google Ads** node. Fill in `clientId`, `clientSecret`, `refreshToken` and `developerToken`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows your accounts. The number after `customers/` is your `customerId`.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `400 Bad Request: Unknown Google Ads API error`

**Cause:** Google refused the query, and the node does not show the reason. We saw this when we asked for the clicks of the campaigns on a manager account.

**Solution:** Use the number of a normal account for statistics. If the error stays, test your query in the query builder.

#### The form does not save

**Cause:** `developerToken` is empty.

**Solution:** Write `none` in this field.

#### Google refuses a real account

**Cause:** Your Google project has test access only.

**Solution:** Ask for Explorer access. See the configuration section above.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google AdMob](/docs/google-ad-mob) - Read your ads in mobile apps
- [Google Analytics](/docs/google-analytics) - Read the visitors of your website

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
