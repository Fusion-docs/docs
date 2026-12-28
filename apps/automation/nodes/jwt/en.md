---
node_id: "jwt"
title: "JWT"
description: "Sign, verify, decode, encrypt and decrypt JSON Web Tokens."
category: "Security & Networking"
subcategory: "APIs & Protocols"
version: "1.0.0"
language: "en"
last_updated: "2026-12-28"
author: "Fusion Team"
tags:
  - jwt
  - token
  - signature
  - encryption
  - security
related_nodes:
  - http-request
  - if-else
---

<!-- SECTION: header -->
# JWT

> **Category:** Security & Networking | **Subcategory:** APIs & Protocols | **Type:** Action Node

Sign, verify, decode, encrypt and decrypt JSON Web Tokens.

<!-- /SECTION: header -->

---

<!-- SECTION: overview -->
## Overview

The **JWT** node works with JSON Web Tokens. A **signed** token (JWS) can be read by anyone, but cannot be changed without being detected. An **encrypted** token (JWE) hides its content.

### Use Cases

- Create a token to call an API
- Check a token received by a webhook
- Send data that must stay secret

<!-- /SECTION: overview -->

---

<!-- SECTION: configuration -->
## Configuration

### Operations

| Operation | What it does | Required fields |
|---|---|---|
| `sign` | Creates a signed token | `algorithm`, `secret` |
| `verify` | Checks the signature and returns the content | `algorithm`, `secret` |
| `decode` | Reads a token **without** checking it | — |
| `encrypt` | Creates an encrypted token | `keyManagementAlg`, `contentEncryptionAlg`, `secret` |
| `decrypt` | Reads an encrypted token | `keyManagementAlg`, `contentEncryptionAlg`, `secret` |

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `operation` | `enum` | ✅ Yes | — | One of the operations above |
| `algorithm` | `enum` | ⚠️ Depends | — | Signing algorithm |
| `keyManagementAlg` | `enum` | ⚠️ Depends | — | Key algorithm for encryption |
| `contentEncryptionAlg` | `enum` | ⚠️ Depends | — | Content algorithm for encryption |
| `secret` | `string` | ⚠️ Depends | — | Secret or key |
| `payload` | `object` | ❌ No | — | Data to put in the token |
| `header` | `object` | ❌ No | — | Extra header fields |
| `token` | `string` | ❌ No | — | Token to verify, decode or decrypt |
| `algorithms` | `array` | ❌ No | — | Signing algorithms accepted by `verify` |

### Checks of `verify` and `decrypt`

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `expectedIssuer` | `string` | ❌ No | — | Expected `iss` claim |
| `expectedAudience` | `string` | ❌ No | — | Expected `aud` claim |
| `expectedSubject` | `string` | ❌ No | — | Expected `sub` claim |
| `maxTokenAge` | `string` | ❌ No | — | Maximum age of the token |
| `clockTolerance` | `string` | ❌ No | — | Tolerance for time checks |
| `requiredClaims` | `array` | ❌ No | — | Claims that must exist |
| `typ` | `string` | ❌ No | — | Expected `typ` of the header |
| `currentDate` | `string` | ❌ No | — | Date used for time checks |

### Algorithms in the Form

- **Signing:** HS256, HS384, HS512, RS256, RS384, RS512, PS256, PS384, PS512, ES256, ES256K, ES384, ES512, EdDSA
- **Key management:** dir, A128KW, A192KW, A256KW, A128GCMKW, A192GCMKW, A256GCMKW, RSA-OAEP, RSA-OAEP-256, RSA-OAEP-384, RSA-OAEP-512, ECDH-ES (also with A128KW, A192KW, A256KW), PBES2 (HS256, HS384, HS512)
- **Content encryption:** A128CBC-HS256, A192CBC-HS384, A256CBC-HS512, A128GCM, A192GCM, A256GCM

We tested `HS256`, and `dir` with `A256GCM`. With `dir` and `A256GCM`, the `secret` must be exactly **32 bytes**; the text is not decoded from Base64.

> ⚠️ Keep your secrets private. Remove them before you export or share the workflow.

<!-- /SECTION: configuration -->

---

<!-- SECTION: inputs-outputs -->
## Inputs & Outputs

### Inputs

| Input | Type | Description |
|---|---|---|
| `input` | `any` | Starts the node. The settings can use its data with an expression |

### Outputs

| Output | Type | Description |
|---|---|---|
| `success` | `object` | The token or its content, depending on the operation |
| `error` | `Error` | The request failed or a setting is wrong |

