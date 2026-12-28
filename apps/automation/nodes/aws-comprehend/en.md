---
node_id: "aws-comprehend"
title: "AWS Comprehend"
description: "Analyze a text with AWS: sentiment, names, key phrases, language or personal data."
category: "Generative AI & LLMs"
subcategory: "LLM Providers"
version: "1.0.0"
language: "en"
last_updated: "2026-12-25"
author: "Fusion Team"
tags:
  - aws
  - comprehend
  - text-analysis
  - sentiment
  - nlp
related_nodes:
  - aws-textract
  - if-else
---

<!-- SECTION: header -->
# AWS Comprehend

> **Category:** Generative AI & LLMs | **Subcategory:** LLM Providers | **Type:** Action Node

Analyze a text with AWS: sentiment, names, key phrases, language or personal data.

> ⚠️ **AWS is a paid service.** This page describes the settings of the node, but the node was not tested with a real AWS account.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **AWS Comprehend** node sends a text to Amazon Comprehend, which reads it and returns what it found.

### Use Cases

- Sort customer reviews into positive and negative
- Find names, places and dates in a text
- Check a text for personal data before you share it

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Access Key

1. Sign in to the [AWS Console](https://console.aws.amazon.com) and open **IAM**.
2. Create a user for Fusion, and give it only the permissions it needs:

   | Operation | Permission |
   |-----------|------------|
   | `detectSentiment` | `comprehend:DetectSentiment` |
   | `detectEntities` | `comprehend:DetectEntities` |
   | `detectKeyPhrases` | `comprehend:DetectKeyPhrases` |
   | `detectLanguage` | `comprehend:DetectDominantLanguage` |
   | `detectPii` | `comprehend:DetectPiiEntities` |
   | `detectSyntax` | `comprehend:DetectSyntax` |

3. Open the user, then **Security credentials → Create access key**.
4. Put the two values in `accessKeyId` and `secretAccessKey`.

> ⚠️ Keep the keys private. Remove them before you export or share the workflow.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `accessKeyId` | `string` | ✅ Yes | — | Access key ID of an AWS user |
| `secretAccessKey` | `string` | ✅ Yes | — | Secret key that goes with it |
| `region` | `string` | ❌ No | `us-east-1` | AWS region of your resources, e.g. `eu-west-3` |
| `operation` | `select` | ✅ Yes | `detectSentiment` | What to look for, see below |
| `text` | `string` | ✅ Yes | — | Text to analyze, up to 5000 bytes |
| `languageCode` | `string` | ❌ No | `en` | Language of the text, e.g. `en` or `fr`. Not used by `detectLanguage` |

### Operations

| Operation | What it finds |
|-----------|---------------|
| `detectSentiment` | If the text is positive, negative, neutral or mixed |
| `detectEntities` | Names of people, places, companies, dates and more |
| `detectKeyPhrases` | The important phrases |
| `detectLanguage` | The language of the text |
| `detectPii` | Personal data, such as an email or a phone number |
| `detectSyntax` | The type of each word, such as noun or verb |

AWS does not support [every language](https://docs.aws.amazon.com/comprehend/latest/dg/supported-languages.html) for every operation. `detectPii` only reads English and Spanish. `detectSyntax` reads English, French, German, Italian, Portuguese and Spanish.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `any` | The answer from Amazon Comprehend |
| `error` | `Error` | A setting is not valid, or the request failed |

The content of these outputs could not be checked, because the node was not tested with a real account. Use the **Log** node to see the answer you get.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example 1: Sentiment of a Review

```json
{
  "region": "us-east-1",
  "operation": "detectSentiment",
  "text": "The delivery was fast and the product is great!",
  "languageCode": "en"
}
```

### Example 2: Find Personal Data

```json
{
  "region": "us-east-1",
  "operation": "detectPii",
  "text": "Call Anna at 555-0100.",
  "languageCode": "en"
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Find the sentiment of a text with AWS
```

1. Open the **AWS Comprehend** node and fill in `accessKeyId` and `secretAccessKey`.
2. Change `text` and `region` if needed.
3. Save the workflow, start it and fire the **Manual Trigger**.

The **Log** node shows the answer.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### AWS refuses the key

**Cause:** The access key is wrong, was deleted, or the user does not have the permission for this operation.

**Solution:** Check both keys, then check the permissions of the user in **IAM**.

#### The language is not supported

**Cause:** The operation does not support the language in `languageCode`.

**Solution:** Use a supported language, or run `detectLanguage` first to find the language.

#### The text is too long

**Cause:** `text` is over 5000 bytes. Letters with accents and emoji count for more than one byte.

**Solution:** Cut the text into smaller parts.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [AWS Textract](/docs/aws-textract) - Read the text of a document
- [If-Else](/docs/if-else) - Choose what to do with the result

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-25 | Initial release |

<!-- /SECTION: changelog -->
