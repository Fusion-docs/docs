---
node_id: "google-translate-action"
title: "Google Translate node"
description: "The Google Translate node translates text into a selected target language through Google Cloud Translation."
category: "Web Search & Information"
subcategory: "Search & Reference"
language: "en"
---

# Google Translate node

Fusion Automation | Technical documentation and example workflow

## 1. Overview

The Google Translate node translates text into a selected target language through Google Cloud Translation. It is intended for multilingual automation, such as translating messages, notifications, or text received from another node.

| Property | Value |
|---|---|
| Package | google |
| Node ID | google-translate-action |
| Documentation status | Partially complete — live execution pending |

### Available resource and operation

| Resource | Operation | Purpose |
|---|---|---|
| Language | Translate | Translate input text into the selected target language. |

The supplied selectors contain only Language and Translate. No separate language-detection, document-translation or language-listing operation is exposed in the provided form.

### Billing prerequisite

Google requires a billing-enabled Cloud project and an enabled Cloud Translation API. The standard Neural Machine Translation (NMT) pricing includes a monthly credit of up to USD 10, covering the first 500,000 eligible characters shared between Basic and Advanced editions. Usage beyond this allowance may incur charges. See [Cloud Translation pricing](https://cloud.google.com/products/translate/pricing?hl=en).

### Input and output behavior

The node exposes text and a target language but no explicit source-language field. Cloud Translation can detect the input language when the source is omitted. The node’s backend API edition and output schema have not been verified; see the [Cloud Translation text guide](https://docs.cloud.google.com/translate/docs/translate-text).

### Common use cases

- Translate customer messages for multilingual support.
- Produce localized notifications or status messages.
- Translate text from an upstream workflow step before further processing.

## 2. Configuration

All visible fields in the supplied node form are listed below. The Language resource and Translate operation are the only displayed selections.

| Parameter | Required in UI | Description / displayed value |
|---|---|---|
| label | Yes | Display name of the node. |
| description | Yes | Description of the translation task. |
| clientId | Yes | OAuth 2.0 client identifier. |
| clientSecret | Yes | OAuth 2.0 client secret. |
| refreshToken | Yes | OAuth refresh token used to obtain access tokens. |
| resource | Selector | Language. |
| operation | Selector | Translate. |
| text | No | Source text to translate. Supply text for the example; the backend may accept upstream input. |
| translateTo | Yes | Target language. Use a supported language code, e.g., fr, subject to node validation. |

Expression mode is available for the supplied parameters. If text is obtained from a previous node, select the appropriate output field in the expression editor; exact expression syntax depends on the workflow.

### Prerequisites

- An approved Google Cloud project with billing enabled and the Cloud Translation API enabled.
- An authorized OAuth client ID, client secret, and refresh token with the required Cloud Translation permissions.
- A supported target language and non-sensitive test text.

References: [Cloud Translation setup](https://docs.cloud.google.com/translate/docs/setup); [v2 translate method](https://docs.cloud.google.com/translate/docs/reference/rest/v2/translate).

### Example language codes

| Code | Target language |
|---|---|
| en | English |
| fr | French |
| ar | Arabic |
| de | German |

For additional languages, consult [Cloud Translation supported languages](https://cloud.google.com/translate/docs/languages). Do not hardcode secrets or OAuth tokens in exported workflows or documentation.

## 3. Example workflow and validation

```fusion-workflow
src: example.workflow.json
```

Objective: translate a short English sentence into French using the displayed Translate operation.

| Manual Trigger | Google Translate |
|---|---|
| Start execution on demand. | Translate — convert the configured text into French. |

### Example configuration

| Field | Value |
|---|---|
| label | Translate-English-To-French |
| description | Translate a test sentence into French. |
| clientId / clientSecret | Reference approved OAuth credentials. |
| refreshToken | Reference an authorized stored refresh token. |
| resource | Language |
| operation | Translate |
| text | The workflow is ready. |
| translateTo | fr |

### Execution steps

1. Connect a Manual Trigger to the Google Translate node.
2. Select Language and Translate, enter the text and target code, and configure authorized credentials. Save the workflow.
3. Execute once and inspect the selected node’s response. Compare the meaning of the translation with the expected result.

### Expected result

An illustrative French translation is “Le workflow est prêt.” Wording may differ while preserving the meaning. The actual translated text, response schema and detected-language metadata have not been captured from Fusion Automation.

### Validation and error handling

| Scenario | Expected behavior (not tested) |
|---|---|
| Valid credentials, text and target | Translated text returned. |
| Invalid or revoked refresh token | Authentication fails. |
| Empty or unsupported input | Validation or provider error, or empty output. |
| Invalid target code | Validation or provider error. |
| Billing disabled or quota exceeded | Provider may reject the request. |

Done partiel — documentation and proposed example workflow completed. Live testing is pending on a billing-enabled project, even if eligible translation usage is covered by the monthly credit. Actual input mapping and response schema remain unverified.
