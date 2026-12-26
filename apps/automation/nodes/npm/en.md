---
node_id: "npm"
title: "NPM Registry"
description: "Read the details, the versions, the tags and the downloads of npm packages, search the registry, and change the distribution tags of your own packages."
category: "DevOps & Cloud Management"
subcategory: "Developer Tools"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - npm
  - javascript
  - packages
  - registry
related_nodes:
  - function
  - slack-action
  - schedule-trigger
  - google-sheets-values
---

<!-- SECTION: header -->
# NPM Registry

> **Category:** DevOps & Cloud Management | **Subcategory:** Developer Tools | **Type:** Action Node

Work with the [npm registry](https://www.npmjs.com), where JavaScript packages are published.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each run does one operation on one package, or one search. Reading public packages needs no account. A token is needed only to change the tags of your packages, or to read private packages.

### Key Features

- **Package:** Read the details and the versions of a package, and search the registry
- **Distribution tags:** Read, set and remove the tags such as `latest`, `beta` or `next`
- **Downloads:** Get the number of downloads for the last day, week, month or year

### Use Cases

- Send a message to the team when a package that you use has a new version
- Follow the downloads of your packages every week in a spreadsheet
- Move the `latest` tag to a new version after the tests pass

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **NPM Registry** node and a **Log** node to the canvas, and connect them in this order.
2. Open the **NPM Registry** node. In **Resource**, choose `Download`. In **Data** → **Download**, type `react` in **Package Name**.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows the downloads of the last month.

### Get a Token

A token is needed only for `Update Tag`, `Delete Tag` and private packages.

1. Sign in to [npmjs.com](https://www.npmjs.com), click your picture, then **Access Tokens**.
2. Click **Generate New Token** → **Granular Access Token**. Give it the **Read and write** permission on your packages.
3. Copy the token, and save it in the Fusion **Secrets**.

When your account asks for a code at each publication (two-factor authentication), type the 6-digit code of your authenticator app in **NPM OTP**. The code changes every 30 seconds, so type a fresh one before each run.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| NPM Token | `npmToken` | `string` | For tags and private packages | — | Your npm access token |
| NPM OTP | `npmOtp` | `string` | ❌ No | — | The 6-digit code of two-factor authentication |
| Resource | `resource` | `string` | ✅ Yes | `Package` | `Package`, `Distribution Tag` or `Download` |
| Package Operation | `packageOperation` | `string` | For `Package` | `Get Package Metadata` | `Get Package Metadata`, `Get Package Versions` or `Search Packages` |
| Distribution Tag Operation | `distTagOperation` | `string` | For `Distribution Tag` | `Get All Tags` | `Get All Tags`, `Update Tag` or `Delete Tag` |
| Download Operation | `downloadOperation` | `string` | For `Download` | `Get Package Downloads` | `Get Package Downloads` |
| Data | `data` | `object` | ✅ Yes | — | The fields of the chosen resource: see below |

### Operations

| Resource | Operation | What it does | Fields to fill in |
|----------|-----------|--------------|-------------------|
| `Package` | `Get Package Metadata` | Read the description, the license, the latest version and the dates of a package | **Package Name** |
| `Package` | `Get Package Versions` | List all the versions, or read one version | **Package Name** |
| `Package` | `Search Packages` | Search the registry | **Query** |
| `Distribution Tag` | `Get All Tags` | Read the tags and their versions | **Package Name** |
| `Distribution Tag` | `Update Tag` | Point a tag to a version | **Package Name**, **Tag**, **Version**, and a token |
| `Distribution Tag` | `Delete Tag` | Remove a tag | **Package Name**, **Tag**, and a token |
| `Download` | `Get Package Downloads` | Count the downloads of a period | **Package Name** |

### Data → Package

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Package Name | `packageName` | `string` | Except to search | — | The name of the package: `react` or `@types/node` |
| Version | `version` | `string` | ❌ No | — | With `Get Package Versions`: read only this version, such as `18.3.1` |
| Include Readme | `includeReadme` | `boolean` | ❌ No | `false` | With `Get Package Metadata`: add the README text |
| Include Version Details | `includeVersionDetails` | `boolean` | ❌ No | `false` | With `Get Package Versions`: return each version as `{ version, publishedAt, details }`, where `details` is its `package.json` |
| Query | `query` | `string` | To search | — | The words to search for |
| Size | `size` | `number` | ❌ No | `20` | The number of results, from 1 to 250 |
| From | `from` | `number` | ❌ No | `0` | The number of results to skip, for the next page |
| Quality Weight | `quality` | `number` | ❌ No | — | From 0 to 1: the weight of the quality in the order |
| Popularity Weight | `popularity` | `number` | ❌ No | — | From 0 to 1: the weight of the popularity in the order |
| Maintenance Weight | `maintenance` | `number` | ❌ No | — | From 0 to 1: the weight of the maintenance in the order |

### Data → Distribution Tag

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Package Name | `packageName` | `string` | ✅ Yes | — | The name of the package |
| Tag | `tag` | `string` | For update and delete | — | The tag: `latest`, `beta`, `next` |
| Version | `version` | `string` | For update | — | The version that the tag points to: `2.1.0`. It must be published already |
| Operation OTP | `otp` | `string` | ❌ No | — | A 6-digit code for this run only. Without it, **NPM OTP** is used |

### Data → Download

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Package Name | `packageName` | `string` | ✅ Yes | — | The name of the package |
| Period | `period` | `string` | ❌ No | `last-month` | `last-day`, `last-week`, `last-month` or `last-year` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. A field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result of the operation |
| `error` | `Error` | A field is missing, the package does not exist, or npm refused the request |

### Output Structure

**`Get Package Metadata`:**

```json
{
  "package": {
    "name": "dayjs",
    "description": "2KB immutable date time library alternative to Moment.js with the same modern API ",
    "homepage": "https://day.js.org",
    "repository": { "url": "git+https://github.com/iamkun/dayjs.git", "type": "git" },
    "license": "MIT",
    "maintainers": [{ "name": "iamkun", "email": "kunhello@outlook.com" }],
    "keywords": ["dayjs", "date", "time", "immutable", "moment"]
  },
  "versions": {
    "latest": "1.11.23",
    "count": 136,
    "distTags": { "alpha": "2.0.0-alpha.4", "latest": "1.11.23" }
  },
  "time": {
    "created": "2018-04-10T01:31:28.265Z",
    "modified": "2026-08-17T11:52:35.546Z",
    "latest": "2026-08-17T11:52:35.217Z"
  }
}
```

With **Include Readme**, the README is in `readme`.

**`Get Package Versions`:** all the version numbers, the newest first.

```json
{
  "packageName": "is-odd",
  "latestVersion": "3.0.1",
  "distTags": { "latest": "3.0.1" },
  "versionCount": 7,
  "versions": ["3.0.1", "3.0.0", "2.0.0", "1.0.0", "0.1.2", "0.1.1", "0.1.0"]
}
```

With **Version**, the result has `requestedVersion` and the `package.json` of this version in `version`.

**`Search Packages`:**

```json
{
  "query": "date library",
  "total": 539757,
  "size": 1,
  "from": 0,
  "results": [
    {
      "package": {
        "name": "xdate",
        "version": "0.8.3",
        "description": "A Modern JavaScript Date Library",
        "date": "2024-07-31T03:09:22.980Z",
        "links": { "npm": "https://www.npmjs.com/package/xdate" }
      },
      "score": { "final": 400.27, "quality": 1, "popularity": 1, "maintenance": 1, "searchScore": 400.27 }
    }
  ]
}
```

**`Get All Tags`:**

```json
{
  "packageName": "react",
  "tags": { "latest": "19.3.1", "next": "19.3.0-canary-d5736f09-20260507", "rc": "19.0.0-rc.1" }
}
```

**`Update Tag` and `Delete Tag`:** `{ "success": true, "packageName": "...", "tag": "beta", ... }`.

**`Get Package Downloads`:**

```json
{
  "packageName": "dayjs",
  "period": "last-week",
  "downloads": 115541647,
  "start": "2026-12-18",
  "end": "2026-12-24"
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Read the Latest Version of a Package

| Field | Value |
|-------|-------|
| Resource | `Package` |
| Package Operation | `Get Package Metadata` |
| Data → Package → Package Name | `express` |

The latest version is in `versions.latest`, and its date in `time.latest`.

---

### Example: Search Packages

| Field | Value |
|-------|-------|
| Resource | `Package` |
| Package Operation | `Search Packages` |
| Data → Package → Query | `pdf generator` |
| Data → Package → Size | `5` |

For the next 5 results, set **From** to `5`.

---

### Example: Move `latest` to a New Version

| Field | Value |
|-------|-------|
| NPM Token | Your token, from the **Secrets** |
| Resource | `Distribution Tag` |
| Distribution Tag Operation | `Update Tag` |
| Data → Distribution Tag → Package Name | `@my-company/ui` |
| Data → Distribution Tag → Tag | `latest` |
| Data → Distribution Tag → Version | `2.1.0` |

---

### Example: Downloads of the Last Year

| Field | Value |
|-------|-------|
| Resource | `Download` |
| Download Operation | `Get Package Downloads` |
| Data → Download → Package Name | `@types/node` |
| Data → Download → Period | `last-year` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Weekly downloads of an npm package
```

Start the workflow and click the **Manual Trigger**. The NPM Registry node counts the downloads of `dayjs` in the last week, the **Function** node writes the number with commas, and the **Log** node shows it. No token is needed.

### Common Patterns

- **New version alert:** Schedule Trigger → NPM Registry (`Get Package Metadata`) → If-Else on `versions.latest` → Slack
- **Downloads report:** Schedule Trigger → NPM Registry (`Get Package Downloads`) → Google Sheets Values

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### A private package is "not found"

**Cause:** npm answers "not found" when the token is missing or cannot read the package.

**Solution:** Fill in **NPM Token** with a token that can read this package.

#### `Update Tag` asks for a code

**Cause:** Your account or the package asks for two-factor authentication.

**Solution:** Type a fresh 6-digit code in **NPM OTP** or **Operation OTP**, then run the workflow right away.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `NPM resource not found.` | The package, or the tag, does not exist, or the token cannot read it | Check the name, with its scope such as `@types/` |
| `Version` … `not found for package` | The package does not have this version | Check the number with `Get Package Versions` |
| `is required for` | A field of the operation is empty, such as `packageName is required for Get Package Metadata.` | Fill in the field named in the message |
| `NPM token is required for this operation.` | `Update Tag` or `Delete Tag` without a token | Fill in **NPM Token** |
| `NPM authentication failed (401).` | The token is wrong or expired | Create a new token |
| `NPM OTP must be a 6-digit code.` | The code is not 6 digits | Type the code of your authenticator app |
| `size must be between 1 and 250.` | **Size** is out of range | Type a number from 1 to 250 |
| `must be between 0 and 1.` | A weight is out of range | Type a number from 0 to 1, such as `0.5` |
| `NPM API rate limit reached.` | Too many requests in a short time | Wait a few minutes |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Function](/docs/function) - Keep only the values that you need
- [Schedule Trigger](/docs/schedule-trigger) - Check the packages every day or week
- [Slack](/docs/slack-action) - Send the news to the team
- [Google Sheets Values](/docs/google-sheets-values) - Save the downloads in a spreadsheet

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
