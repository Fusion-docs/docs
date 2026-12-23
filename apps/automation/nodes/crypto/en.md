---
node_id: "crypto"
title: "Crypto Action"
description: "Create random tokens and keys, hash and sign data, and encrypt or decrypt with AES or RSA."
category: "Utilities & Misc"
subcategory: "General Utilities"
version: "1.0.0"
language: "en"
last_updated: "2026-12-23"
author: "Fusion Team"
tags:
  - crypto
  - hash
  - hmac
  - encryption
  - signature
  - aes
  - rsa
  - security
related_nodes:
  - hash
  - generate-uuid
  - http-request
  - function
---

<!-- SECTION: header -->
# Crypto Action

> **Category:** Utilities & Misc | **Subcategory:** General Utilities | **Type:** Action Node

Create tokens and keys, hash, sign, encrypt and decrypt. Everything runs inside Fusion, without any account or API key.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

You choose an operation and the form shows its fields.

| You want to | Operation |
|-------------|-----------|
| Create a random ID, token or key | `Generate` |
| Create a public key and a private key | `Generate Key Pair` |
| Get the fingerprint of a text | `Hash` |
| Prove that a message comes from someone who has the secret | `Hmac` |
| Sign a message with a private key | `Sign` |
| Encrypt a text, and read it back with the same key | `Symmetric Encrypt`, `Symmetric Decrypt` |
| Encrypt with a public key, and read it back with the private key | `Asymmetric Encrypt`, `Asymmetric Decrypt` |

### Key Features

- **9 operations:** From random tokens to RSA
- **Current algorithms:** SHA-2, SHA-3, AES-GCM, RSA, EC and Ed25519
- **Local:** The data does not leave Fusion
- **Several formats:** Hexadecimal, Base64 and Base64URL

### Use Cases

- Create a token for a new user
- Check the signature of a webhook
- Encrypt a private value before saving it

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Quick Start

1. Drag a **Manual Trigger**, a **Crypto Action** node and a **Log** node to the canvas, and connect them in this order. Connect the `success` output to **Log**.
2. Open the **Crypto Action** node and choose `Hash` in **Operation**.
3. Type `hello` in **Value** and save.
4. Start the workflow, then click the **Manual Trigger**.
5. The **Log** node shows a hash that starts with `2cf24dba`.

> Do not type a real key or secret in the form. Save it as a secret in Fusion, then click **Expression** next to the field and choose it under `secrets`.

### Operation

| Field in the form | Name | Type | Required | Default | Description |
|-------------------|------|------|----------|---------|-------------|
| Operation | `operation` | `string` | ✅ Yes | `Generate` | What to do. The other fields depend on it |

### Generate

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Generate Type | `generateType` | `UUID` | `UUID`, `HEX`, `BASE64` or `BASE64URL` |
| Length | `length` | `16` | The number of random bytes. Not used for `UUID` |

| Generate Type | Result | Use it for |
|---------------|--------|------------|
| `UUID` | `0a6995a6-7297-49f1-9fda-aff4ce9e65aa` | An ID |
| `HEX` | Two characters per byte: letters `a` to `f` and digits | A token |
| `BASE64` | A shorter text, with `+`, `/` and `=` | A key for AES |
| `BASE64URL` | Like `BASE64`, without the characters that are not allowed in a link | A token in a link |

### Generate Key Pair

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Key Type | `keyType` | `RSA` | `RSA`, `EC` or `Ed25519` |
| Modulus Length | `modulusLength` | `2048` | For `RSA`: the size of the key in bits. `2048` or more |
| Curve | `curve` | `P-256` | For `EC`: `P-256`, `P-384`, `P-521` or `secp256k1` |

`Sign`, `Asymmetric Encrypt` and `Asymmetric Decrypt` need an `RSA` key.

### Hash

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Digest Algorithm | `digestAlgorithm` | `SHA256` | `SHA256`, `SHA384`, `SHA512`, `SHA3-256`, `SHA3-384`, `SHA3-512` or `MD5` |
| Value | `value` | — | The text to hash. Required |
| Output Encoding | `outputEncoding` | `hex` | `hex`, `base64` or `base64url` |

Use `MD5` only for old systems that ask for it. Do not use a hash to store passwords: it is too fast to protect them.

### Hmac

The same fields as **Hash**, and one more:

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Secret | `secret` | — | The secret shared with the other side. Required |

### Sign

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Sign Algorithm | `signAlgorithm` | `RSA-SHA256` | `RSA-SHA256`, `RSA-SHA384` or `RSA-SHA512` |
| Private Key | `privateKey` | — | The RSA private key, in PEM format. Required |
| Passphrase | `passphrase` | — | The password of the private key, if it has one |
| Value | `value` | — | The text to sign. Required |
| Output Encoding | `outputEncoding` | `hex` | `hex`, `base64` or `base64url` |

