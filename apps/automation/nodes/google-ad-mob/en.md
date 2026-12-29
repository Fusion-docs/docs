---
node_id: "google-ad-mob"
title: "Google AdMob"
description: "Read your AdMob account, apps, ad units and ad reports."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - google
  - admob
  - ads
  - mobile
  - reports
related_nodes:
  - google-ads
  - google-analytics
---

<!-- SECTION: header -->
# Google AdMob

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Read your AdMob account, apps, ad units and ad reports.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[AdMob](https://admob.google.com) shows ads in mobile apps. The **Google AdMob** node reads your account and creates reports about your ads. It does not change anything in AdMob.

> ⚠️ **Two operations do not work: `getApp` and `getAdUnit`.** Use `listApps` and `listAdUnits` instead.

### Use Cases

- Send your ad earnings to your team each week
- List the apps and ad units of your account
- Save your ad reports in a spreadsheet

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

Fill in `refreshToken` or `accessToken`. The refresh token is the better choice, because an access token stops working after about one hour.

> ⚠️ Keep these values private. Remove them before you export or share the workflow.

### How to Get the Login Values

You need an [AdMob account](https://support.google.com/admob/answer/7356219).

1. In the [Google Cloud console](https://console.cloud.google.com/), choose your project and enable the [AdMob API](https://console.cloud.google.com/apis/library/admob.googleapis.com).
2. Set up the consent screen as **External**, and add your own address under **Test users**.
3. Under **Clients**, create a client of the type **Web application**. Add this **Authorized redirect URI**:

   ```
   https://developers.google.com/oauthplayground
   ```

4. Copy the **Client ID** and the **Client Secret**.
5. Open the [OAuth Playground](https://developers.google.com/oauthplayground/). In its settings, tick **Use your own OAuth credentials** and paste both values.
6. Enter this scope, authorize it with the Google account that owns the AdMob account, and exchange the code for tokens:

   ```
   https://www.googleapis.com/auth/admob.readonly https://www.googleapis.com/auth/admob.report
   ```

7. Copy the **Refresh token**. In the node, set `redirectUri` to the address of step 3.

While the consent screen is in **Testing** mode, the refresh token expires after 7 days.

### Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `listAccounts` | What to do. See the list below |
| `accountPath` | `string` | For all operations except `listAccounts` | — | Your account, e.g. `accounts/pub-1234567890123456`. `listAccounts` gives it in `name` |
| `reportRequest` | `string` | For the reports | — | The report to create, written as JSON text |
| `appPath` | `string` | For `getApp` | — | `accounts/pub-.../apps/...` |
| `adUnitPath` | `string` | For `getAdUnit` | — | `accounts/pub-.../adUnits/...` |

### Operations

| Operation | What it does |
|---|---|
| `listAccounts` | Lists your AdMob account. This is the default operation |
| `getAccount` | Reads one account |
| `listApps` | Lists your apps |
| `listAdUnits` | Lists your ad units |
| `generateNetworkReport` | Creates a report about the ads of the AdMob network |
| `generateMediationReport` | Creates a report about all your ad networks |
| `getApp`, `getAdUnit` | ❌ Not working. See the troubleshooting section |

### Report Request

Write the report in `reportRequest` as JSON text, inside `reportSpec`:

| Field | Description |
|---|---|
| `dateRange` | First and last day. Each one has a `year`, a `month` and a `day` |
| `dimensions` | Ways to group the numbers, e.g. `DATE`, `APP` or `COUNTRY` |
| `metrics` | Numbers to read, e.g. `ESTIMATED_EARNINGS`, `IMPRESSIONS` or `CLICKS` |

Google lists all the values for the [network report](https://developers.google.com/admob/api/v1/reference/rest/v1/accounts.networkReport/generate) and the [mediation report](https://developers.google.com/admob/api/v1/reference/rest/v1/accounts.mediationReport/generate).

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
| `success` | `object` | The answer from AdMob |
| `error` | `Error` | Google refused the request, or a setting is wrong |

| Operation | Content of `success` |
|---|---|
| `listAccounts` | `account`: a list with your account |
| `getAccount` | `name`, `publisherId`, `reportingTimeZone` and `currencyCode` |
| `listApps` | `apps`: a list with the `name`, `appId`, `platform` and `appApprovalState` of each app |
| `listAdUnits` | `{}` when there is no ad unit |
| Reports | A list: first a `header`, then the rows, then a `footer` |

We tested the node with a new account: one app, no ad unit and no ads. The ad unit list was empty, and the reports had no rows.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login values are left out of these examples.

### Example: List Your Accounts

```json
{
  "operation": "listAccounts"
}
```

**Output:**

```json
{
  "account": [
    {
      "name": "accounts/pub-1234567890123456",
      "publisherId": "pub-1234567890123456",
      "reportingTimeZone": "Africa/Casablanca",
      "currencyCode": "MAD"
    }
  ]
}
```

### Example: List Your Apps

```json
{
  "operation": "listApps",
  "accountPath": "accounts/pub-1234567890123456"
}
```

**Output:**

```json
{
  "apps": [
    {
      "name": "accounts/pub-1234567890123456/apps/1234567890",
      "appId": "ca-app-pub-1234567890123456~1234567890",
      "platform": "ANDROID",
      "manualAppInfo": {
        "displayName": "My app"
      },
      "appApprovalState": "ACTION_REQUIRED"
    }
  ]
}
```

### Example: Earnings of December

```json
{
  "operation": "generateNetworkReport",
  "accountPath": "accounts/pub-1234567890123456",
  "reportRequest": "{\"reportSpec\":{\"dateRange\":{\"startDate\":{\"year\":2026,\"month\":12,\"day\":1},\"endDate\":{\"year\":2026,\"month\":12,\"day\":28}},\"dimensions\":[\"DATE\"],\"metrics\":[\"ESTIMATED_EARNINGS\",\"IMPRESSIONS\"]}}"
}
```

**Output** (account without ads):

```json
[
  {
    "header": {
      "dateRange": {
        "startDate": {
          "year": 2026,
          "month": 12,
          "day": 1
        },
        "endDate": {
          "year": 2026,
          "month": 12,
          "day": 28
        }
      },
      "localizationSettings": {
        "currencyCode": "MAD"
      }
    }
  },
  {
    "footer": {}
  }
]
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your AdMob accounts
```

1. Open the **Google AdMob** node. Fill in `clientId`, `clientSecret` and `refreshToken`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows your account. Copy its `name` to use it as `accountPath` in the other operations.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `a.accounts.apps.get is not a function`

**Cause:** The `getApp` operation is broken in the node. It fails with every app.

**Solution:** Use `listApps`, and find your app in the list.

#### `a.accounts.adUnits.get is not a function`

**Cause:** The `getAdUnit` operation is broken in the node. It fails with every ad unit.

**Solution:** Use `listAdUnits`, and find your ad unit in the list.

#### `AdMob API has not been used in project ... before or it is disabled`

**Cause:** The AdMob API is off in your Google project.

**Solution:** Open the link in the message, click **Enable**, and wait a few minutes.

#### The answer is `{}`

**Cause:** Your account has no app or no ad unit.

**Solution:** Add one in AdMob, then run the workflow again.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Ads](/docs/google-ads) - Read your Google Ads accounts and campaigns
- [Google Analytics](/docs/google-analytics) - Read the visitors of your website or app

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
