---
node_id: "verificaremails"
title: "VerificarEmails"
description: "Validate emails, phone numbers (HLR, MNP, syntax), names and postal addresses with VerificarEmails."
category: "peer-only"
subcategory: "integrations"
version: "1.0.0"
language: "en"
last_updated: "2026-12-30"
author: "Fusion Team"
tags:
  - verificaremails
  - email-validation
  - phone-validation
  - hlr
  - address
  - data-quality
related_nodes:
  - address-validator
  - genderize
---

<!-- SECTION: overview -->
# VerificarEmails

> **Category:** Peer-Only Integrations &nbsp;&nbsp;|&nbsp;&nbsp;**Type:** Action Node

Validate contact data with **VerificarEmails**: check that an email address can receive mail, that a phone number is active (HLR lookup), which carrier it belongs to (number portability) or that its format is right, analyse first name / surname / gender, validate a postal address, and correct or complete a name. Pick a **Service**; only its fields are shown.

### Use Cases

- **Form validation:** Reject sign-ups with undeliverable or disposable emails.
- **List cleaning:** Remove bad emails and inactive phone numbers before a campaign.
- **CRM quality:** Fix misspelled names and complete addresses before saving a contact.
- **SMS campaigns:** Check that numbers are mobile and active before sending.

### Services

| Service | API | What it tells you |
|---------|-----|-------------------|
| `email` | `email/validate/single` | Deliverable, invalid, risky… |
| `phoneHlr` | `phone/validate/single` | Is the mobile active on the network (HLR lookup) |
| `phoneMnp` | `phonemnp/validate/single` | Line type and current carrier (number portability) |
| `phoneSyntax` | `phonesyntactic/validate/single` | Format and line type |
| `name` | `name/validate/single` | First name, surname and gender |
| `address` | `address/validate/single` | Postal address check, normalised address and coordinates |
| `nameCorrection` | `fuzzysearch/validate/single` | Closest correct names for a misspelled one |
| `nameAutocomplete` | `namecomplete/validate/single` | Names that start with the text |

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `apiToken` | `string` | Yes | Token of an API of the chosen service, sent as `auth-token`. |
| `service` | `enum` | Yes | One of the services above (default `email`). |
| `email` | `string` | email | Address to check. |
| `phone` | `string` | phone services | Number with country code, e.g. `+212600000000`. `+`, `00`, spaces and dashes are removed (the API expects `212600000000`). |
| `name` | `string` | name | Full name, e.g. `John Smith`. |
| `address` | `string` | address | Address on one line, e.g. `Calle de Alcalá 1, 28014 Madrid, Spain`. |
| `nameInput` | `string` | nameCorrection, nameAutocomplete | Name to correct or complete. |
| `searchSurnames` | `boolean` | nameCorrection, nameAutocomplete | Off: first names (default). On: surnames. |
| `gender` | `enum` | nameCorrection, nameAutocomplete | `any`, `male` or `female`. |
| `country` | `string` | nameCorrection, nameAutocomplete | ISO-2 country code, e.g. `ES`, `MA`. |

### Getting a token

Create an account on **dashboard.verificaremails.com**, switch to the service with the blue selector at the top left, open **APIS** and click **+ Create new API**. **Each service has its own API and token**: a token created under *Verify emails* only works for `email` (error 100006 otherwise). Use one node per service, each with the token of that service.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Triggers the node. Use upstream values in the parameters through expressions, e.g. `{{ input.appId }}`. |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | `{ success, service, term, status, valid, resultType, resultCode, data }`. |
| `error` | `Error` | Missing field, or the VerificarEmails error with its code, e.g. `VerificarEmails error (402): You don't have enough credits available. [100010]`. |

- `status`: detailed result (`ok`, `email_disabled`, `Mobile`, `Valid`…).
- `resultType`: summary from VerificarEmails (`Okay`, `Invalid`, `Connected`, `Mobile`, `Valid`, `Unknown`…).
- `valid`: `true` (Okay, Valid, Connected, a known line type), `false` (Invalid, disabled, disconnected) or `null` when not clear (Unknown, risky, catch-all).
- `data`: the full answer (phone details, normalised address and coordinates, list of names…).

#### Email

```json
{
  "success": true,
  "service": "email",
  "term": "john@example.com",
  "status": "ok",
  "valid": true,
  "resultType": "Okay",
  "resultCode": "112",
  "data": {
    "id": "10115849",
    "term": "john@example.com",
    "result_code": "112",
    "result_type": "Okay",
    "result": {
      "status": "ok"
    }
  }
}
```

#### Phone MNP (shortened)

```json
{
  "success": true,
  "service": "phoneMnp",
  "term": "212600000000",
  "status": "Mobile",
  "valid": true,
  "resultType": "Mobile",
  "resultCode": "118",
  "data": {
    "result_type": "Mobile",
    "result": {
      "phone_number": "+212600000000",
      "number_type": "mobile",
      "is_disposable": false
    }
  }
}
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Validate an email with VerificarEmails
```

### How it flows

1. **Manual Trigger:** Starts the workflow.
2. **VerificarEmails Node:** Checks the address and returns status and valid.
3. **Log Node:** Displays the result.

### Example Configurations

#### Check a sign-up email

```json
{
  "apiToken": "{{ secrets.VERIFICAREMAILS_TOKEN }}",
  "service": "email",
  "email": "{{ input.email }}"
}
```

#### Is the mobile active (HLR)

```json
{
  "apiToken": "{{ secrets.VERIFICAREMAILS_TOKEN }}",
  "service": "phoneHlr",
  "phone": "{{ input.phone }}"
}
```

#### Validate an address

```json
{
  "apiToken": "{{ secrets.VERIFICAREMAILS_TOKEN }}",
  "service": "address",
  "address": "{{ input.street }}, {{ input.zip }} {{ input.city }}, {{ input.country }}"
}
```

#### Correct a first name

```json
{
  "apiToken": "{{ secrets.VERIFICAREMAILS_TOKEN }}",
  "service": "nameCorrection",
  "nameInput": "{{ input.firstName }}",
  "country": "MA"
}
```

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: security -->
## Security

> Store the tokens in Fusion's **Secrets** vault. Do not commit them into version control or exported workflows.

- Each token spends the credits of its service: give it a credit limit in the dashboard.
- Emails, phone numbers, names and addresses are personal data: only check data you are allowed to process, and do not log more than needed.

<!-- /SECTION: security -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `[100006] The token does not correspond to the indicated API`
- **Cause:** The token belongs to another service.
- **Solution:** Create (or reuse) a token in the APIS page of this service.

#### `[100010] You don't have enough credits available`
- **Cause:** No credits left for this service.
- **Solution:** Buy credits for this service in the dashboard.

#### `[100019] The request has been blocked` (429)
- **Cause:** Too many requests, or the same value checked again and again.
- **Solution:** Wait a few minutes; avoid checking the same value in a loop.

#### Phone HLR answers `Invalid` for a valid number
- **Cause:** The number was sent with `+`.
- **Solution:** Nothing to do: the node removes `+` and `00`. Make sure the country code is there.

#### `valid` is `null`
- **Cause:** The result is not clear (`Unknown`, risky, catch-all domain).
- **Solution:** Use `status` and `resultType` to decide.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-30 | Initial documentation |

<!-- /SECTION: changelog -->
