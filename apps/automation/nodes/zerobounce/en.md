---
node_id: "zerobounce"
title: "ZeroBounce"
description: "Check if an email address is valid, and see your ZeroBounce credits and API usage."
category: "communication-messaging"
subcategory: "email"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - zerobounce
  - email
  - validation
  - verification
  - bounce
  - spam
related_nodes:
  - manual-trigger
  - log
  - if-else
  - validate-email
---

<!-- SECTION: header -->
# ZeroBounce

> **Category:** Communication & Messaging | **Subcategory:** Email | **Type:** Action Node

Check if an email address can receive mail before you send to it: valid, invalid, disposable, spam trap or catch-all. The node uses the [ZeroBounce](https://www.zerobounce.net) API and needs a ZeroBounce API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

Give the node an email address. It returns a `status`, such as `valid` or `invalid`, a `sub_status` that tells why, and details about the address, on the `success` output.

### Key Features

- **Real check of the mailbox:** ZeroBounce checks the syntax, the domain, the mail server and the mailbox
- **Risky addresses:** Finds disposable addresses, spam traps, abuse and role addresses such as `info@`
- **Typo fixes:** `did_you_mean` suggests the right address when there is a typo
- **Credits and usage:** See the credits left and your API statistics between two dates
- **Any other endpoint:** **Make an API Call** reaches every ZeroBounce endpoint, with your key already added

### Use Cases

- Check the email of each new sign-up before you add it to a mailing list
- Clean a contact list before a campaign
- Stop a workflow when an address is disposable or a spam trap
- Get a warning when your ZeroBounce credits are low

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Get your API key: see [Get the API Key](#get-the-api-key).
2. Drag a **Manual Trigger**, a **ZeroBounce** and a **Log** node to the canvas, and connect them in this order, from each `success` output.
3. In **ZeroBounce**, paste the key in **API Key** and keep **Operation** on `validateEmail`.
4. In **Email Address**, type `valid@example.com`. This test address costs no credit.
5. Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `"status": "valid"`.

### Get the API Key

1. Create an account on [zerobounce.net](https://www.zerobounce.net) and log in.
2. Open the **API** page of your account. A key named **Master Key** is already there. You can also click **Create a new API Key**.
3. Copy the key.
4. Save it as a Fusion secret, and choose the secret in **API Key** with **Expression**.

Each check of an address costs 1 credit. A result `unknown` costs no credit, and the [test addresses](#test-addresses) cost none. **Get Credit Balance** and **Get API Usage** are free. See [ZeroBounce pricing](https://www.zerobounce.net/pricing).

If you add **Whitelisted IPs** to the key in ZeroBounce, add the IP address of the server that runs Fusion, or the calls are refused.

### Operations

| Operation | In Make | What it does | Fields used |
|-----------|---------|--------------|-------------|
| `validateEmail` | Validate Emails | Checks one email address | Email Address, IP Address, Timeout |
| `getCreditBalance` | Get Credit Balance | Returns the credits left | — |
| `getApiUsage` | Get API Usage | Returns how many addresses were checked, by status, between two dates | Start Date, End Date |
| `makeApiCall` | Make an API Call | Calls any ZeroBounce endpoint | URL, Method, Headers, Query String, Body |

### Main Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| API Key | `apiKey` | `string` | ✅ Yes | — | Your ZeroBounce API key |
| Region | `region` | `string` | — | `default` | ZeroBounce servers to use: `default`, `us` (servers in the USA only) or `eu` (servers in the EU) |
| Operation | `operation` | `string` | ✅ Yes | `validateEmail` | `validateEmail`, `getCreditBalance`, `getApiUsage` or `makeApiCall` |
| Email Address | `email` | `string` | With `validateEmail` | — | The address to check |
| IP Address | `ipAddress` | `string` | — | — | IP address the person signed up from. Adds `country`, `region`, `city` and `zipcode` to the result |
| Timeout (seconds) | `timeout` | `number` | — | `30` | Longest time for the check, from 3 to 60 seconds. When it is reached, the result is `unknown` / `greylisted` |
| Start Date | `startDate` | `string` | With `getApiUsage` | — | First day, as `yyyy-mm-dd` |
| End Date | `endDate` | `string` | With `getApiUsage` | — | Last day, as `yyyy-mm-dd` |
| URL | `url` | `string` | With `makeApiCall` | — | Path after `https://api.zerobounce.net`, such as `/v2/getcredits` |
| Method | `method` | `string` | — | `GET` | `GET`, `POST`, `PUT`, `PATCH` or `DELETE` |
| Headers | `headers` | `array` | — | — | Extra headers, one **Key** and **Value** per row |
| Query String | `queryString` | `array` | — | — | Query parameters, one **Key** and **Value** per row. The API key is added for you |
| Body | `body` | `string` | — | — | Request body, such as `email=name@example.com`. Not sent with `GET` |

The form only shows the fields of the selected operation. **Region** and **Timeout** are not in the Make module.

### Status Values

| `status` | Meaning | Send to it? |
|----------|---------|-------------|
| `valid` | The mailbox exists | Yes |
| `invalid` | The address cannot receive mail. `sub_status` says why, such as `mailbox_not_found` or `failed_syntax_check` | No |
| `catch-all` | The domain accepts every address, so the mailbox cannot be checked | At your own risk |
| `unknown` | The mail server did not answer, for example `greylisted` or `mail_server_temporary_error`. No credit is used | Try again later |
| `spamtrap` | A trap address used to catch spammers | No |
| `abuse` | The owner often marks emails as spam | No |
| `do_not_mail` | Valid, but risky: `disposable`, `toxic`, `role_based` (such as `info@`), `global_suppression`, `possible_trap` | No |

### Test Addresses

These addresses at `example.com` return a fixed result and use no credit. The API key is still needed.

| Address | `status` | `sub_status` |
|---------|----------|--------------|
| `valid@example.com` | `valid` | — |
| `invalid@example.com` | `invalid` | `mailbox_not_found` |
| `possible_typo@example.com` | `invalid` | `possible_typo` |
| `catch_all@example.com` | `catch-all` | — |
| `unknown@example.com` | `unknown` | `mail_server_temporary_error` |
| `greylisted@example.com` | `unknown` | `greylisted` |
| `spamtrap@example.com` | `spamtrap` | — |
| `abuse@example.com` | `abuse` | — |
| `disposable@example.com` | `do_not_mail` | `disposable` |
| `toxic@example.com` | `do_not_mail` | `toxic` |
| `role_based@example.com` | `do_not_mail` | `role_based` |
| `free_email@example.com` | `valid` | — (`free_email` is `true`) |
| `gold@example.com` | `valid` | `gold` |

With `valid@example.com`, the IP address `99.110.204.1` fills `country`, `region`, `city` and `zipcode`. See the [ZeroBounce sandbox](https://www.zerobounce.net/docs/email-validation-api-quickstart/v2-sandbox-mode) for the full list.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Use its data in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result of the check, the credits, the usage, or the answer of the API call |
| `error` | `Error` | A missing field, a wrong key, or a call refused by ZeroBounce |

An address that is `invalid` is not an error: it comes on `success` with its `status`. Use an **If-Else** node on `status` to choose what to do.

### Output Structure

**`validateEmail`**

```json
{
  "address": "valid@example.com",
  "status": "valid",
  "sub_status": "",
  "free_email": false,
  "catchall_domain": null,
  "did_you_mean": null,
  "account": null,
  "domain": "example.com",
  "domain_age_days": "9692",
  "smtp_provider": "example",
  "mx_found": true,
  "mx_record": "mx.example.com",
  "firstname": "zero",
  "lastname": "bounce",
  "gender": "male",
  "country": "United States",
  "region": "Florida",
  "city": "Lake Worth",
  "zipcode": "33467",
  "processed_at": "2026-12-30 11:53:27.492"
}
```

| Field | Description |
|-------|-------------|
| `status` | Result of the check. See [Status Values](#status-values) |
| `sub_status` | Why, such as `mailbox_not_found`, `disposable` or `role_based`. Empty when there is nothing to add |
| `did_you_mean` | The right address when there is a typo, else `null` |
| `free_email` | `true` for free providers such as Gmail or Yahoo |
| `account`, `domain` | The parts before and after `@` |
| `domain_age_days` | Age of the domain in days, as text |
| `mx_found`, `mx_record` | `true` when the domain has a mail server, and its address |
| `smtp_provider` | Mail provider of the domain, when known |
| `firstname`, `lastname`, `gender` | Owner of the address, when known |
| `country`, `region`, `city`, `zipcode` | From **IP Address**, when you give one |
| `processed_at` | Date and time of the check (UTC) |

**`getCreditBalance`**

```json
{ "Credits": 4 }
```

**`getApiUsage`**

```json
{
  "total": 1,
  "status_valid": 0,
  "status_invalid": 1,
  "status_catch_all": 0,
  "status_do_not_mail": 0,
  "status_spamtrap": 0,
  "status_unknown": 0,
  "sub_status_failed_syntax_check": 1,
  "sub_status_mailbox_not_found": 0,
  "start_date": "12/1/2026",
  "end_date": "12/30/2026"
}
```

`total` is the number of checks in the period. The other fields count each `status` and each `sub_status`. Checks of [test addresses](#test-addresses) are not counted.

**`makeApiCall`**

```json
{
  "statusCode": 200,
  "headers": { "content-type": "application/json" },
  "body": { "Credits": "4" }
}
```

`body` is the answer of ZeroBounce as it is, and `headers` its response headers.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Check a Sign-up With Its IP Address

| Field | Value |
|-------|-------|
| Operation | `validateEmail` |
| Email Address | the email of the form, with **Expression** |
| IP Address | the IP address of the form, with **Expression** |

Then an **If-Else** node on `status` equal to `valid` adds the contact to your list.

### Example: Credits Left

| Field | Value |
|-------|-------|
| Operation | `getCreditBalance` |

`Credits` is a number. Compare it with a limit to send yourself a warning.

### Example: Usage of This Month

| Field | Value |
|-------|-------|
| Operation | `getApiUsage` |
| Start Date | `2026-12-01` |
| End Date | `2026-12-31` |

### Example: Check an Address With POST

| Field | Value |
|-------|-------|
| Operation | `makeApiCall` |
| URL | `/v2/validate` |
| Method | `POST` |
| Body | `email=invalid@example.com` |

`body.status` is `invalid`.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check an email address
```

| Node | Settings |
|------|----------|
| **Manual Trigger** | — |
| **ZeroBounce** | **API Key**: your key, **Operation** `validateEmail`, **Email Address**: `valid@example.com` |
| **Log** | — |

Save, start the workflow, then click the **Manual Trigger**. The **Log** node shows `"status": "valid"`. Try other [test addresses](#test-addresses) to see the other results.

### Common Patterns

- **Clean sign-ups:** Webhook or form trigger → ZeroBounce (`validateEmail`) → If-Else on `status` → add to the mailing list, or reply that the address is wrong
- **Typo fix:** ZeroBounce → If-Else on `did_you_mean` not empty → ask the person to confirm the suggested address
- **Credits alert:** Cron → ZeroBounce (`getCreditBalance`) → If-Else on `Credits` below 100 → Gmail

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The result is `unknown`

**Cause:** The mail server of the domain did not answer in time, or asked to try later (`greylisted`).

**Solution:** Try again later. An `unknown` result costs no credit. A higher **Timeout** gives the server more time.

#### Every call is refused with 403

**Cause:** The key is wrong, the key has **Whitelisted IPs** that do not include the Fusion server, or too many wrong calls blocked the key for 1 hour.

**Solution:** Copy the key again from the **API** page of ZeroBounce, check its whitelisted IPs, and wait 1 hour if it was blocked.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `'apiKey' is required …` | **API Key** is empty | Paste your key. See [Get the API Key](#get-the-api-key) |
| `'email' is required.` | **Email Address** is empty | Type an address, or map one with **Expression** |
| `'timeout' must be a whole number of seconds from 3 to 60.` | **Timeout** is out of range | Use a number from 3 to 60, or leave it empty |
| `'startDate' is required.`, `'endDate' is required.` | A date is empty | Type both dates |
| `'startDate' must be a date as yyyy-mm-dd …` | The date has another format | Type it as `2026-12-01` |
| `'startDate' must be on or before 'endDate'.` | The dates are in the wrong order | Swap them |
| `ZeroBounce API Error: 403 access denied by ZeroBounce …` | The key is wrong, a parameter is missing or not valid, or the key was blocked | See [Every call is refused with 403](#every-call-is-refused-with-403) |
| `ZeroBounce API Error: 404 not found …` | **URL** of **Make an API Call** does not exist | Check the path, such as `/v2/getcredits` |
| `'url' must be a path under https://api.zerobounce.net …` | **URL** points to another site | Type only the path, such as `/v2/getcredits` |
| `ZeroBounce network error: …` | The server running Fusion cannot reach ZeroBounce | Try again later |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Validate Email](/docs/validate-email) - Check the format of an address, with no account
- [If-Else](/docs/if-else) - Choose what to do from `status`
- [Manual Trigger](/docs/manual-trigger) - Start the workflow by hand
- [Log](/docs/log) - Look at the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial release |

<!-- /SECTION: changelog -->
