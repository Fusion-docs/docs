---
node_id: "hmac"
title: "HMAC"
description: "Sign a text or an object with a secret, to prove who sent it and that it has not changed."
category: "Data Transformation (ETL)"
subcategory: "Encoding & Hashing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - hmac
  - signature
  - secret
  - security
  - webhook
related_nodes:
  - hash
  - crypto
  - http-request
  - if-else
---

<!-- SECTION: header -->
# HMAC

> **Category:** Data Transformation (ETL) | **Subcategory:** Encoding & Hashing | **Type:** Action Node

Create a signature from your data and a secret. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You and another service share a secret. You send a message with its HMAC signature. The service calculates the signature again with the same secret: if the two are equal, the message comes from you and nobody has changed it.

The same data and the same secret always give the same signature. For the data `Hello Fusion` and the secret `my-secret`, with `sha256`:

```text
a872d4224c974b1489147b0c53c28c5d4db209d3b9e52623dc27b2554673643b
```

A **Hash** uses only the data, so anyone can calculate it. An HMAC also needs the secret.

### Key Features

- **Many algorithms:** SHA-2, SHA-3, BLAKE2, MD5, RIPEMD and more
- **Texts and objects:** Objects are converted to JSON text first
- **Standard output:** Lowercase hexadecimal text, used by most services

### Use Cases

- Check that a webhook really comes from the service
- Sign a request for an API that asks for it
- Create a link that nobody can change

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

1. Drag a **Manual Trigger**, an **HMAC** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **HMAC** node. Type `Hello Fusion` in **Data** and `my-secret` in **Secret**.
3. Leave **Algorithm** on `sha256` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows a signature that starts with `a872d422`.

> `my-secret` is only for this test. Do not type a real secret in the form. Save it as a secret in Fusion, then click **Expression** next to the field and choose it under `secrets`.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The text to sign. Leave it empty to use the result of the previous step |
| Secret | `secret` | `string` | ✅ Yes | — | The secret shared with the other side |
| Algorithm | `algorithm` | `string` | ❌ No | `sha256` | How the signature is calculated |

### Choose an Algorithm

Use the algorithm given in the documentation of the service. If you choose it yourself, keep `sha256`.

| Algorithm | Length of the signature | When to use it |
|-----------|-------------------------|----------------|
| `sha256` | 64 characters | The best choice in most cases |
| `sha512` | 128 characters | When a longer signature is required |
| `sha3-256` | 64 characters | When a service asks for SHA-3 |
| `blake2b512` | 128 characters | When a service asks for BLAKE2 |
| `sha1`, `md5` | 40 and 32 characters | Only for older services that require them |

These are also available: `sha224`, `sha384`, `sha512-224`, `sha512-256`, `sha3-224`, `sha3-384`, `sha3-512`, `blake2s256`, `ripemd160`, `ripemd` and `sm3`. The names that start with `RSA-`, such as `RSA-SHA256`, give the same signature as the name without `RSA-`.

### Which Data Is Signed

| Data | The node signs |
|------|----------------|
| Filled in | The text in **Data** |
| Empty | The result of the previous step. Objects and lists are converted to JSON text, without spaces |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the data to sign when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The signature |
| `error` | `Error` | There is no data, or the signature could not be calculated |

### Output Structure

The result is a text, not an object:

```json
"a872d4224c974b1489147b0c53c28c5d4db209d3b9e52623dc27b2554673643b"
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Sign an Object

The previous step returns this object:

```json
{ "id": 7, "total": 250 }
```

Leave **Data** empty and type `my-secret` in **Secret**. The node signs the text `{"id":7,"total":250}`.

Result: `ff218af4faff254d465fdcebd8ef9802fb67a8517afbe272651bc5fbf4921fbb`

---

### Example: Sign One Field from the Previous Step

The previous step returns this object:

```json
{ "id": 7, "message": "paid" }
```

1. In **HMAC**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `message`.
3. Type `my-secret` in **Secret**.

Result: `c78c15fd3fa964b0fe3826ec8d8256313f7ae8edb81675777f5e2d3681693c65`

---

### Example: Check a Signature

The service sends the message and its signature. The previous step, named `Message`, returns this object:

```json
{
  "message": "paid",
  "signature": "c78c15fd3fa964b0fe3826ec8d8256313f7ae8edb81675777f5e2d3681693c65"
}
```

1. Sign `message` with **HMAC**, as in the example before.
2. Add a **Function** node after **HMAC** with this code:

```javascript
return input === outputs["Message"].success.signature;
```

The result is `true`: the message comes from the service. If the message or the secret is different, the result is `false`.

> Sign the text exactly as the service sent it. If the JSON was read and written again, a space or another order of the fields gives another signature.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Sign a text with a secret
```

Start the workflow, then click the **Manual Trigger**. The signature appears in the **Log** node.

### Common Patterns

- **Check a webhook:** receive the message → HMAC → Function (compare) → If-Else
- **Signed request:** Function (prepare the text) → HMAC → HTTP Request (signature in a header)

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### My signature is different from the one of the service

**Cause:** The text, the secret or the algorithm is not exactly the same.

**Solution:** Check for extra spaces and line breaks, then check **Algorithm**. Some services sign the date and the message together: read their documentation.

#### The service expects a signature with `=` at the end

**Cause:** This signature is in Base64, and the node returns hexadecimal text.

**Solution:** Use **Crypto Action** with `Hmac`, and `base64` in **Output Encoding**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `secret: String is required` | **Secret** is empty | Choose the secret with **Expression** |
| `Data is required for HMAC computation` | **Data** is empty and the previous step returned nothing | Type a text in **Data**, or check the previous step |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Hash](/docs/hash) - Create a hash without a secret
- [Crypto Action](/docs/crypto) - Sign with a key pair, encrypt and more
- [HTTP Request](/docs/http-request) - Send the signature to a service
- [If-Else](/docs/if-else) - Continue only when the signature is right

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
