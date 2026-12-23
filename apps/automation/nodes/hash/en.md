---
node_id: "hash"
title: "Hash"
description: "Turn a text or an object into a fixed code (hash) with SHA-256, SHA-512, MD5 and other algorithms."
category: "Data Transformation (ETL)"
subcategory: "Encoding & Hashing"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - hash
  - sha256
  - md5
  - checksum
  - security
related_nodes:
  - crypto
  - generate-uuid
  - if-else
  - function
---

<!-- SECTION: header -->
# Hash

> **Category:** Data Transformation (ETL) | **Subcategory:** Encoding & Hashing | **Type:** Action Node

Turn a text or an object into a fixed code, called a hash. The node works without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

A hash is like a fingerprint of your data:

- The same data always gives the same hash.
- The smallest change gives a completely different hash.
- You cannot turn a hash back into the original data.

For example, with `sha256`:

| Data | Hash |
|------|------|
| `Hello Fusion` | `1e84da01387eb5e92f4d716c7b6c005c829ff35cc9fbd253417bad218f33dc20` |
| `hello Fusion` | `fd1af4159b4adb4c9207610e8bd7386368c18d669a9149a549c52adb789a05cf` |

### Key Features

- **Many algorithms:** SHA-2, SHA-3, BLAKE2, MD5, RIPEMD and more
- **Texts and objects:** Objects are converted to JSON text first
- **Standard output:** Lowercase hexadecimal text, accepted by most services

### Use Cases

- Check whether a record or a text has changed
- Send an email address in hashed form to a service that asks for it
- Create a short, stable key for a long text

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Hash** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Hash** node and type `Hello Fusion` in **Data**.
3. Leave **Algorithm** on `sha256` and save.
4. Start the workflow, then click the **Manual Trigger**.
5. `1e84da01…33dc20` appears in the **Log** node.

### Parameters

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Data | `data` | `string` | ❌ No | — | The text to hash. Leave it empty to use the result of the previous step |
| Algorithm | `algorithm` | `string` | ❌ No | `sha256` | How the hash is calculated |

### Choose an Algorithm

If a service tells you which algorithm to use, choose that one. Otherwise, keep `sha256`.

| Algorithm | Length of the hash | When to use it |
|-----------|--------------------|----------------|
| `sha256` | 64 characters | The best choice in most cases |
| `sha512` | 128 characters | When a longer hash is required |
| `sha3-256` | 64 characters | When a service asks for SHA-3 |
| `blake2b512` | 128 characters | When a service asks for BLAKE2 |
| `sha1` | 40 characters | Only for older systems that require it |
| `md5` | 32 characters | Only for older systems, or to detect simple changes |

These are also available: `sha224`, `sha384`, `sha512-224`, `sha512-256`, `sha3-224`, `sha3-384`, `sha3-512`, `blake2s256`, `ripemd160` and `sm3`.

> `md5` and `sha1` are not safe for security uses. Do not use this node to store passwords: they need a method made for passwords, such as bcrypt or Argon2.

### Which Data Is Hashed

| Data | The node hashes |
|------|-----------------|
| Filled in | The text in **Data** |
| Empty | The result of the previous step. Objects and lists are converted to JSON text |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. It is also the data to hash when **Data** is empty |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `string` | The hash |
| `error` | `Error` | There is no data, or the hash could not be calculated |

### Output Structure

The result is a text, not an object:

```json
"1e84da01387eb5e92f4d716c7b6c005c829ff35cc9fbd253417bad218f33dc20"
```

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

These examples show the values to enter, using the names from the **Name** column above.

### Example: Create an MD5 Hash

```json
{
  "data": "Hello Fusion",
  "algorithm": "md5"
}
```

Result: `e7e617e1f79b703431a122f419174fde`

---

### Example: Hash an Email from the Previous Step

The previous step returns this object:

```json
{
  "email": "jane@example.com"
}
```

1. In **Hash**, click **Expression** next to **Data**.
2. Under `outputs`, open the previous step, then `success`, and choose `email`.
3. Leave **Algorithm** on `sha256`.

Result: `8c87b489ce35cf2e2f39f80e282cb2e804932a56a213983eeeb428407d43b52d`

> Services that ask for a hashed email usually want it in lowercase and without spaces. Use **Trim**, then **Case Convert** (`lower`), before this node.

---

### Example: Check Whether a Text Has Changed

1. Save the hash of the text the first time.
2. Next time, hash the text again, then compare the two hashes in a **Function** node:

   ```javascript
   return input === "1e84da01387eb5e92f4d716c7b6c005c829ff35cc9fbd253417bad218f33dc20";
   ```

The result is `true` if the text is the same, and `false` if it has changed.

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Create a SHA-256 hash of a text
```

Start the workflow, then click the **Manual Trigger**. The hash appears in the **Log** node.

### Common Patterns

- **Hash an email for a service:** Trim → Case Convert (`lower`) → Hash (`sha256`)
- **Act only on changes:** Hash → Function (compare with the saved hash) → If Else

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### My hash is different from the expected one

**Cause:** The data is not exactly the same, or the algorithm is different.

**Solution:** Check for extra spaces, line breaks and capital letters, then check **Algorithm**.

#### The hash changes on every run

**Cause:** **Data** is empty and the previous step returns something different each time, such as the time of the **Manual Trigger**.

**Solution:** Type a text in **Data**, or choose one field with **Expression**.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `Data is required for hashing` | **Data** is empty and the previous step returned nothing | Type a text in **Data**, or check the previous step |
| `Hash computation failed: … unsupported` | The server does not support the selected algorithm | Choose an algorithm from [Choose an Algorithm](#choose-an-algorithm) |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Crypto](/docs/crypto) - Sign data, generate keys and more
- [Generate UUID](/docs/generate-uuid) - Create a random unique ID
- [If Else](/docs/if-else) - Continue only when the hash has changed
- [Function](/docs/function) - Compare two hashes

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
