---
node_id: "google-analytics"
title: "Google Analytics"
description: "Read the reports of a Google Analytics 4 property."
category: "Web Search & Information"
subcategory: "Search & Reference"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - google
  - analytics
  - ga4
  - reports
  - visitors
related_nodes:
  - google-big-query-project
  - schedule-trigger
  - split-out
---

<!-- SECTION: header -->
# Google Analytics

> **Category:** Web Search & Information | **Subcategory:** Search & Reference | **Type:** Action Node

Read the reports of a Google Analytics 4 property: visitors, countries, pages and more.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **Google Analytics** node asks Google Analytics 4 (GA4) for a report and returns the numbers. In a report, a **metric** is a number, such as `activeUsers`. A **dimension** is a way to group it, such as `country`.

### Use Cases

- Send the number of visitors to your team each week
- See which countries your visitors come from
- Watch the people on your website at this moment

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

1. In the [Google Cloud console](https://console.cloud.google.com/), choose your project and enable the [Google Analytics Data API](https://console.cloud.google.com/apis/library/analyticsdata.googleapis.com).
2. Set up the consent screen as **External**, and add your own address under **Test users**.
3. Under **Clients**, create a client of the type **Web application**. Add this **Authorized redirect URI**:

   ```
   https://developers.google.com/oauthplayground
   ```

4. Copy the **Client ID** and the **Client Secret**.
5. Open the [OAuth Playground](https://developers.google.com/oauthplayground/). In its settings, tick **Use your own OAuth credentials** and paste both values.
6. Enter this scope, authorize it with the account that can see your property, and exchange the code for tokens:

   ```
   https://www.googleapis.com/auth/analytics.readonly
   ```

7. Copy the **Refresh token**. In the node, set `redirectUri` to the address of step 3.

While the consent screen is in **Testing** mode, the refresh token expires after 7 days.

### Property

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `property` | `string` | ✅ Yes | — | `properties/` followed by your Property ID, e.g. `properties/123456789` |

In Google Analytics, open **Admin**, then the settings of the property. The [Property ID](https://developers.google.com/analytics/devguides/reporting/data/v1/property-id) contains only digits. It is not the ID that starts with `G-`.

> **Note:** The node does not mark `property` as required, but Google needs it. The [Google demo account](https://support.google.com/analytics/answer/6367342) does not work with this API.

### Operations

| Operation | What it does | Field to fill in |
|---|---|---|
| `runReport` | Reads one report. This is the default operation | `reportRequest` |
| `batchRunReports` | Reads up to [5 reports](https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1beta/properties/batchRunReports) at once | `batchReportRequests` |
| `runRealtimeReport` | Shows the activity of this moment | `realtimeReportRequest` |
| `runPivotReport` | Reads a report as a cross table | `pivotReportRequest` |
| `batchRunPivotReports` | Reads several cross tables at once | `batchPivotReportRequests` |
| `checkCompatibility` | Lists the dimensions and metrics, and tells which ones you can add to a report | `compatibilityRequest` |
| `listAudienceExports` | Lists the audience exports | `audienceExportListParams` (optional) |
| `createAudienceExport` | Starts an export of the users of an audience | `audienceExportData` |
| `getAudienceExport` | Reads the state of an export | `audienceExportName` |
| `queryAudienceExport` | Reads the users of an export | `audienceExportName`, `audienceExportQueryParams` |

> ⚠️ When you change the operation, the node empties the fields of the previous one.

`createAudienceExport`, `getAudienceExport` and `queryAudienceExport` were not tested, because our test property had no audience to export.

### Fields of a Report

| Field | Type | Description |
|---|---|---|
| `dateRanges` | `array` | Periods, with `startDate` and `endDate`. Use `2026-12-28`, `today`, `yesterday` or `7daysAgo` |
| `dimensions` | `array` | Ways to group the numbers, each with a `name` |
| `metrics` | `array` | Numbers to read, each with a `name` |
| `dimensionFilter`, `metricFilter` | `any` | Conditions to keep only some rows |
| `orderBys` | `array` | Order of the rows |
| `limit`, `offset` | `number` | Number of rows to read, and number of rows to skip |
| `metricAggregations` | `array` | Totals to add to the report |
| `currencyCode` | `string` | Currency for the amounts, e.g. `EUR` |
| `cohortSpec` | `any` | Settings for groups of users |
| `keepEmptyRows` | `boolean` | Keep the rows where all numbers are 0 |
| `returnPropertyQuota` | `boolean` | Show how much of your Google quota is left |

Find the names in the [list of dimensions and metrics](https://developers.google.com/analytics/devguides/reporting/data/v1/api-schema). `runRealtimeReport` uses [a shorter list](https://developers.google.com/analytics/devguides/reporting/data/v1/realtime-api-schema), and has `minuteRanges` instead of `dateRanges`.

In `runPivotReport`, the `pivots` field is required too. Each pivot is a JSON object, e.g. `{"fieldNames":["country"],"limit":5}`.

### Fields of an Audience Export

| Field | Type | Description |
|---|---|---|
| `audienceExportName` | `string` | Name of the export, e.g. `properties/123456789/audienceExports/123` |
| `audienceExportData` | `object` | `audience`, `audienceDisplayName` and `dimensions` |
| `audienceExportQueryParams` | `object` | `limit` and `offset` |
| `audienceExportListParams` | `object` | `pageSize` and `pageToken` |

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
| `success` | `object` | The answer from Google Analytics |
| `error` | `Error` | Google refused the request, or a setting is wrong |

| Operation | Content of `success` |
|---|---|
| `runReport`, `runRealtimeReport` | `dimensionHeaders`, `metricHeaders`, and `rows` when there is data |
| `runPivotReport` | The same, with `pivotHeaders` |
| `batchRunReports` | `reports`: a list of reports |
| `batchRunPivotReports` | `pivotReports`: a list of reports |
| `checkCompatibility` | `dimensionCompatibilities`, and the same for the metrics. This answer is long |
| `listAudienceExports` | `{}` when there is no export |

If there is no visitor in the period, the `rows` field is missing. We tested the node with a new property without visitors, so the examples below have no rows.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The login values are left out of these examples.

### Example: Visitors by Country

```json
{
  "operation": "runReport",
  "property": "properties/123456789",
  "reportRequest": {
    "dateRanges": [
      {
        "startDate": "7daysAgo",
        "endDate": "today"
      }
    ],
    "dimensions": [
      {
        "name": "country"
      }
    ],
    "metrics": [
      {
        "name": "activeUsers"
      }
    ],
    "limit": 10
  }
}
```

**Output** (no visitor in the period):

```json
{
  "dimensionHeaders": [
    {
      "name": "country"
    }
  ],
  "metricHeaders": [
    {
      "name": "activeUsers",
      "type": "TYPE_INTEGER"
    }
  ],
  "metadata": {
    "currencyCode": "USD",
    "timeZone": "America/Los_Angeles"
  },
  "kind": "analyticsData#runReport"
}
```

### Example: Visitors at This Moment

```json
{
  "operation": "runRealtimeReport",
  "property": "properties/123456789",
  "realtimeReportRequest": {
    "dimensions": [
      {
        "name": "country"
      }
    ],
    "metrics": [
      {
        "name": "activeUsers"
      }
    ]
  }
}
```

**Output** (no visitor at this moment):

```json
{
  "dimensionHeaders": [
    {
      "name": "country"
    }
  ],
  "metricHeaders": [
    {
      "name": "activeUsers",
      "type": "TYPE_INTEGER"
    }
  ],
  "kind": "analyticsData#runRealtimeReport"
}
```

### Example: Cross Table

```json
{
  "operation": "runPivotReport",
  "property": "properties/123456789",
  "pivotReportRequest": {
    "dateRanges": [
      {
        "startDate": "7daysAgo",
        "endDate": "today"
      }
    ],
    "dimensions": [
      {
        "name": "country"
      }
    ],
    "metrics": [
      {
        "name": "activeUsers"
      }
    ],
    "pivots": [
      {
        "fieldNames": [
          "country"
        ],
        "limit": 5
      }
    ]
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Read a Google Analytics report
```

1. Open the **Google Analytics** node and fill in `clientId`, `clientSecret` and `refreshToken`.
2. Put your own Property ID in `property`, and save.
3. Start the workflow and fire the **Manual Trigger**.

The **Log** node shows the active users of the last 7 days, by country.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `User does not have sufficient permissions for this property`

**Cause:** The Property ID is wrong, or the account you used for the token cannot see this property.

**Solution:** Check the number in `property`. If it is correct, create the refresh token again with the right account.

#### `All defined dimensions must be used`

**Cause:** In a pivot report, a dimension is not in any pivot.

**Solution:** Add the name of each dimension to `fieldNames` in `pivots`.

#### The report has no `rows`

**Cause:** There is no visitor in the period, or the property is new.

**Solution:** Try a longer period, and check that you see visitors in Google Analytics.

#### The node stops working after 7 days

**Cause:** Your consent screen is in **Testing** mode, so the refresh token has expired.

**Solution:** Create a new refresh token.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Google BigQuery - Project](/docs/google-big-query-project) - Uses the same type of Google login
- [Schedule Trigger](/docs/schedule-trigger) - Read a report at regular times
- [Split Out](/docs/split-out) - Handle the rows one by one

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
