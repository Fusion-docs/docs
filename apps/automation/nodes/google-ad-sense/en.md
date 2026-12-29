---
node_id: "google-ad-sense"
title: "Google AdSense"
description: "Read your AdSense account, ad clients, sites and earnings reports."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-29"
author: "Fusion Team"
tags:
  - google
  - adsense
  - ads
  - website
  - reports
related_nodes:
  - google-analytics
  - schedule-trigger
---

<!-- SECTION: header -->
# Google AdSense

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Read your AdSense account, ad clients, sites and earnings reports.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

[AdSense](https://adsense.google.com) shows ads on websites. The **Google AdSense** node reads your account and creates reports about your ads. It does not change anything in AdSense.

> ⚠️ **Three report settings do not work: `startDate`, `endDate` and `sort`.** Leave them empty, and choose the period with `dateRange`.

### Use Cases

- Send your ad earnings to your team each week
- Save your ad reports in a spreadsheet
- Check the state of your sites in AdSense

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

You need an [AdSense account](https://adsense.google.com/start/).

1. In the [Google Cloud console](https://console.cloud.google.com/), choose your project and enable the [AdSense Management API](https://console.cloud.google.com/apis/library/adsense.googleapis.com).
2. Set up the consent screen as **External**, and add your own address under **Test users**.
3. Under **Clients**, create a client of the type **Web application**. Add this **Authorized redirect URI**:

   ```
   https://developers.google.com/oauthplayground
   ```

4. Copy the **Client ID** and the **Client Secret**.
5. Open the [OAuth Playground](https://developers.google.com/oauthplayground/). In its settings, tick **Use your own OAuth credentials** and paste both values.
6. Enter this scope, authorize it with the Google account that owns the AdSense account, and exchange the code for tokens:

   ```
   https://www.googleapis.com/auth/adsense.readonly
   ```

7. Copy the **Refresh token**. In the node, set `redirectUri` to the address of step 3.

While the consent screen is in **Testing** mode, the refresh token expires after 7 days.

### Settings

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | `listAccounts` | What to do. See the list below |
| `accountPath` | `string` | For all operations except `listAccounts` | — | Your account, e.g. `accounts/pub-1234567890123456`. `listAccounts` gives it in `name` |
| `reportParams` | `object` | For the reports | — | The report to create. See below |
| `adClientPath` | `string` | For `getAdClient` | — | `accounts/pub-.../adclients/ca-pub-...`. `listAdClients` gives it in `name` |
| `sitePath` | `string` | For `getSite` | — | `accounts/pub-.../sites/example.com`. `listSites` gives it in `name` |

### Operations

| Operation | What it does |
|---|---|
| `listAccounts` | Lists your AdSense accounts. This is the default operation |
| `getAccount` | Reads one account |
| `listAdClients` | Lists your ad clients (one for each AdSense product you use) |
| `getAdClient` | Reads one ad client |
| `listSites` | Lists your sites |
| `getSite` | Reads one site |
| `generateReport` | Creates a report as structured data |
| `generateReportCsv` | Creates the same report as CSV text |

### Report Parameters

| Field | Type | Description |
|---|---|---|
| `dateRange` | `string` | A ready-made period, e.g. `LAST_7_DAYS`, `LAST_30_DAYS` or `MONTH_TO_DATE` |
| `metrics` | `string[]` | Numbers to read, e.g. `ESTIMATED_EARNINGS`, `PAGE_VIEWS` or `CLICKS` |
| `dimensions` | `string[]` | Ways to group the numbers, e.g. `DATE` or `COUNTRY_NAME` |
| `filters` | `string[]` | Keep only some rows, e.g. `COUNTRY_CODE==US` |
| `limit` | `number` | Maximum number of rows |
| `currencyCode` | `string` | Currency of the earnings, e.g. `USD` |
| `languageCode` | `string` | Language of the report |
| `reportingTimeZone` | `string` | Time zone of the report, e.g. `ACCOUNT_TIME_ZONE` |
| `startDate`, `endDate`, `sort` | — | ❌ Not working. See the troubleshooting section |

`filters`, `limit`, `currencyCode`, `languageCode` and `reportingTimeZone` were not confirmed with a successful report.

Google lists all the values in the [report reference](https://developers.google.com/adsense/management/reference/rest/v2/accounts.reports/generate).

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
| `success` | `object` | The answer from AdSense. For `generateReportCsv`, it is a text |
| `error` | `Error` | Google refused the request, or a setting is wrong |

| Operation | Content of `success` |
|---|---|
| `listAccounts` | `accounts`: a list of accounts |
| `getAccount` | `name`, `displayName`, `timeZone`, `createTime` and `state` |
| `listAdClients` | `adClients`: a list of ad clients |
| `getAdClient` | `name`, `reportingDimensionId`, `productCode` and `state` |
| `listSites` | `{}` when there is no site |
| `generateReport` | `headers`, `startDate` and `endDate`. The data rows are missing when there is no data |
| `generateReportCsv` | CSV text. The first line has the column names |

We tested the node with an account that has no site and no ads. The reports had no rows, and `getSite` was tested only with a site that does not exist.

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
  "accounts": [
    {
      "name": "accounts/pub-1234567890123456",
      "displayName": "My account",
      "timeZone": {
        "id": "Africa/Casablanca"
      },
      "createTime": "2020-09-28T22:52:58.807Z",
      "state": "READY"
    }
  ]
}
```

### Example: List Your Ad Clients

```json
{
  "operation": "listAdClients",
  "accountPath": "accounts/pub-1234567890123456"
}
```

**Output:**

```json
{
  "adClients": [
    {
      "name": "accounts/pub-1234567890123456/adclients/ca-pub-1234567890123456",
      "reportingDimensionId": "ca-pub-1234567890123456",
      "productCode": "AFC",
      "state": "GETTING_READY"
    }
  ]
}
```

### Example: Earnings of the Last 30 Days

```json
{
  "operation": "generateReport",
  "accountPath": "accounts/pub-1234567890123456",
  "reportParams": {
    "dateRange": "LAST_30_DAYS",
    "dimensions": [
      "DATE"
    ],
    "metrics": [
      "ESTIMATED_EARNINGS",
      "PAGE_VIEWS"
    ]
  }
}
```

**Output** (account without ads):

```json
{
  "headers": [
    {
      "name": "DATE",
      "type": "DIMENSION"
    },
    {
      "name": "ESTIMATED_EARNINGS",
      "type": "METRIC_CURRENCY",
      "currencyCode": "MAD"
    },
    {
      "name": "PAGE_VIEWS",
      "type": "METRIC_TALLY"
    }
  ],
  "startDate": {
    "year": 2026,
    "month": 11,
    "day": 29
  },
  "endDate": {
    "year": 2026,
    "month": 12,
    "day": 28
  }
}
```

### Example: The Same Report as CSV

```json
{
  "operation": "generateReportCsv",
  "accountPath": "accounts/pub-1234567890123456",
  "reportParams": {
    "dateRange": "LAST_30_DAYS",
    "dimensions": [
      "DATE"
    ],
    "metrics": [
      "ESTIMATED_EARNINGS",
      "PAGE_VIEWS"
    ]
  }
}
```

**Output** (account without ads):

```json
"DATE,ESTIMATED_EARNINGS,PAGE_VIEWS\n"
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List your AdSense accounts
```

1. Open the **Google AdSense** node. Fill in `clientId`, `clientSecret` and `refreshToken`.
2. Save, start the workflow and fire the **Manual Trigger**.

The **Log** node shows your account. Copy its `name` to use it as `accountPath` in the other operations.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `invalid_client`

**Cause:** The Client ID or the Client Secret is wrong.

**Solution:** Copy both again from the Google Cloud console. The Client ID starts with numbers and ends with `.apps.googleusercontent.com`.

#### `Couldn't find the site with name ...`

**Cause:** The site is not in your AdSense account, or `sitePath` is wrong.

**Solution:** Run `listSites` and copy the `name` of the site.

#### `listSites` returns `{}`

**Cause:** Your account has no site.

**Solution:** Add a site in AdSense, then run the workflow again.

#### `Cannot bind query parameter. 'startDate' is a message type`

**Cause:** `startDate` and `endDate` are broken in the node. The report fails when you fill them in.

**Solution:** Leave both empty, and use `dateRange`, e.g. `LAST_30_DAYS`.

#### `Field 'sort' could not be found in request message`

**Cause:** `sort` is broken in the node. Google does not know this setting.

**Solution:** Leave `sort` empty, and sort the rows in a later node.

#### The report has no rows

**Cause:** There is no data for this period.

**Solution:** Choose a longer period, and check that your site shows ads.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google Analytics](/docs/google-analytics) - Read the visitors of your website or app
- [Schedule Trigger](/docs/schedule-trigger) - Create the report at regular times

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-29 | Initial release |

<!-- /SECTION: changelog -->
