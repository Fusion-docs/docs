---
node_id: "have-i-been-pwned"
title: "Have I Been Pwned"
description: "Check whether an email address appears in known data breaches with the Have I Been Pwned API v3."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - haveibeenpwned
  - hibp
  - security
  - data-breach
  - email
related_nodes:
  - if-else
  - slack
  - http-request
---

<!-- SECTION: overview -->
# Have I Been Pwned

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Check whether an **email address** appears in the public data breaches known to **Have I Been Pwned** (HIBP), through the **HIBP API v3**. The node returns whether the address was breached, the number of breaches and the name of each breach (e.g. `Adobe`, `LinkedIn`).

### Use Cases

- **Account security:** Check a user's email at sign-up or login, and ask for a password change when it was breached.
- **Employee monitoring:** Check the company addresses on a schedule and alert the security team on Slack or by email.
- **Onboarding checks:** Add a breach check to a customer or vendor onboarding workflow.

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Authentication

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hibp_api_key` | `string` | Yes | HIBP API key, sent in the `hibp-api-key` header. |

- Get a key on **haveibeenpwned.com/API/Key**. Breach searches by email need a paid subscription (**Core**, **Pro** or **High RPM**); the plan also sets how many requests per minute you can make.
- **Test key:** `00000000000000000000000000000000` works without a subscription, but only for the test addresses of the `hibp-integration-tests.com` domain (see **Testing**).

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `account` | `string` | Yes | Email address to check. Case and surrounding spaces do not matter. |

Request: `GET https://haveibeenpwned.com/api/v3/breachedaccount/{account}`, with the `hibp-api-key` and `user-agent` headers.

Sensitive breaches (e.g. adult websites) and retired breaches are never returned for an email search; unverified breaches are included.

### Testing

With the test key `00000000000000000000000000000000`, use one of these addresses:

| Account | Result |
|---------|--------|
| `account-exists@hibp-integration-tests.com` | 1 breach |
| `multiple-breaches@hibp-integration-tests.com` | 3 breaches |
| `spam-list-only@hibp-integration-tests.com` | 1 spam-list breach |
| `stealer-log@hibp-integration-tests.com` | 1 stealer-log breach |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `object` | Triggers the node. Use an upstream value in `account` through an expression, e.g. `{{ input.email }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result of the check (see below). |
| `error` | `Error` | `HaveIBeenPwned check failed: HaveIBeenPwned API error: <status>` when HIBP returns an error, or `HIBP API key is required`. |

### Result fields

| Field | Description |
|-------|-------------|
| `success` | Always `true` when the check ran. |
| `account` | The email address checked. |
| `breached` | `true` if the address is in at least one breach, else `false`. |
| `breach_count` | Number of breaches (only when `breached` is `true`). |
| `breaches[].name` | Name of each breach, e.g. `Adobe`. Details of a breach are on `https://haveibeenpwned.com/PwnedWebsites#<name>`. |
| `note` | A short text about the result. |

### Output Examples

#### Address found in breaches

```json
{
  "success": true,
  "account": "jane.doe@example.com",
  "breached": true,
  "breach_count": 3,
  "breaches": [
    {
      "name": "Adobe"
    },
    {
      "name": "Gawker"
    },
    {
      "name": "Stratfor"
    }
  ],
  "note": "Returns list of breaches if account has been compromised"
}
```

#### No breach found

```json
{
  "success": true,
  "account": "someone@example.com",
  "breached": false,
  "breaches": [],
  "note": "No breaches found for this account"
}
```

> `breached: false` means HIBP has no **publicly disclosable** breach for this address. It does not prove that the address was never part of a breach (some breaches are sensitive and never shown).

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Check an email address for breaches
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **Have I Been Pwned Node:** Checks the address.
3. **Log Node:** Displays the result.

In a real workflow, connect the result to an **If-Else** node on `breached` to alert someone or ask for a password change.

### Example Configurations

#### Try it with the test key

```json
{
  "hibp_api_key": "00000000000000000000000000000000",
  "account": "multiple-breaches@hibp-integration-tests.com"
}
```

#### Check the email of the upstream user

```json
{
  "hibp_api_key": "{{ secrets.HIBP_API_KEY }}",
  "account": "{{ input.email }}"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the API key in Fusion's **Secrets** vault. Do not commit it into version control or exported workflows.

- Email addresses are personal data: check only addresses you are allowed to process, and do not log results longer than needed.
- HIBP limits the number of requests per minute by plan. When checking many addresses, space out the runs.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `HaveIBeenPwned check failed: HaveIBeenPwned API error: 401`
- **Cause:** The API key is missing, malformed or invalid.
- **Solution:** Copy the key again from haveibeenpwned.com/API/Key. The test key only works for `hibp-integration-tests.com` addresses.

#### `HaveIBeenPwned check failed: HaveIBeenPwned API error: 403`
- **Cause:** The subscription does not include this search (e.g. expired plan).
- **Solution:** Check the subscription on haveibeenpwned.com.

#### `HaveIBeenPwned check failed: HaveIBeenPwned API error: 400`
- **Cause:** `account` is not a valid address (e.g. empty).
- **Solution:** Check the value after expressions are resolved.

#### `HaveIBeenPwned check failed: HaveIBeenPwned API error: 429`
- **Cause:** Too many requests for the plan's rate limit.
- **Solution:** Wait a minute and retry, and space out the checks.

#### `HaveIBeenPwned check failed: HaveIBeenPwned API error: 503`
- **Cause:** HIBP is temporarily unavailable.
- **Solution:** Retry later.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial documentation: breach check by email, test key and test addresses, result fields |

<!-- /SECTION: changelog -->