| Operation | Fields of `success` |
|---|---|
| `sign`, `encrypt` | `token`, `header`, `payload` |
| `verify` | `valid`, `payload`, `protectedHeader` |
| `decode` | `header`, `payload`, `signature` |
| `decrypt` | `payload`, `protectedHeader` |

> ⚠️ `encrypt` also returns the content in clear text in `payload`. Protect your execution logs.

<!-- /SECTION: inputs-outputs -->

---

<!-- SECTION: examples -->
## Examples

The secrets are left out of these examples.

### Example: Sign

```json
{
  "operation": "sign",
  "algorithm": "HS256",
  "secret": "",
  "header": {
    "typ": "JWT"
  }
}
```

**Output:**

```json
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOi...",
  "header": {
    "typ": "JWT",
    "alg": "HS256"
  },
  "payload": {
    "tick": 1,
    "timestamp": 1798204155824
  }
}
```

### Example: Verify

```json
{
  "operation": "verify",
  "algorithm": "HS256",
  "secret": "",
  "token": {
    "$expr": "output",
    "node": "JWT-Sign-Token",
    "outputId": "success",
    "path": "token"
  },
  "typ": "JWT"
}
```

**Output:**

```json
{
  "valid": true,
  "payload": {
    "tick": 1,
    "timestamp": 1798204155824
  },
  "protectedHeader": {
    "typ": "JWT",
    "alg": "HS256"
  }
}
```

### Example: Decode

```json
{
  "operation": "decode",
  "token": {
    "$expr": "output",
    "node": "JWT-Sign-Token",
    "outputId": "success",
    "path": "token"
  }
}
```

**Output:**

```json
{
  "header": {
    "typ": "JWT",
    "alg": "HS256"
  },
  "payload": {
    "tick": 1,
    "timestamp": 1798204155824
  },
  "signature": "5ye-H6XuzEuUyLqPJysq..."
}
```

### Example: Encrypt and Decrypt

```json
{
  "operation": "encrypt",
  "keyManagementAlg": "dir",
  "contentEncryptionAlg": "A256GCM",
  "secret": "",
  "header": {
    "typ": "JWT"
  }
}
```

```json
{
  "operation": "decrypt",
  "keyManagementAlg": "dir",
  "contentEncryptionAlg": "A256GCM",
  "secret": "",
  "token": {
    "$expr": "output",
    "node": "JWT-Encrypt",
    "outputId": "success",
    "path": "token"
  },
  "typ": "JWT"
}
```

**Output of `decrypt`:**

```json
{
  "payload": {
    "tick": 1,
    "timestamp": 1798204155824
  },
  "protectedHeader": {
    "typ": "JWT",
    "alg": "dir",
    "enc": "A256GCM"
  }
}
```

<!-- /SECTION: examples -->

---

<!-- SECTION: workflow-example -->
## Workflow Integration

### Example Workflow

```fusion-workflow
src: example.workflow.json
title: Sign and verify, encrypt and decrypt
```

1. In **JWT-Sign-Token** and **JWT-Verify-Token**, enter the same `secret`.
2. In **JWT-Encrypt** and **JWT-Decrypt**, enter the same `secret` of exactly 32 characters.
3. Save, start the workflow and fire the **Manual Trigger**.
4. Open each node to see its result.

<!-- /SECTION: workflow-example -->

---

<!-- SECTION: troubleshooting -->
## Troubleshooting

### Common Issues

#### `signature verification failed`

**Cause:** The secret is not the one used to sign, or the token was changed.

**Solution:** Use the same secret, and check the token.

#### `Invalid Content Encryption Key length`

**Cause:** With `dir` and `A256GCM`, the secret is not 32 bytes long.

**Solution:** Use a secret of exactly 32 bytes.

#### `decryption operation failed`

**Cause:** The secret is not the one used to encrypt.

**Solution:** Use the same secret in both nodes.

#### A decoded token looks valid but cannot be trusted

**Cause:** `decode` does not check the signature.

**Solution:** Use `verify` before you trust a token.

<!-- /SECTION: troubleshooting -->

---

<!-- SECTION: related -->
## Related

- [HTTP Request](/docs/http-request) - Send the token to an API
- [If-Else](/docs/if-else) - Check the result of a verification

<!-- /SECTION: related -->

---

<!-- SECTION: changelog -->
## Changelog

| Version | Date | Changes |
|---|---|---|
| 1.0.0 | 2026-12-28 | Initial release |

<!-- /SECTION: changelog -->