### Symmetric Encrypt

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Symmetric Algorithm | `symmetricAlgorithm` | `aes-256-gcm` | The AES algorithm. See the table below |
| Key | `key` | — | The key. Required |
| Key Encoding | `keyEncoding` | `base64` | How the key is written: `base64` or `hex` |
| Iv | `iv` | — | The initialization vector: a random value, new for each message. Required |
| Iv Encoding | `ivEncoding` | `base64` | How the IV is written: `base64` or `hex` |
| Value | `value` | — | The text to encrypt. Required |
| Output Encoding | `outputEncoding` | `hex` | `hex`, `base64` or `base64url` |

| Algorithm | Size of the key | Size of the IV | Detects a change of the data |
|-----------|-----------------|----------------|------------------------------|
| `aes-128-gcm` | 16 bytes | 12 bytes | ✅ Yes |
| `aes-192-gcm` | 24 bytes | 12 bytes | ✅ Yes |
| `aes-256-gcm` | 32 bytes | 12 bytes | ✅ Yes |
| `aes-128-cbc` | 16 bytes | 16 bytes | ❌ No |
| `aes-192-cbc` | 24 bytes | 16 bytes | ❌ No |
| `aes-256-cbc` | 32 bytes | 16 bytes | ❌ No |

Use `aes-256-gcm`, unless the other system asks for another one. To create a key or an IV, use `Generate` with `BASE64` and this size in **Length**. Never use the same IV twice with the same key.

### Symmetric Decrypt

The same **Symmetric Algorithm**, **Key**, **Key Encoding**, **Iv** and **Iv Encoding** as for the encryption, and:

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Value | `value` | — | The encrypted text. Required |
| Input Encoding | `inputEncoding` | `base64` | How the encrypted text is written: `base64` or `hex` |
| Auth Tag | `authTag` | — | For GCM: the `authTag` given by the encryption. Required |
| Auth Tag Encoding | `authTagEncoding` | `base64` | For GCM: how the tag is written: `base64` or `hex` |
| Text Encoding | `textEncoding` | `utf-8` | The format of the result: `utf-8`, `ascii`, `latin1`, `hex` or `base64` |

**Input Encoding** and **Auth Tag Encoding** must be the same as **Output Encoding** in the encryption. When the encryption uses its default, `hex`, choose `hex` in both. A `base64url` text is read with `base64`.

### Asymmetric Encrypt

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Public Key | `publicKey` | — | The RSA public key, in PEM format. Required |
| Value | `value` | — | The text to encrypt. Required. Up to 214 bytes with a 2048-bit key |
| Output Encoding | `outputEncoding` | `hex` | `hex`, `base64` or `base64url` |

### Asymmetric Decrypt

| Field in the form | Name | Default | Description |
|-------------------|------|---------|-------------|
| Private Key | `privateKey` | — | The RSA private key, in PEM format. Required |
| Passphrase | `passphrase` | — | The password of the private key, if it has one |
| Value | `value` | — | The encrypted text. Required |
| Input Encoding | `inputEncoding` | `base64` | How the encrypted text is written. The same as **Output Encoding** in the encryption |
| Text Encoding | `textEncoding` | `utf-8` | The format of the result: `utf-8`, `ascii`, `latin1`, `hex` or `base64` |

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|-------|------|-------------|
| `input` | `any` | Starts the node. Its values can be used in the fields with **Expression** |

### Outputs

| Output | Type | Description |
|--------|------|-------------|
| `success` | `object` | The result. The name of the field depends on the operation |
| `error` | `Error` | A field is empty, or a key is not correct |

### Output Structure

| Operation | Result |
|-----------|--------|
| `Generate` | `{ "value": "…" }` |
| `Generate Key Pair` | `{ "keyType": "RSA", "publicKey": "…", "privateKey": "…", "publicJwk": {…}, "privateJwk": {…} }` |
| `Hash` | `{ "hash": "…" }` |
| `Hmac` | `{ "hmac": "…" }` |
| `Sign` | `{ "signature": "…" }` |
| `Symmetric Encrypt` | `{ "ciphertext": "…", "authTag": "…" }`. There is no `authTag` with CBC |
| `Symmetric Decrypt` | `{ "plaintext": "…" }` |
| `Asymmetric Encrypt` | `{ "ciphertext": "…" }` |
| `Asymmetric Decrypt` | `{ "plaintext": "…" }` |

`Generate Key Pair` gives the same keys in two formats: PEM, a text that starts with `-----BEGIN`, and JWK, a JSON object.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

### Example: Hash a Text

| Field | Value |
|-------|-------|
| Operation | `Hash` |
| Digest Algorithm | `SHA256` |
| Value | `hello` |

Result:

```json
{ "hash": "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824" }
```

---

### Example: Create a Token for a Link

| Field | Value |
|-------|-------|
| Operation | `Generate` |
| Generate Type | `BASE64URL` |
| Length | `32` |

Result, different each time: `{ "value": "Bzk0VM9BWqvgM_J852_tMNEnGHiy1bK_9V9BBtmNvVM" }`

---

### Example: Check the Signature of a Webhook

Many services sign their webhooks: they send the HMAC of the message in a header. To check it, compute it again and compare.

