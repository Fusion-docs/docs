---
node_id: "bamboo-hr"
title: "BambooHR"
description: "Read, create and update the employees of BambooHR, and run its reports."
category: "Business & Commerce"
subcategory: "E-Commerce"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - bamboohr
  - hr
  - employees
  - reports
related_nodes:
  - http-request
  - function
  - google-sheets-values
  - slack-action
---

<!-- SECTION: header -->
# BambooHR

> **Category:** Business & Commerce | **Subcategory:** E-Commerce | **Type:** Action Node

Work with the employees and the reports of [BambooHR](https://www.bamboohr.com), a service to manage the staff of a company.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Each node does one operation: list the employees, add an employee, run a report, and so on.

### Key Features

- **Employees:** List, search, read, create and update them
- **Directory:** Read the staff directory of the company
- **Reports:** Get a saved report as data, CSV, Excel or PDF

### Use Cases

- Add a new employee when a candidate is hired
- Copy the list of employees to a spreadsheet
- Send a report to the HR team every month

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, a **BambooHR** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **BambooHR** node. Fill in **API URL** and **API Key**. In **Resource**, choose `Employee`, then the operation `List employees`.
3. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows your employees.

### Get Your API URL and Key

1. Sign in to BambooHR. The address in your browser starts with the **API URL**, such as `https://yourcompany.bamboohr.com`.
2. Click your name at the bottom left, then **API Keys**. When this menu is missing, ask your BambooHR administrator.
3. Create a key and copy it.

The node sees and changes only what the user of this key can see and change.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API URL | `apiUrl` | `string` | ✅ Yes | — | The address of your BambooHR: `https://yourcompany.bamboohr.com` |
| API Key | `apiKey` | `string` | ✅ Yes | — | Your API key |
| Resource | `resource` | `string` | ✅ Yes | `Company` | `Employee` or `Company` |
| Employee Operation | `employeeOperation` | `string` | For `Employee` | `Retrieve employee` | What to do: see the table below |
| Company Operation | `companyOperation` | `string` | For `Company` | `Retrieve company report` | What to do: see the table below |
| Data | `data` | `object` | ✅ Yes | — | The fields of the chosen operation: see the sections below |

### Operations

| Resource | Operation | What it does | Fields to fill in |
|----------|-----------|--------------|-------------------|
| `Employee` | `List employees` | List or search the employees | All optional |
| `Employee` | `Retrieve employee` | Read an employee | **Employee ID**, **Fields** |
| `Employee` | `Retrieve employee directory` | Read the staff directory | All optional |
| `Employee` | `Create employee` | Add an employee | **First Name**, **Last Name** |
| `Employee` | `Update employee` | Change an employee | **Employee ID** and the fields to change |
| `Company` | `Retrieve company report` | Run a saved report | **Report ID** |
| `Company` | `Get Company Information` | Read the name, the address and the phone of the company | — |

To work with files, use an **HTTP Request** node with the [BambooHR API](https://documentation.bamboohr.com/reference).

### List Employees

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| List Fields | `listFields` | `string` | ❌ No | — | More fields to return, separated by commas: `workEmail,mobilePhone` |
| Sort | `sort` | `string` | ❌ No | — | `employeeId`, `firstName`, `lastName`, `preferredName`, `jobTitleName` or `status`. Add `-` for the reverse order: `-lastName` |
| Filter | `filter` | `object` | ❌ No | — | Which employees to return: see below |
| Page | `page` | `object` | ❌ No | — | How many employees to return: see below |

**Filter** accepts these names. An employee must match all of them.

| Name | Description | Example |
|------|-------------|---------|
| `firstName` | A part of the first name | `Char` |
| `lastName` | A part of the last name | `Abbott` |
| `jobTitleName` | A part of the job title | `Accountant` |
| `status` | `active` or `inactive` | `active` |
| `ids` | The numbers of the employees, separated by commas | `4,5,6` |

**Page** accepts these names:

| Name | Description |
|------|-------------|
| `limit` | The number of employees to return: `250` by default, `2500` at most |
| `after` | The `nextCursor` of the last result, to get the next page |
| `before` | The `prevCursor` of the last result, to go back. Do not use it with `after` |

### Retrieve Employee

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Employee ID | `employeeId` | `string` | ✅ Yes | — | The number of the employee. `0` is the owner of the API key |
| Fields | `fields` | `string` | ❌ No | `firstName,lastName` | The fields to return, separated by commas, 400 at most. See the [field names](https://documentation.bamboohr.com/docs/list-of-field-names) |
| Only Current | `onlyCurrent` | `boolean` | ❌ No | `true` | Turn it off to also get the changes planned for a future date |
| Accept Header | `accept` | `string` | ❌ No | `application/json` | `application/json` for data, `application/xml` for an XML text |

**Employee ID** is the `employeeId` of `List employees`. It is not the **Employee #** shown in BambooHR.

### Retrieve Employee Directory

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Directory Only Current | `directoryOnlyCurrent` | `boolean` | ❌ No | `true` | Turn it off to also get the employees who start later |
| Directory Accept Header | `directoryAccept` | `string` | ❌ No | `application/json` | `application/json` for data, `application/xml` for an XML text |

### Create and Update an Employee

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Employee ID | `employeeId` | `string` | To update | — | The number of the employee |
| First Name | `firstName` | `string` | To create | — | The first name |
| Last Name | `lastName` | `string` | To create | — | The last name |
| Work Email | `workEmail` | `string` | ❌ No | — | The work email |
| Job Title | `jobTitle` | `string` | ❌ No | — | The job: `Accountant` |
| Department | `department` | `string` | ❌ No | — | A department that exists in BambooHR |
| Division | `division` | `string` | ❌ No | — | A division that exists in BambooHR |
| Location | `location` | `string` | ❌ No | — | A location that exists in BambooHR |
| Hire Date | `hireDate` | `string` | ❌ No | — | The first day of work: `2026-12-01` |
| Mobile Phone | `mobilePhone` | `string` | ❌ No | — | The mobile phone |
| Home Phone | `homePhone` | `string` | ❌ No | — | The home phone |
| Work Phone | `workPhone` | `string` | ❌ No | — | The work phone |
| Address Line 1 | `address1` | `string` | ❌ No | — | The street |
| City | `city` | `string` | ❌ No | — | The city |
| State/Province | `state` | `string` | ❌ No | — | The state or the province |
| ZIP/Postal Code | `zipcode` | `string` | ❌ No | — | The postal code |
| Country | `country` | `string` | ❌ No | — | The name of the country in English: `Morocco` |
| Custom Fields | `customFields` | `object` | ❌ No | — | Other fields, with their BambooHR names: see the examples |

An update changes only the fields that you fill in.

### Retrieve Company Report

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Report ID | `reportId` | `string` | ✅ Yes | — | The number of the report: see the examples |
| Format | `format` | `string` | ❌ No | — | `json`, `xml`, `csv`, `xls` or `pdf` |
| Duplicate Filtering (fd) | `fd` | `string` | ❌ No | — | `yes` removes the duplicates, `no` keeps all the lines |
| Only Current | `onlyCurrent` | `boolean` | ❌ No | `true` | Turn it off to also get the old and the future values |
| Accept Header | `accept` | `string` | ❌ No | — | Used only when **Format** is empty. Without both, the result is `json` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. The values are read from the fields, and a field can use the result of the previous step with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The answer of BambooHR, in `data` |
| `error` | `Error` | A field is missing or wrong, or BambooHR refused the request |

### Output Structure

The answer of BambooHR is always in `data`. The other fields repeat your request.

**`List employees`:** the employees are in `data.data`.

```json
{
  "sort": "lastName",
  "filter": { "status": "active" },
  "page": { "limit": 20 },
  "status": 200,
  "data": {
    "data": [
      {
        "employeeId": "4",
        "firstName": "Charlotte",
        "lastName": "Abbott",
        "preferredName": null,
        "jobTitleName": "Sr. HR Administrator",
        "status": "Active",
        "workEmail": "charlotte@example.com"
      }
    ],
    "meta": {
      "total": 109,
      "page": { "limit": 20, "nextCursor": "eyJuZXh0RW1wbG95ZWUiOjd9", "prevCursor": null }
    }
  }
}
```

**`Retrieve employee`:** the fields that you asked for.

```json
{
  "employeeId": "4",
  "fields": "firstName,lastName,city",
  "status": 200,
  "data": { "id": "4", "firstName": "Charlotte", "lastName": "Abbott", "city": "Rabat" }
}
```

**`Create employee` and `Update employee`:**

```json
{
  "success": true,
  "data": { "id": "121", "firstName": "Sara", "lastName": "Alami", "status": "Active" }
}
```

**`Retrieve employee directory`:** the employees are in `data.employees`.

**`Retrieve company report`:** it depends on **Format**.

| Format | Result |
|--------|--------|
| `json` | The lines are in `data.employees`, and the columns in `data.fields` |
| `csv`, `xml` | A text in `data` |
| `pdf`, `xls` | The file is in `data.base64`, and its size in `data.byteLength` |

**`Get Company Information`:** `data` has `legalName`, `displayName`, `address`, `phone`, `domain` and `timezone`.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Find the Active Employees with a Name

| Field | Value |
|-------|-------|
| Resource | `Employee` |
| Employee Operation | `List employees` |
| Employee → List Fields | `workEmail` |
| Employee → Filter | `lastName`: `Abbott`, and `status`: `active` |

---

### Example: Add an Employee

| Field | Value |
|-------|-------|
| Resource | `Employee` |
| Employee Operation | `Create employee` |
| Employee → First Name | `Sara` |
| Employee → Last Name | `Alami` |
| Employee → Work Email | `sara@example.com` |
| Employee → Job Title | `Accountant` |
| Employee → Country | `Morocco` |

The number of the new employee is in `data.id`.

---

### Example: Make an Employee Inactive

| Field | Value |
|-------|-------|
| Resource | `Employee` |
| Employee Operation | `Update employee` |
| Employee → Employee ID | `121` |
| Employee → Custom Fields | `status`: `Inactive` |

**Custom Fields** accepts any field of BambooHR, such as `preferredName`. Use the name from the [field names](https://documentation.bamboohr.com/docs/list-of-field-names).

---

### Example: Find the Number of a Report

**Report ID** is the legacy number of the report. An **HTTP Request** node shows these numbers:

| Field | Value |
|-------|-------|
| URL | `https://yourcompany.bamboohr.com/api/v1/custom-reports/legacy-id-map` |
| Method | `GET` |
| Authentication | `basic` |
| Username | Your API key |
| Password | `x` |

Use a `legacyReportId` of the result in **Report ID**.

A report without a legacy number is read with the same **HTTP Request** node, and one of these addresses:

| URL | Result |
|-----|--------|
| `https://yourcompany.bamboohr.com/api/v1/custom-reports` | The list of the reports, with their `id` and `name` |
| `https://yourcompany.bamboohr.com/api/v1/custom-reports/1` | The lines of the report whose `id` is `1` |

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: List the active employees of BambooHR
```

Type your own API URL and key, then start the workflow and click the **Manual Trigger**. The **Function** node keeps the number, the name, the job and the email of each employee, and the **Log** node shows them.

### Common Patterns

- **New employee:** Webhook Trigger → BambooHR (`Create employee`) → Slack message to the team
- **Staff list:** Schedule Trigger → BambooHR (`List employees`) → Function → Google Sheets

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The department stays empty

**Cause:** BambooHR ignores a department that does not exist, without an error.

**Solution:** Create it in BambooHR first, and type the same name.

#### A field is missing in the result

**Cause:** BambooHR leaves out the names that it does not know.

**Solution:** Check the name in the [field names](https://documentation.bamboohr.com/docs/list-of-field-names), with the same capital letters.

#### The list does not have all the employees

**Cause:** A result has 250 employees by default.

**Solution:** Set `limit` in **Page**. For the next page, put the `nextCursor` of the result in `after`.

### Error Reference

| Message contains | Cause | Solution |
|------------------|-------|----------|
| `401 Unauthorized` | The API key is wrong | Create a new key in BambooHR |
| `403 Forbidden` | The user of the key does not have this permission, or a wrong key was used too many times | Check the permissions of this user. After several wrong keys, wait before you try again |
| `404 Not Found` | The employee or the report does not exist, or the API URL is wrong | Check the number and the address |
| `400 Bad Request` | BambooHR refused a value, such as an unknown country | Check the values, one field at a time |
| `employeeId is required` | **Employee ID** is empty | Fill it in |
| `reportId is required` | **Report ID** is empty | Fill it in |
| `reportId must be a positive integer` | **Report ID** is not a number | Type only the number |
| `firstName is required`, `lastName is required` | The name is empty | Fill it in |
| `requires at least one field to update` | No field to change is filled in | Fill in at least one field |
| `sort can only use` | **Sort** has another field | Use one of the fields in the table of **Sort** |
| `filter.status must be active or inactive` | The status is wrong in **Filter** | Type `active` or `inactive` |
| `page.after and page.before are mutually exclusive` | **Page** has both | Keep only one |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Call the other parts of the BambooHR API
- [Function](/docs/function) - Change the data with your own code
- [Google Sheets Values](/docs/google-sheets-values) - Save the employees in a spreadsheet
- [Slack](/docs/slack-action) - Send a message to the team

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