| Field | Value |
|-------|-------|
| Operation | `Hmac` |
| Digest Algorithm | `SHA256` |
| Secret | The secret given by the service, chosen under `secrets` |
| Value | The body of the message exactly as it was received, chosen with **Expression** |

For the value `hello` and the secret `my-secret`, the result is:

```json
{ "hmac": "7c1ce32402750db1149385ac20603beeaca8909906d1e81c08f4f5c7db8fbe94" }
```

Then compare `hmac` with the signature of the header in an **If-Else** node. When they are different, do not trust the message.

---

### Example: Encrypt and Decrypt a Text

1. Encrypt with the first **Crypto Action** node:

| Field | Value |
|-------|-------|
| Operation | `Symmetric Encrypt` |
| Symmetric Algorithm | `aes-256-gcm` |
| Key | `MDEyMzQ1Njc4OWFiY2RlZjAxMjM0NTY3ODlhYmNkZWY=` |
| Iv | `MDEyMzQ1Njc4OWFi` |
| Value | `Hello Jane` |

Result:

```json
{
  "ciphertext": "d1cc8b562cead27a9b60",
  "authTag": "cdb9ec19da12a41ec80da4549018ea58"
}
```

2. Decrypt with a second **Crypto Action** node:

| Field | Value |
|-------|-------|
| Operation | `Symmetric Decrypt` |
| Symmetric Algorithm, Key, Iv | The same as above |
| Value | `ciphertext` of the first node, chosen with **Expression** |
| Input Encoding | `hex` |
| Auth Tag | `authTag` of the first node, chosen with **Expression** |
| Auth Tag Encoding | `hex` |

Result: `{ "plaintext": "Hello Jane" }`

This key and this IV are only for the example. Create your own with `Generate`.

---

### Example: Encrypt with a Public Key

1. Use `Generate Key Pair` with `RSA` once, and save the two keys as secrets.
2. To encrypt, choose `Asymmetric Encrypt`, the public key, and type `Hello Jane` in **Value**.
3. To decrypt, choose `Asymmetric Decrypt`, the private key, `ciphertext` in **Value** and `hex` in **Input Encoding**.

Result: `{ "plaintext": "Hello Jane" }`

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Hash a text with SHA-256
```

Start the workflow, then click the **Manual Trigger**. The hash appears in the **Log** node.

### Common Patterns

- **Safe storage:** Crypto Action with `Symmetric Encrypt` → save in a database
- **Signed call:** Crypto Action with `Hmac` → HTTP Request with the signature in a header
- **Trusted webhook:** Webhook Trigger → Crypto Action with `Hmac` → If-Else

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### The decryption fails, but the key is right

**Cause:** **Input Encoding** or **Auth Tag Encoding** is not the format used by the encryption.

**Solution:** Choose the format of **Output Encoding** in the encryption. By default, it is `hex`.

#### The hash is different from the one of another tool

**Cause:** The text is not exactly the same: a space, a line break or a capital letter changes the whole hash.

**Solution:** Compare the two texts, and check **Digest Algorithm** and **Output Encoding**.

#### The private key is refused

**Cause:** The key lost its line breaks when it was copied, or it is not an RSA key.

**Solution:** Copy the whole key, from `-----BEGIN` to `-----END`, with its line breaks.

### Error Reference

| Message | Cause | Solution |
|---------|-------|----------|
| `value: String is required` | **Value** is empty | Type a text, or choose one with **Expression** |
| `value: Invalid string` | The expression in **Value** points to a number, a list or an object | Choose a field that holds a text |
| `Invalid key length` | The key does not have the right size, or **Key Encoding** is wrong | Check the size in [Symmetric Encrypt](#symmetric-encrypt) |
| `Invalid initialization vector` | The IV does not have the right size | Use 16 bytes with CBC and 12 bytes with GCM |
| `Invalid authentication tag length: 24` | **Auth Tag Encoding** is not the format of the tag | Choose `hex` when the encryption used `hex` |
| `Unsupported state or unable to authenticate data` | The key, the IV or the tag is not the right one, or the data was changed | Use the values of the encryption |
| `bad decrypt` | With CBC, the key or the IV is not the right one. The full message starts with `error:` | Use the values of the encryption |
| `DECODER routines::unsupported` | The key is not in PEM format. The full message starts with `error:` | Copy the whole key, with its line breaks |
| `interrupted or cancelled` | The private key has a password, and **Passphrase** is empty. The full message starts with `error:` | Fill in **Passphrase** |
| `data too large for key size` | The text is too long for `Asymmetric Encrypt`. The full message starts with `error:` | Encrypt long texts with `Symmetric Encrypt` |
| `data greater than mod len` | **Input Encoding** is wrong in `Asymmetric Decrypt`. The full message starts with `error:` | Choose the format used by the encryption |

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [Hash](/docs/hash) - Only the hash of a text
- [Generate UUID](/docs/generate-uuid) - Only a unique ID
- [HTTP Request](/docs/http-request) - Call an API with a signature
- [Function](/docs/function) - Change the data with your own code

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-12-23 | Initial release |

<!-- /SECTION: changelog -->
